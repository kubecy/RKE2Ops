# rke2ctl del-master / add-master 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 为 `rke2ctl` 增加单节点 master 下线 (`del-master`) 与新增/重装 (`add-master`) 子命令, 含 etcd 成员安全移除。

**Architecture:** 远端操作放在两个新 playbook; etcd 成员移除逻辑抽成共享任务 `playbooks/del-etcd.yml` (通过 `kubectl exec` 进入幸存 master 上的静态 etcd pod 执行 etcdctl)。`rke2ctl` 负责校验、交互确认、调用 playbook 与成功后注释 hosts。

**Tech Stack:** bash, Ansible (mitogen), RKE2, kubectl, etcdctl

**Spec:** `docs/superpowers/specs/2026-12-04-del-add-master-design.md`

**全局约束:**
- 不自动修改加密文件 `secretsRoot.yml`
- 不自动重新分配 `init_master` 标记
- `del-master` 要求目标节点可达 (需执行卸载脚本)
- etcd 安全守卫: 非目标成员必须全部健康, 移除后剩余成员数 >= 2, 否则拒绝
- 不自动提交 git (用户未要求); 最后统一 review

---

### Task 1: 共享 etcd 成员移除任务 `playbooks/del-etcd.yml`

**Files:**
- Create: `playbooks/del-etcd.yml`

**Interfaces:**
- Consumes: 变量 `etcd_remove_node`; 在幸存 master 上执行; 依赖 `env_dir` 加载的 `site.yml` (`global.*`) 与 `secretsRoot.yml`
- Produces: 幂等移除 etcd 中所有 `NAME` 前缀为 `<etcd_remove_node>-` 的成员; 无匹配成员时跳过

- [ ] **Step 1: 写共享任务文件**

