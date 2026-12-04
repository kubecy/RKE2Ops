# rke2ctl del-worker / add-worker 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 为 `rke2ctl` 增加单节点 worker 下线 (`del-worker`) 与新增 (`add-worker`) 子命令。

**Architecture:** 远端操作全部放进两个新 playbook; `rke2ctl` 只做参数校验、交互确认、调用 `ansible-playbook` 以及成功后注释 `hosts` 中对应节点。`add-worker` 复用 `prepare` + `rke2-agent` 角色, 通过变量把打标签的 loop 收敛到本次节点。

**Tech Stack:** bash, Ansible (mitogen), RKE2, kubectl

**Spec:** `docs/superpowers/specs/2026-12-04-del-add-worker-design.md`

**全局约束:**
- 不自动修改加密文件 `secretsRoot.yml`
- 不清理 `prepare` 角色创建的 LVM/挂载
- 不支持 master 节点增删
- 不自动提交 git (用户未要求); 最后统一 review

**实现顺序说明:** 先加 `-e del_node=` 变量到剧本, 再改角色 loop 变量, 最后接入 rke2ctl; 每一步都用语法检查验证。

---

### Task 1: 新增 `playbooks/del-worker.yml`

**Files:**
- Create: `playbooks/del-worker.yml`

**Interfaces:**
- Consumes: `-e env_dir=<环境目录>`, `-e del_node=<节点名>`; `servers[<节点>].rootpass`、`global.k8s_user.user`、`global.rke2_data_dir` 来自 `secretsRoot.yml` / `site.yml`
- Produces: 无; 供 Task 3 的 `cmd_del_worker` 调用

- [ ] **Step 1: 写 playbook**

```yaml
---
- name: 校验下线参数
  hosts: localhost
  gather_facts: false
  tasks:
    - name: 校验 del_node 必须是 rke2_agent 中的节点
      assert:
        that:
          - del_node is defined
          - del_node | length > 0
          - del_node in groups['rke2_agent']
          - del_node not in groups['rke2_server']
        fail_msg: "必须通过 -e del_node=<节点名> 指定 [rke2_agent] 中的 worker 节点"
        quiet: true

- name: 从集群驱逐 worker 节点
  hosts: "{{ groups['rke2_server'][0] }}"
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
    - name: 检查节点是否存在于集群
      shell: |
        export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
        export PATH=$PATH:{{ global.rke2_data_dir }}/bin
        kubectl get node {{ del_node | quote }} --ignore-not-found -o name
      register: del_node_check
      changed_when: false

    - name: 驱逐节点上的 Pod
      shell: |
        export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
        export PATH=$PATH:{{ global.rke2_data_dir }}/bin
        kubectl drain {{ del_node | quote }} --ignore-daemonsets --delete-emptydir-data --force --timeout=300s
      when: del_node_check.stdout | trim | length > 0

    - name: 节点不在集群中, 跳过 drain
      debug:
        msg: "节点 {{ del_node }} 不在集群中, 跳过 drain/delete, 继续执行卸载"
      when: del_node_check.stdout | trim | length == 0

- name: 卸载 worker 节点上的 RKE2
  hosts: "{{ del_node }}"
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

- name: 从集群删除 worker 节点
  hosts: "{{ groups['rke2_server'][0] }}"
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
    - name: 从集群删除节点
      shell: |
        export KUBECONFIG=/home/{{ global.k8s_user.user }}/.kube/config
        export PATH=$PATH:{{ global.rke2_data_dir }}/bin
        kubectl delete node {{ del_node | quote }} --ignore-not-found
```

关键约束:

- 卸载 Play 必须使用 `hosts: "{{ del_node }}"` 指向单个节点, **不能** 写 `hosts: rke2_agent`
  (rke2ctl 不传 `--limit`, 否则会卸载全部 worker)
- 首个 Play 用 `assert` 保证 `del_node` 非空且属于 `[rke2_agent]`, 防止手动执行误伤
- delete node 放在卸载之后, 避免 kubelet 在 delete 与卸载之间重新注册 Node 对象
- `--limit` 不能用于本剧本: 它会同时限制 master Play, 导致 drain/delete 被跳过

- [ ] **Step 2: 语法检查**

Run: `ansible-playbook --syntax-check playbooks/del-worker.yml`
Expected: 输出 `playbook: playbooks/del-worker.yml` 且无报错 (vars_files 不参与 syntax-check)。