```yaml
---
# 复用: del-master / add-master
# 变量: etcd_remove_node (必填), 在幸存 master 上执行
- name: 检测 etcd 客户端证书文件名
  stat:
    path: "{{ global.rke2_data_dir }}/server/tls/etcd/server-client.crt"
  register: etcd_server_client_crt

- name: 设置 etcdctl 证书与目录
  set_fact:
    etcd_tls_dir: "{{ global.rke2_data_dir }}/server/tls/etcd"
    etcd_client_cert: "{{ 'server-client.crt' if etcd_server_client_crt.stat.exists else 'client.crt' }}"
    etcd_client_key: "{{ 'server-client.key' if etcd_server_client_crt.stat.exists else 'client.key' }}"

- name: 获取本机 etcd 静态 Pod 名称
  shell: |
    export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
    export PATH=$PATH:{{ global.rke2_data_dir }}/bin
    pod="$(kubectl get pod -n kube-system -l component=etcd \
      --field-selector spec.nodeName={{ inventory_hostname }} \
      -o jsonpath='{.items[0].metadata.name}')"
    [ -n "$pod" ] || pod="etcd-{{ inventory_hostname }}"
    printf '%s' "$pod"
  register: etcd_pod_name
  changed_when: false

- name: 查询 etcd 集群状态 (仅展示)
  shell: |
    export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
    export PATH=$PATH:{{ global.rke2_data_dir }}/bin
    kubectl exec -n kube-system "{{ etcd_pod_name.stdout }}" -- etcdctl endpoint status \
      --cluster --write-out=table --endpoints=https://127.0.0.1:2379 \
      --cacert={{ etcd_tls_dir }}/server-ca.crt \
      --cert={{ etcd_tls_dir }}/{{ etcd_client_cert }} \
      --key={{ etcd_tls_dir }}/{{ etcd_client_key }}
  register: etcd_status
  changed_when: false
  failed_when: false

- name: 显示 etcd 集群状态
  debug:
    var: etcd_status.stdout_lines

- name: 获取 etcd 成员列表
  shell: |
    export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
    export PATH=$PATH:{{ global.rke2_data_dir }}/bin
    kubectl exec -n kube-system "{{ etcd_pod_name.stdout }}" -- etcdctl member list \
      --endpoints=https://127.0.0.1:2379 \
      --cacert={{ etcd_tls_dir }}/server-ca.crt \
      --cert={{ etcd_tls_dir }}/{{ etcd_client_cert }} \
      --key={{ etcd_tls_dir }}/{{ etcd_client_key }}
  register: etcd_members
  changed_when: false

- name: 提取 {{ etcd_remove_node }} 对应的 etcd 成员 ID
  shell: |
    printf '%s\n' "$MEMBERS" | awk -F', ' -v n="{{ etcd_remove_node }}" 'index($3, n "-") == 1 {print $1}'
  environment:
    MEMBERS: "{{ etcd_members.stdout }}"
  register: etcd_target_ids
  changed_when: false

- name: etcd 中无 {{ etcd_remove_node }} 成员, 跳过移除
  debug:
    msg: "etcd 中未找到前缀为 {{ etcd_remove_node }}- 的成员, 跳过移除"
  when: etcd_target_ids.stdout_lines | length == 0

- name: 校验非目标 etcd 成员健康
  shell: |
    export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
    export PATH=$PATH:{{ global.rke2_data_dir }}/bin
    endpoints="$(printf '%s\n' "$MEMBERS" \
      | awk -F', ' -v n="{{ etcd_remove_node }}" 'index($3, n "-") != 1 {print $5}' \
      | tr ' ' '\n' | tr '\n' ',' | sed 's/,\{1,\}$//')"
    [ -n "$endpoints" ] || { echo "无法确定其他 etcd 成员端点"; exit 1; }
    kubectl exec -n kube-system "{{ etcd_pod_name.stdout }}" -- etcdctl endpoint health \
      --endpoints="$endpoints" \
      --cacert={{ etcd_tls_dir }}/server-ca.crt \
      --cert={{ etcd_tls_dir }}/{{ etcd_client_cert }} \
      --key={{ etcd_tls_dir }}/{{ etcd_client_key }}
  environment:
    MEMBERS: "{{ etcd_members.stdout }}"
  register: etcd_health
  changed_when: false
  when: etcd_target_ids.stdout_lines | length > 0

- name: 校验移除后至少保留 2 个 etcd 成员
  vars:
    etcd_member_total: "{{ etcd_members.stdout_lines | length }}"
    etcd_member_removable: "{{ etcd_target_ids.stdout_lines | length }}"
  assert:
    that:
      - ((etcd_member_total | int) - (etcd_member_removable | int)) >= 2
    fail_msg: "etcd 当前 {{ etcd_member_total }} 个成员, 移除 {{ etcd_member_removable }} 个后少于 2 个, 拒绝执行以避免丢失 quorum"
  when: etcd_target_ids.stdout_lines | length > 0

- name: 从 etcd 移除 {{ etcd_remove_node }} 成员
  shell: |
    export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
    export PATH=$PATH:{{ global.rke2_data_dir }}/bin
    kubectl exec -n kube-system "{{ etcd_pod_name.stdout }}" -- etcdctl member remove "{{ item }}" \
      --endpoints=https://127.0.0.1:2379 \
      --cacert={{ etcd_tls_dir }}/server-ca.crt \
      --cert={{ etcd_tls_dir }}/{{ etcd_client_cert }} \
      --key={{ etcd_tls_dir }}/{{ etcd_client_key }}
  loop: "{{ etcd_target_ids.stdout_lines }}"
  when: etcd_target_ids.stdout_lines | length > 0

- name: 复核 etcd 成员列表
  shell: |
    export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
    export PATH=$PATH:{{ global.rke2_data_dir }}/bin
    kubectl exec -n kube-system "{{ etcd_pod_name.stdout }}" -- etcdctl member list \
      --endpoints=https://127.0.0.1:2379 \
      --cacert={{ etcd_tls_dir }}/server-ca.crt \
      --cert={{ etcd_tls_dir }}/{{ etcd_client_cert }} \
      --key={{ etcd_tls_dir }}/{{ etcd_client_key }}
  register: etcd_members_after
  changed_when: false
  when: etcd_target_ids.stdout_lines | length > 0

- name: 断言 etcd 中已无 {{ etcd_remove_node }} 成员
  assert:
    that:
      - etcd_members_after.stdout_lines | select('search', '^[0-9a-f]+, [^,]*, ' ~ (etcd_remove_node | regex_escape) ~ '-') | list | length == 0
    fail_msg: "etcd 中仍存在前缀为 {{ etcd_remove_node }}- 的成员"
  when: etcd_target_ids.stdout_lines | length > 0
```

- [ ] **Step 2: YAML 与成员 ID 提取单测**

```bash
python3 -c "import yaml; yaml.safe_load(open('playbooks/del-etcd.yml'))" && echo "yaml OK"
printf 'abc123, started, cq-moone-master1-42dc8cea, https://1.1.1.1:2380, https://1.1.1.1:2379, false\ndef456, started, cq-moone-master2-11aa, https://1.1.1.2:2380, https://1.1.1.2:2379, false\n' | awk -F', ' -v n="cq-moone-master1" 'index($3, n "-") == 1 {print $1}'
```

Expected: `yaml OK`; awk 输出 `abc123`。

---

### Task 2: `playbooks/del-master.yml`

**Files:**
- Create: `playbooks/del-master.yml`

**Interfaces:**
- Consumes: `-e env_dir=<环境目录>`, `-e del_master=<节点名>`; Task 1 的共享任务
- Produces: drain → etcd 成员移除 → 卸载 → 删除 Node 对象与 node-password secret

- [ ] **Step 1: 写 playbook**

```yaml
---
- name: 校验下线参数
  hosts: localhost
  gather_facts: false
  tasks:
    - name: 校验 del_master 必须是 rke2_server 中的节点
      assert:
        that:
          - del_master is defined
          - del_master | length > 0
          - del_master in groups['rke2_server']
          - groups['rke2_server'] | length >= 2
        fail_msg: "必须通过 -e del_master=<节点名> 指定 [rke2_server] 中的 master 节点, 且环境中至少保留 1 台 master"
        quiet: true

    - name: 提示 init_master 节点
      debug:
        msg: "注意: {{ del_master }} 为 init_master=true 节点, 删除后如需全量重部署, 请为另一台 master 标记 init_master=true"
      when: hostvars[del_master].init_master | default(false) | bool

- name: 驱逐节点并从 etcd 移除成员
  hosts: "{{ groups['rke2_server'] | difference([del_master]) | first }}"
  gather_facts: false
  vars_files:
    - "{{ env_dir }}/secretsRoot.yml"
    - "{{ env_dir }}/site.yml"
  any_errors_fatal: true
  become: yes
  become_method: sudo
  vars:
    ansible_become_pass: "{{ servers[inventory_hostname].rootpass | b64decode }}"
  tasks:
    - name: 驱逐节点上的 Pod
      shell: |
        export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
        export PATH=$PATH:{{ global.rke2_data_dir }}/bin
        kubectl drain {{ del_master | quote }} --ignore-daemonsets --delete-emptydir-data --force --timeout=300s

    - name: 从 etcd 移除该节点成员
      include_tasks: del-etcd.yml
      vars:
        etcd_remove_node: "{{ del_master }}"

- name: 卸载目标 master 上的 RKE2
  hosts: "{{ del_master }}"
  gather_facts: false
  vars_files:
    - "{{ env_dir }}/secretsRoot.yml"
    - "{{ env_dir }}/site.yml"
  any_errors_fatal: true
  become: yes
  become_method: sudo
  vars:
    ansible_become_pass: "{{ servers[inventory_hostname].rootpass | b64decode }}"
  tasks:
    - name: 检查 RKE2 卸载脚本是否存在
      stat:
        path: /usr/local/bin/rke2-uninstall.sh
      register: rke2_uninstall_script

    - name: 卸载脚本缺失
      fail:
        msg: "未找到 /usr/local/bin/rke2-uninstall.sh, 无法卸载 {{ inventory_hostname }}"
      when: not rke2_uninstall_script.stat.exists

    - name: 执行 RKE2 卸载脚本
      shell: /usr/local/bin/rke2-uninstall.sh
      when: rke2_uninstall_script.stat.exists

- name: 清理集群中的节点记录
  hosts: "{{ groups['rke2_server'] | difference([del_master]) | first }}"
  gather_facts: false
  vars_files:
    - "{{ env_dir }}/secretsRoot.yml"
    - "{{ env_dir }}/site.yml"
  any_errors_fatal: true
  become: yes
  become_method: sudo
  vars:
    ansible_become_pass: "{{ servers[inventory_hostname].rootpass | b64decode }}"
  tasks:
    - name: 删除 Node 对象
      shell: |
        export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
        export PATH=$PATH:{{ global.rke2_data_dir }}/bin
        kubectl delete node {{ del_master | quote }} --ignore-not-found

    - name: 删除 node-password secret
      shell: |
        export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
        export PATH=$PATH:{{ global.rke2_data_dir }}/bin
        kubectl delete secret -n kube-system {{ (del_master ~ '.node-password.rke2') | quote }} --ignore-not-found
```

- [ ] **Step 2: 语法检查**