---

### Task 2: 新增 `playbooks/add-worker.yml` 并收敛角色打标签范围

**Files:**
- Create: `playbooks/add-worker.yml`
- Modify: `roles/rke2-agent/tasks/92-rke2-operationsManagement.yml` (两处 loop)

**Interfaces:**
- Consumes: `-e env_dir=<环境目录>`, `--limit <节点名>`; 变量 `rke2_label_nodes`、`rke2_gateway_label_nodes`
- Produces: 全量部署时变量未定义, 回退到原 `groups` 行为

- [ ] **Step 1: 写 add-worker.yml**

```yaml
---
- name: 新增 rke2-agent 节点
  hosts: rke2_agent
  vars_files:
    - "{{ env_dir }}/secretsRoot.yml"
    - "{{ env_dir }}/site.yml"
  any_errors_fatal: true
  become: yes
  become_method: sudo
  vars:
    ansible_become_pass: "{{ servers[inventory_hostname].rootpass | b64decode }}"
    rke2_label_nodes: "{{ ansible_play_hosts }}"
    rke2_gateway_label_nodes: "{{ ansible_play_hosts | intersect(groups['gateway_infra_nodes'] | default([])) }}"
  roles:
    - prepare
    - rke2-agent
```

- [ ] **Step 2: 修改角色 loop**

`roles/rke2-agent/tasks/92-rke2-operationsManagement.yml` 中:

将 `loop: "{{ groups['rke2_agent'] }}"` 改为 `loop: "{{ rke2_label_nodes | default(groups['rke2_agent']) }}"`。

将 `loop: "{{ groups['gateway_infra_nodes'] }}"` 改为 `loop: "{{ rke2_gateway_label_nodes | default(groups['gateway_infra_nodes']) }}"`。

- [ ] **Step 3: 语法检查**

Run: `ansible-playbook --syntax-check playbooks/add-worker.yml`
Expected: 输出 `playbook: playbooks/add-worker.yml` 且无报错。

---

### Task 3: `rke2ctl` 新增两个子命令

**Files:**
- Modify: `rke2ctl` — 新增 `require_worker_node` / `comment_hosts_node` / `cmd_add_worker` / `cmd_del_worker`; `main()` 分发

**Interfaces:**
- Consumes: 现有 `parse_hosts`、`require_valid_env`、`require_cmd`、`logger`、`INVENTORY_DIR`
- Produces: `cmd_add_worker <env> <node>`、`cmd_del_worker <env> <node>`; `comment_hosts_node <hosts_file> <node>`

- [ ] **Step 1: 增加节点校验函数 (放在 `parse_hosts` 之后)**

```bash
require_worker_node() {
  local env_dir="$1" node_name="$2"
  local is_worker=0 is_master=0 group host ip
  while read -r group host ip; do
    [[ "${host}" == "${node_name}" ]] || continue
    case "${group}" in
      worker) is_worker=1 ;;
      master) is_master=1 ;;
    esac
  done < <(parse_hosts "${env_dir}/hosts")
  if [[ "${is_master}" -eq 1 ]]; then
    logger error "节点 ${node_name} 属于 [rke2_server], 仅支持 worker 节点"
    exit 2
  fi
  if [[ "${is_worker}" -ne 1 ]]; then
    logger error "节点 ${node_name} 不在 ${env_dir}/hosts 的 [rke2_agent] 组中"
    exit 2
  fi
}

node_ip() {
  local env_dir="$1" node_name="$2"
  parse_hosts "${env_dir}/hosts" | awk -v n="${node_name}" '$1 == "worker" && $2 == n { print $3; exit }'
}
```

- [ ] **Step 2: 增加 hosts 注释函数**