Run: `ansible-playbook -i inventory/sample/hosts --syntax-check -e env_dir=inventory/sample -e del_master=cq-moone-master2 playbooks/del-master.yml`
Expected: `playbook: playbooks/del-master.yml`, rc=0。

---

### Task 3: `playbooks/add-master.yml` + 角色 `first_master_node` 回退

**Files:**
- Create: `playbooks/add-master.yml`
- Modify: `roles/rke2-server/tasks/91-rke2-deployServer.yml` (在"获取集群初始化 RKE2 SERVER 节点"任务之后)

**Interfaces:**
- Consumes: `-e env_dir=...`, `-e add_master=<节点名>`, `--limit <节点名>`; Task 1 的共享任务
- Produces: 清理残留 → 安装 rke2-server; play var `rke2_add_master: true` 供角色回退使用

- [ ] **Step 1: 写 playbook**

```yaml
---
- name: 校验加入参数
  hosts: localhost
  gather_facts: false
  tasks:
    - name: 校验 add_master 必须是 rke2_server 中的非 init_master 节点
      assert:
        that:
          - add_master is defined
          - add_master | length > 0
          - add_master in groups['rke2_server']
          - not (hostvars[add_master].init_master | default(false) | bool)
          - groups['rke2_server'] | difference([add_master]) | length >= 1
        fail_msg: "必须通过 -e add_master=<节点名> 指定 [rke2_server] 中的节点, 且该节点不能带 init_master=true"
        quiet: true

- name: 清理目标 master 的集群残留
  hosts: "{{ groups['rke2_server'] | difference([add_master]) | first }}"
  gather_facts: false
  vars_files:
    - "{{ env_dir }}/secretsRoot.yml"
    - "{{ env_dir }}/site.yml"
  any_errors_fatal: true
  become: yes
  become_method: sudo
  vars:
    ansible_become_pass: "{{ servers[inventory_hostname].rootpass | b64decode }}"
  tasks:
    - name: 检查节点是否已在集群中运行
      shell: |
        export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
        export PATH=$PATH:{{ global.rke2_data_dir }}/bin
        kubectl get node {{ add_master | quote }} --ignore-not-found \
          -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
      register: add_master_ready
      changed_when: false

    - name: 节点已处于 Ready, 拒绝重复加入
      fail:
        msg: "节点 {{ add_master }} 已在集群中且 Ready, 无需重复执行 add-master"
      when: add_master_ready.stdout | trim == "True"

    - name: 清理残留的 etcd 成员
      include_tasks: del-etcd.yml
      vars:
        etcd_remove_node: "{{ add_master }}"

    - name: 删除残留 Node 对象
      shell: |
        export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
        export PATH=$PATH:{{ global.rke2_data_dir }}/bin
        kubectl delete node {{ add_master | quote }} --ignore-not-found

    - name: 删除残留 node-password secret
      shell: |
        export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
        export PATH=$PATH:{{ global.rke2_data_dir }}/bin
        kubectl delete secret -n kube-system {{ (add_master ~ '.node-password.rke2') | quote }} --ignore-not-found

- name: 安装 rke2-server 节点
  hosts: rke2_server
  vars_files:
    - "{{ env_dir }}/secretsRoot.yml"
    - "{{ env_dir }}/site.yml"
  any_errors_fatal: true
  become: yes
  become_method: sudo
  vars:
    ansible_become_pass: "{{ servers[inventory_hostname].rootpass | b64decode }}"
    rke2_add_master: true
  pre_tasks:
    - name: 断言剧本仅作用于单节点
      assert:
        that:
          - ansible_play_hosts | length == 1
          - ansible_play_hosts[0] == add_master
        fail_msg: "add-master.yml 必须通过 ./rke2ctl add-master 调用 (--limit <节点>)"
        quiet: true

    - name: 检查旧 etcd 数据目录
      stat:
        path: "{{ global.rke2_data_dir }}/server/db"
      register: add_master_server_db

    - name: 旧 etcd 数据仍存在
      fail:
        msg: "{{ add_master }} 仍存在 {{ global.rke2_data_dir }}/server/db, 请先执行 ./rke2ctl del-master {{ env_dir | basename }} {{ add_master }} 或手动运行 rke2-uninstall.sh"
      when: add_master_server_db.stat.exists
  roles:
    - prepare
    - rke2-server
```

- [ ] **Step 2: 角色回退改动**

在 `roles/rke2-server/tasks/91-rke2-deployServer.yml` 的
"获取集群初始化 RKE2 SERVER 节点" 任务之后插入:

```yaml
- name: add-master 时未找到 init_master, 回退到首个其他 SERVER 节点
  set_fact:
    first_master_node: "{{ groups['rke2_server'] | difference([inventory_hostname]) | first }}"
  when:
    - rke2_add_master | default(false) | bool
    - first_master_node is not defined
  run_once: true
```

- [ ] **Step 3: 语法检查**

Run: `ansible-playbook -i inventory/sample/hosts --syntax-check -e env_dir=inventory/sample -e add_master=cq-moone-master2 playbooks/add-master.yml`
Expected: `playbook: playbooks/add-master.yml`, rc=0。

---

### Task 4: `rke2ctl` 新增两个子命令

**Files:**
- Modify: `rke2ctl`
  - `comment_hosts_node` 增加第 3 个参数 `sections` (逗号分隔, 默认 `rke2_agent,gateway_infra_nodes`)
  - 新增 `require_master_node`
  - 新增 `cmd_add_master` / `cmd_del_master`
  - `main()` 分发

**Interfaces:**
- Consumes: 现有 `parse_hosts`、`require_valid_env`、`require_cmd`、`logger`、`INVENTORY_DIR`、`usage`
- Produces: `cmd_add_master <env> <node>`、`cmd_del_master <env> <node>`

- [ ] **Step 1: 泛化 comment_hosts_node**

将 `comment_hosts_node` 替换为:

```bash
comment_hosts_node() {
  local hosts_file="$1" node_name="$2" sections="${3:-rke2_agent,gateway_infra_nodes}" tmp
  tmp="$(mktemp)" || { logger error "mktemp 失败"; exit 1; }
  if awk -v node="${node_name}" -v secs="${sections}" '
    BEGIN {
      n = split(secs, arr, ",")
      for (i = 1; i <= n; i++) want[arr[i]] = 1
    }
    /^[[:space:]]*\[/ {
      s = $0
      sub(/^[[:space:]]*\[/, "", s)
      sub(/\].*$/, "", s)
      section = (s in want) ? 1 : 0
      print; next
    }
    section && $0 !~ /^[[:space:]]*#/ && $1 == node { print "#" $0; next }
    { print }
  ' "${hosts_file}" > "${tmp}"; then
    mv "${tmp}" "${hosts_file}" || {
      rm -f "${tmp}"
      logger error "注释 ${hosts_file} 失败"
      exit 1
    }
  else
    rm -f "${tmp}"
    logger error "注释 ${hosts_file} 失败"
    exit 1
  fi
}
```

- [ ] **Step 2: 新增 require_master_node (放在 require_worker_node 之后)**

```bash
require_master_node() {
  local env_dir="$1" node_name="$2"
  local is_worker=0 is_master=0 group host ip
  while read -r group host ip; do
    [[ "${host}" == "${node_name}" ]] || continue
    case "${group}" in
      master) is_master=1 ;;
      worker) is_worker=1 ;;
    esac
  done < <(parse_hosts "${env_dir}/hosts")
  if [[ "${is_master}" -ne 1 ]]; then
    logger error "节点 ${node_name} 不在 ${env_dir}/hosts 的 [rke2_server] 组中"
    exit 2
  fi
  if [[ "${is_worker}" -eq 1 ]]; then
    logger error "节点 ${node_name} 同时属于 [rke2_agent], 请先确认节点角色"
    exit 2
  fi
}
```

- [ ] **Step 3: 新增 cmd_add_master / cmd_del_master (放在 cmd_del_worker 之后)**