```bash
comment_hosts_node() {
  local hosts_file="$1" node_name="$2" tmp
  tmp="$(mktemp)" || { logger error "mktemp 失败"; exit 1; }
  if awk -v node="${node_name}" '
    /^[[:space:]]*\[/ {
      section = ($0 ~ /^[[:space:]]*\[(rke2_agent|gateway_infra_nodes)\]/) ? 1 : 0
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

- [ ] **Step 3: 增加 cmd_add_worker / cmd_del_worker (放在 `cmd_del` 之后)**

```bash
cmd_add_worker() {
  [[ $# -eq 2 ]] || {
    logger error "add-worker 需要 2 个参数: 环境名 节点名"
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
  require_worker_node "${env_dir}" "${node_name}"
  require_cmd ansible-playbook "请先安装 ansible"

  logger info "开始新增 worker: ${env_name}/${node_name}"
  logger info "执行: ansible-playbook -i inventory/${env_name}/hosts"\
    "--ask-vault-pass -e env_dir=${env_dir} --limit ${node_name} playbooks/add-worker.yml"
  ansible-playbook -i "inventory/${env_name}/hosts" \
      --ask-vault-pass -e "env_dir=${env_dir}" \
      --limit "${node_name}" "playbooks/add-worker.yml"
  local rc=$?
  if [[ "${rc}" -ne 0 ]]; then
    logger error "新增 worker 失败: ${node_name} (退出码 ${rc}: 1=执行错误"\
      "2=主机不可达 3=解析错误 99=中断)"
    exit "${rc}"
  fi
  logger info "worker 新增完成: ${node_name} (退出码 0)"
  exit 0
}

cmd_del_worker() {
  [[ $# -eq 2 ]] || {
    logger error "del-worker 需要 2 个参数: 环境名 节点名"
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
  require_worker_node "${env_dir}" "${node_name}"

  local ip
  ip="$(node_ip "${env_dir}" "${node_name}")"
  local answer
  read -r -p "请确定是否下线 worker ${node_name} (${ip})? (Yes|No): " answer
  case "${answer,,}" in
    yes|y) ;;
    *)
      logger info "已取消, 未做任何变更"
      exit 0
      ;;
  esac

  require_cmd ansible-playbook "请先安装 ansible"
  logger info "开始下线 worker: ${env_name}/${node_name}"
  logger info "执行: ansible-playbook -i inventory/${env_name}/hosts"\
    "--ask-vault-pass -e env_dir=${env_dir} -e del_node=${node_name} playbooks/del-worker.yml"
  ansible-playbook -i "inventory/${env_name}/hosts" \
      --ask-vault-pass -e "env_dir=${env_dir}" -e "del_node=${node_name}" \
      "playbooks/del-worker.yml"
  local rc=$?
  if [[ "${rc}" -ne 0 ]]; then
    logger error "下线 worker 失败: ${node_name} (退出码 ${rc}: 1=执行错误"\
      "2=主机不可达 3=解析错误 99=中断)"
    logger warn "节点可能已被 drain, 如需恢复调度: kubectl uncordon ${node_name}"
    exit "${rc}"
  fi

  comment_hosts_node "${env_dir}/hosts" "${node_name}"
  logger info "已注释 ${env_dir}/hosts 中 [rke2_agent] / [gateway_infra_nodes] 的节点行"
  logger warn "secretsRoot.yml 中的 ${node_name} 密码未删除, 如需清理请执行:"\
    "ansible-vault edit ${env_dir}/secretsRoot.yml"
  logger info "worker 下线完成: ${node_name} (退出码 0)"
  exit 0
}
```

- [ ] **Step 4: main() 分发**

在 `main()` 的 `case` 中增加:

```bash
    add-worker)   shift; cmd_add_worker "$@" ;;
    del-worker)   shift; cmd_del_worker "$@" ;;
```

- [ ] **Step 5: 语法检查**

Run: `bash -n rke2ctl`
Expected: 无输出、退出码 0。

---

### Task 4: usage / tab 补全 / README

**Files:**
- Modify: `rke2ctl` — `usage()` 与 `cmd_install_completion()`
- Modify: `README.md` — 命令速查表

- [ ] **Step 1: usage() 增加命令与示例**

命令列表在 `./rke2ctl del   <环境名>` 之后增加:

```
  ./rke2ctl add-worker <环境名> <节点名>                          新增 worker 节点 (只作用于该节点)
  ./rke2ctl del-worker <环境名> <节点名>                          下线 worker 节点 (drain + 卸载 RKE2 + 注释 hosts)
```

示例区在 `./rke2ctl setup install cq-moone-k45 all` 之后增加:

```
  ./rke2ctl add-worker cq-moone-k45 cq-moone-k45-worker1      新增 worker
  ./rke2ctl del-worker cq-moone-k45 cq-moone-k45-worker1      下线 worker