```bash
cmd_add_master() {
  [[ $# -eq 2 ]] || {
    logger error "add-master 需要 2 个参数: 环境名 节点名"
    usage >&2
    exit 2
  }
  local env_name="$1" node_name="$2"

  require_valid_env "${env_name}"

  local env_dir="${INVENTORY_DIR}/${env_name}"
  [[ -d "${env_dir}" ]] || {
    logger error "环境 ${env_name} 不存在: ${env_dir}"
    exit 2
  }
  [[ -f "${env_dir}/hosts" ]] || {
    logger error "缺少 ${env_dir}/hosts"
    exit 1
  }
  require_master_node "${env_dir}" "${node_name}"

  if awk -v n="${node_name}" '$1 == n && /init_master=true/ { found=1 } END { exit !found }' \
      "${env_dir}/hosts"; then
    logger error "节点 ${node_name} 标记了 init_master=true, 会被当作集群初始化节点;"\
      "请先从 ${env_dir}/hosts 移除该标记"
    exit 2
  fi
  require_cmd ansible-playbook "请先安装 ansible"

  logger info "开始新增 master: ${env_name}/${node_name}"
  logger info "执行: ansible-playbook -i inventory/${env_name}/hosts"\
    "--ask-vault-pass -e env_dir=${env_dir} -e add_master=${node_name}"\
    "--limit ${node_name} playbooks/add-master.yml"
  ansible-playbook -i "inventory/${env_name}/hosts" \
      --ask-vault-pass -e "env_dir=${env_dir}" -e "add_master=${node_name}" \
      --limit "${node_name}" "playbooks/add-master.yml"
  local rc=$?
  if [[ "${rc}" -ne 0 ]]; then
    logger error "新增 master 失败: ${node_name} (退出码 ${rc}: 1=执行错误"\
      "2=主机不可达 3=解析错误 99=中断)"
    exit "${rc}"
  fi
  logger info "master 新增完成: ${node_name} (退出码 0)"
  exit 0
}

cmd_del_master() {
  [[ $# -eq 2 ]] || {
    logger error "del-master 需要 2 个参数: 环境名 节点名"
    usage >&2
    exit 2
  }
  local env_name="$1" node_name="$2"

  require_valid_env "${env_name}"

  local env_dir="${INVENTORY_DIR}/${env_name}"
  [[ -d "${env_dir}" ]] || {
    logger error "环境 ${env_name} 不存在: ${env_dir}"
    exit 2
  }
  [[ -f "${env_dir}/hosts" ]] || {
    logger error "缺少 ${env_dir}/hosts"
    exit 1
  }
  require_master_node "${env_dir}" "${node_name}"

  local master_count
  master_count="$(parse_hosts "${env_dir}/hosts" \
    | awk '$1 == "master" { c++ } END { print c + 0 }')"
  if [[ "${master_count}" -lt 2 ]]; then
    logger error "环境 ${env_name} 仅解析到 ${master_count} 台 master, 下线后无幸存节点"
    exit 2
  fi

  local is_init_master=0
  awk -v n="${node_name}" '$1 == n && /init_master=true/ { found=1 } END { exit !found }' \
    "${env_dir}/hosts" && is_init_master=1

  local ip answer
  ip="$(node_ip "${env_dir}" "${node_name}")"
  read -r -p "请确定是否下线 master ${node_name} (${ip})? (Yes|No): " answer
  case "${answer,,}" in
    yes|y) ;;
    *)
      logger info "已取消, 未做任何变更"
      exit 0
      ;;
  esac

  require_cmd ansible-playbook "请先安装 ansible"
  logger info "开始下线 master: ${env_name}/${node_name}"
  logger info "执行: ansible-playbook -i inventory/${env_name}/hosts"\
    "--ask-vault-pass -e env_dir=${env_dir} -e del_master=${node_name} playbooks/del-master.yml"
  ansible-playbook -i "inventory/${env_name}/hosts" \
      --ask-vault-pass -e "env_dir=${env_dir}" -e "del_master=${node_name}" \
      "playbooks/del-master.yml"
  local rc=$?
  if [[ "${rc}" -ne 0 ]]; then
    logger error "下线 master 失败: ${node_name} (退出码 ${rc}: 1=执行错误"\
      "2=主机不可达 3=解析错误 99=中断)"
    logger warn "节点可能已被 drain 或 etcd 成员已移除, 请检查后手动恢复"
    exit "${rc}"
  fi

  comment_hosts_node "${env_dir}/hosts" "${node_name}" "rke2_server"
  logger info "已注释 ${env_dir}/hosts 中 [rke2_server] 的节点行"
  logger warn "secretsRoot.yml 中的 ${node_name} 密码未删除, 如需清理请执行:"\
    "ansible-vault edit ${env_dir}/secretsRoot.yml"
  if [[ "${is_init_master}" -eq 1 ]]; then
    logger warn "已删除 init_master 节点, 如需全量重部署, 请为另一台 master 标记 init_master=true"
  fi
  logger info "master 下线完成: ${node_name} (退出码 0)"
  exit 0
}
```

- [ ] **Step 4: main() 分发**

```bash
    add-master)   shift; cmd_add_master "$@" ;;
    del-master)   shift; cmd_del_master "$@" ;;
```

- [ ] **Step 5: 语法检查**

Run: `bash -n rke2ctl`
Expected: 无输出、rc=0。

---

### Task 5: usage / 补全 / README

**Files:**
- Modify: `rke2ctl` (`usage()`, `cmd_install_completion()`)
- Modify: `README.md`

- [ ] **Step 1: usage()**

命令列表在 `del-worker` 行之后增加:

```
  ./rke2ctl add-master <环境名> <节点名>                     新增 master 节点 (清理残留后加入现有集群)
  ./rke2ctl del-master <环境名> <节点名>                     下线 master 节点 (drain + etcd 成员移除 + 卸载 RKE2)
```

示例区在 `del-worker` 示例之后增加:

```
  ./rke2ctl add-master cq-moone-k45 cq-moone-k45-master4     新增 master
  ./rke2ctl del-master cq-moone-k45 cq-moone-k45-master4     下线 master
```

- [ ] **Step 2: 补全脚本泛化**

把 `_rke2ctl_workers()` 替换为:

```bash
_rke2ctl_group_nodes() {
  local env="$1" group="$2"
  local hosts_file="__RKE2_REPO_ROOT__/inventory/${env}/hosts"
  local in_group=0 line node
  [[ -f "${hosts_file}" ]] || return 0
  while IFS= read -r line; do
    if [[ "${line}" =~ ^[[:space:]]*\[([^]]+)\] ]]; then
      if [[ "${BASH_REMATCH[1]}" == "${group}" ]]; then in_group=1; else in_group=0; fi
      continue
    fi
    [[ "${in_group}" -eq 1 ]] || continue
    [[ "${line}" =~ ^[[:space:]]*(#|$) ]] && continue
    node="${line%%[[:space:]]*}"
    printf '%s\n' "${node}"
  done < "${hosts_file}"
}
```

命令列表改为:

```
new del list setup add-worker del-worker add-master del-master download validate push help bash-completion
```

case 分支改为:

```bash
    add-worker|del-worker|add-master|del-master)
      if [[ "${COMP_CWORD}" -eq 2 ]]; then
        mapfile -t COMPREPLY < <(compgen -W "$(_rke2ctl_envs)" -- "${cur}")
      elif [[ "${COMP_CWORD}" -eq 3 ]]; then
        case "${COMP_WORDS[1]}" in
          add-worker|del-worker) comp_group="rke2_agent" ;;
          *) comp_group="rke2_server" ;;
        esac
        mapfile -t COMPREPLY < <(compgen -W "$(_rke2ctl_group_nodes "${COMP_WORDS[2]}" "${comp_group}")" -- "${cur}")
      fi
      ;;
```

- [ ] **Step 3: README**

在 `add-worker` / `del-worker` 两行之后增加:

```
| `rke2ctl add-master <环境名> <节点名>` | 新增 master 节点（清理 etcd/Node/secret 残留后加入现有集群） |
| `rke2ctl del-master <环境名> <节点名>` | 下线 master 节点（drain + etcd 成员移除 + 卸载 RKE2） |
```

playbooks 目录结构在 `del-worker.yml` 之后增加:

```
│   ├── add-master.yml          # 新增单台 master
│   └── del-master.yml          # 下线单台 master (etcd 成员移除 + 卸载)
```

- [ ] **Step 4: 补全脚本语法检查**

```bash
sed -n '/^_rke2ctl_envs()/,/^complete -F _rke2ctl/p' rke2ctl > /tmp/rke2ctl-comp-check.sh
bash -n /tmp/rke2ctl-comp-check.sh
expect=$?; rm -f /tmp/rke2ctl-comp-check.sh; [[ ${expect} -eq 0 ]]
```

Expected: 无输出、rc=0。

---

### Task 6: 整体验证

- [ ] **Step 1: bash 语法**

Run: `bash -n rke2ctl`
Expected: rc=0。

- [ ] **Step 2: playbook 语法**

```bash
ansible-playbook -i inventory/sample/hosts --syntax-check -e env_dir=inventory/sample -e del_master=cq-moone-master2 playbooks/del-master.yml
ansible-playbook -i inventory/sample/hosts --syntax-check -e env_dir=inventory/sample -e add_master=cq-moone-master2 playbooks/add-master.yml
```

Expected: 两个均输出 `playbook: ...`, rc=0。

- [ ] **Step 3: 共享任务 YAML 解析 + 成员 ID 提取**