```

- [ ] **Step 2: 补全脚本**

`cmd_install_completion` 的 heredoc 中:

(a) 增加 worker 节点解析函数:

```bash
_rke2ctl_workers() {
  local env="$1" hosts_file="__RKE2_REPO_ROOT__/inventory/${env}/hosts"
  local in_agent=0 line node
  [[ -f "${hosts_file}" ]] || return 0
  while IFS= read -r line; do
    if [[ "${line}" =~ ^[[:space:]]*\[([^]]+)\] ]]; then
      if [[ "${BASH_REMATCH[1]}" == "rke2_agent" ]]; then in_agent=1; else in_agent=0; fi
      continue
    fi
    [[ "${in_agent}" -eq 1 ]] || continue
    [[ "${line}" =~ ^[[:space:]]*(#|$) ]] && continue
    node="${line%%[[:space:]]*}"
    printf '%s\n' "${node}"
  done < "${hosts_file}"
}
```

(b) 命令列表加入 `add-worker del-worker`:

```
compgen -W "new del list setup add-worker del-worker download validate push help bash-completion" -- "${cur}"
```

(c) case 增加:

```bash
    add-worker|del-worker)
      if [[ "${COMP_CWORD}" -eq 2 ]]; then
        mapfile -t COMPREPLY < <(compgen -W "$(_rke2ctl_envs)" -- "${cur}")
      elif [[ "${COMP_CWORD}" -eq 3 ]]; then
        mapfile -t COMPREPLY < <(compgen -W "$(_rke2ctl_workers "${COMP_WORDS[2]}")" -- "${cur}")
      fi
      ;;
```

- [ ] **Step 3: README 命令速查表增加两行**

在 `rke2ctl setup` 行之前插入:

```
| `rke2ctl add-worker <环境名> <节点名>` | 新增 worker 节点（prepare + rke2-agent，仅作用于该节点） |
| `rke2ctl del-worker <环境名> <节点名>` | 下线 worker 节点（drain + 卸载 RKE2，自动注释 hosts） |
```

- [ ] **Step 4: 验证补全脚本语法**

```bash
sed -n '/^_rke2ctl_envs()/,/^complete -F _rke2ctl/p' rke2ctl > /tmp/rke2ctl-comp-check.sh
bash -n /tmp/rke2ctl-comp-check.sh
expect=$?; rm -f /tmp/rke2ctl-comp-check.sh; [[ ${expect} -eq 0 ]]
```

Expected: 无输出、退出码 0。

---

### Task 5: 整体验证

- [ ] **Step 1: bash 语法**

Run: `bash -n rke2ctl`
Expected: 退出码 0。

- [ ] **Step 2: shellcheck (若已安装)**

Run: `shellcheck -S warning rke2ctl || true`
Expected: 不新增 error 级别问题。

- [ ] **Step 3: playbook 语法**

Run: `ansible-playbook --syntax-check playbooks/del-worker.yml && ansible-playbook --syntax-check playbooks/add-worker.yml`
Expected: 两个 playbook 均输出 `playbook: ...` 且退出码 0。

- [ ] **Step 4: hosts 注释逻辑单测 (不触碰真实 inventory)**

```bash
tmp=$(mktemp)
printf '[rke2_agent]\nw1 ansible_host=1.1.1.1 #x\n#w2 ansible_host=1.1.1.2\n\n[gateway_infra_nodes]\nw1\nw2\n\n[rke2_server]\nw1\n' > "$tmp"
awk -v node="w1" '
  /^[[:space:]]*\[/ {
    section = ($0 ~ /^[[:space:]]*\[(rke2_agent|gateway_infra_nodes)\]/) ? 1 : 0
    print; next
  }
  section && $0 !~ /^[[:space:]]*#/ && $1 == node { print "#" $0; next }
  { print }
' "$tmp"
rm -f "$tmp"
```

Expected 输出:

```
[rke2_agent]
#w1 ansible_host=1.1.1.1 #x
#w2 ansible_host=1.1.1.2

[gateway_infra_nodes]
#w1
w2

[rke2_server]
w1
```

- [ ] **Step 5: 校验命令对不存在节点报错**

Run: `./rke2ctl add-worker sample no-such-node`
Expected: 报错 "不在 ... [rke2_agent] 组中" 且退出码 2。

- [ ] **Step 6: 展示 diff 供用户 review (不自动提交)**

Run: `git status --short && git diff`