```bash
python3 -c "import yaml; yaml.safe_load(open('playbooks/del-etcd.yml'))" && echo "yaml OK"
printf 'abc123, started, cq-moone-master1-42dc8cea, https://1.1.1.1:2380, https://1.1.1.1:2379, false\ndef456, started, cq-moone-master2-11aa, https://1.1.1.2:2380, https://1.1.1.2:2379, false\n' | awk -F', ' -v n="cq-moone-master1" 'index($3, n "-") == 1 {print $1}'
```

Expected: `yaml OK`, `abc123`。

- [ ] **Step 4: 非目标成员端点提取单测**

```bash
printf 'abc123, started, cq-moone-master1-42dc8cea, https://1.1.1.1:2380, https://1.1.1.1:2379, false\ndef456, started, cq-moone-master2-11aa, https://1.1.1.2:2380, https://1.1.1.2:2379, false\n' | awk -F', ' -v n="cq-moone-master1" 'index($3, n "-") != 1 {print $5}' | tr ' ' '\n' | tr '\n' ',' | sed 's/,\{1,\}$//'
```

Expected: `https://1.1.1.2:2379`。

- [ ] **Step 5: hosts 注释逻辑 (含 rke2_server)**

```bash
tmp=$(mktemp)
printf '[rke2_server]\nm1 ansible_host=1.1.1.1 init_master=true\nm2 ansible_host=1.1.1.2\n\n[rke2_agent]\nm1\n' > "$tmp"
awk -v node="m1" -v secs="rke2_server" '
  BEGIN { n = split(secs, arr, ","); for (i = 1; i <= n; i++) want[arr[i]] = 1 }
  /^[[:space:]]*\[/ {
    s = $0
    sub(/^[[:space:]]*\[/, "", s)
    sub(/\].*$/, "", s)
    section = (s in want) ? 1 : 0
    print; next
  }
  section && $0 !~ /^[[:space:]]*#/ && $1 == node { print "#" $0; next }
  { print }
' "$tmp"
rm -f "$tmp"
```

Expected: `[rke2_server]` 下 `m1` 行被注释, `m2` 不变; `[rke2_agent]` 下 `m1` 不变。

- [ ] **Step 6: 参数/角色防护用例**

```bash
./rke2ctl del-master sample cq-moone-worker1   # 期望: 不在 [rke2_server], 退出码 2
./rke2ctl add-master sample no-such-node       # 期望: 不在 [rke2_server], 退出码 2
./rke2ctl add-master sample cq-moone-master1   # 期望: init_master=true 拒绝, 退出码 2
./rke2ctl del-master sample                    # 期望: 参数不足, 退出码 2
```

Expected: 均按提示报错, 退出码 2, 不执行 ansible。

- [ ] **Step 7: 展示 diff 供用户 review (不自动提交)**

Run: `git status --short && git diff`

---

### 实施落点与计划差异 (已验证)

执行时在原计划基础上做了 3 处安全性细化, 已同步到设计文档:

1. `del-master.yml` 增加首个远端 Play "预检查目标 master": 在任何集群变更前验证目标可达且
   `/usr/local/bin/rke2-uninstall.sh` 存在; 原 Play 2 的 stat/fail 移入该 Play, 原卸载 Play 仅执行脚本。
2. `del-master.yml` 的幸存 master Play 在 drain 前增加 `kubectl get node --ignore-not-found -o name`:
   节点已不在集群时跳过 drain (与 `del-worker.yml` 一致), drain 真正失败仍中止。
3. `add-master.yml` 将目标节点 `/server/db` 预检提前为 Play 1 (在幸存 master 清理残留之前),
   避免必然失败时仍改动集群记录; 原计划中安装 Play 内的 db 检查移出。
4. `rke2ctl` 增加 `hosts_node_is_init_master` 辅助函数 (识别 `init_master=true|yes|1|on`),
   并泛化 `node_ip` 使其同时匹配 master 与 worker。
5. 角色中 "等待 kube-vip 在首个 MASTER 接管 VIP 地址" 任务增加
   `not rke2_add_master | default(false) | bool` 条件: 新增 master 时 VIP 已由现有
   master 持有 (leader 不一定是 init_master), 不应等待。

验证结果: `bash -n`、补全脚本 `bash -n`、两个 playbook `--syntax-check`、三份 YAML 解析、
awk 成员 ID/端点提取单测、hosts 注释 (默认 worker 分区与 `rke2_server` 分区) 均通过;
角色/参数防护用例 (worker 执行 del-master、未知节点、init_master 执行 add-master、参数不足) 均按预期退出 2。
