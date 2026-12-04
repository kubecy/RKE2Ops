# rke2ctl del-master / add-master 子命令设计

日期: 2026-12-04
状态: 已确认

## 背景

`rke2ctl` 已支持单节点 worker 增删 (`add-worker` / `del-worker`)。master (control-plane + etcd)
节点缺少同等的单节点维护能力:

- 下线一台 master: 驱逐、从 etcd 成员表移除、卸载 RKE2、清理 Node 对象与 node-password secret
- 新增/重装一台 master: 清理残留的 etcd 成员、Node 对象与 node-password secret 后, 以非 init 身份加入现有集群

## 命令接口

```bash
./rke2ctl del-master <环境名> <节点名>
./rke2ctl add-master <环境名> <节点名>
```

示例:

```bash
./rke2ctl del-master cq-moone cq-moone-master1
./rke2ctl add-master cq-moone cq-moone-master1
```

### 前置条件

- `<环境名>` 对应 `inventory/<环境名>/` 已存在, 节点已配置在 `hosts` 的 `[rke2_server]` 组
- 节点需已配置 `ansible_host` 与 `secretsRoot.yml` 中的 root 密码; SSH 公钥已分发
- `del-master` 要求目标节点可达 (需要执行卸载脚本)

### 校验与交互

- 节点必须属于 `[rke2_server]`; 否则退出码 2
- `del-master` 执行前交互确认 `(Yes|No)`, 展示节点名与 IP
- `del-master` 成功后自动注释 `hosts` 中 `[rke2_server]` 的节点行; `secretsRoot.yml` 不自动修改
- 删除 `init_master=true` 节点: 允许, 结束后提示"如需全量重部署, 请为另一台 master 标记 init_master=true"
- `add-master` 拒绝 `init_master=true` 的节点: 配置模板 `{% if not init_master %}` 会省略
  `server: <VIP>:9345`, 导致新节点尝试自建集群

## del-master

### playbooks/del-master.yml

剧本通过 `-e del_master=<节点名>` 接收目标节点, 不使用 `--limit`。

**Play 0 — `hosts: localhost` 断言**

- `del_master` 已定义、非空、在 `groups['rke2_server']` 中
- `groups['rke2_server'] | length >= 2` (存在幸存 master)
- 若 `init_master=true`, debug 提示后续需重新标记

**Play 1 — 目标节点预检查 (`hosts: "{{ del_master }}"`)**

1. `stat /usr/local/bin/rke2-uninstall.sh`; 不存在则 fail
2. 该 Play 同时验证目标节点可达; 不可达则在任何集群变更前中止

**Play 2 — 幸存 master (`groups['rke2_server'] | difference([del_master]) | first`)**

1. 先 `kubectl get node <node> --ignore-not-found -o name`: 节点存在则
   `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --force --timeout=300s`
   (drain 失败即中止, 不做任何 etcd 变更); 节点已不在集群则跳过 drain
2. `include_tasks: del-etcd.yml`, 传入 `etcd_remove_node: <node>`
   (见"共享 etcd 任务")

**Play 3 — 目标节点 (`hosts: "{{ del_master }}"`)**

1. 执行 `/usr/local/bin/rke2-uninstall.sh`

**Play 4 — 幸存 master**

1. `kubectl delete node <node> --ignore-not-found`
2. `kubectl delete secret -n kube-system <node>.node-password.rke2 --ignore-not-found`

删除 Node 对象与 secret 放在卸载之后: 避免 kubelet 在清理与卸载之间重新注册 Node;
node-password secret 残留会导致重加入时报 node password rejected。

## add-master

### playbooks/add-master.yml

剧本通过 `-e add_master=<节点名>` 接收目标节点, 安装 Play 使用 `--limit <node>`。

**Play 0 — `hosts: localhost` 断言**

- `add_master` 已定义、非空、在 `groups['rke2_server']` 中
- `init_master` 未定义或为 false
- `groups['rke2_server'] | difference([add_master]) | length >= 1` (存在可用于清理的 master)

**Play 1 — 目标节点**

1. 断言 `/var/lib/rancher/rke2/server/db` 不存在; 存在则 fail, 提示先执行
   `./rke2ctl del-master` 或手动运行卸载脚本 (避免旧 etcd 数据导致重加入失败)
   — 该检查先于任何集群记录清理执行, 保证必然失败时不改动集群

**Play 2 — 幸存 master**

1. 查询节点 Ready 状态: `kubectl get node <node> --ignore-not-found -o jsonpath=...`，
   值为 `True` 则 fail (节点已在集群中运行)
2. `include_tasks: del-etcd.yml` (清理同名前缀残留成员)
3. `kubectl delete node <node> --ignore-not-found`
4. `kubectl delete secret -n kube-system <node>.node-password.rke2 --ignore-not-found`

**Play 3 — 安装 (`hosts: rke2_server` + `--limit`)**

1. 断言 `ansible_play_hosts` 仅包含 `add_master` (防止误传导致全量重装)
2. `roles: prepare + rke2-server`, play vars:
   - `rke2_add_master: true` (用于 first_master_node 回退)

## 共享 etcd 任务 `playbooks/del-etcd.yml`

在幸存 master 上执行, 变量: `etcd_remove_node`。

1. 识别 etcd 客户端证书文件名:
   `{{ global.rke2_data_dir }}/server/tls/etcd/server-client.crt` 存在则用
   `server-client.crt/key`, 否则回退 `client.crt/key`; CA 固定 `server-ca.crt`
2. 定位 etcd pod 名称:
   `kubectl get pod -n kube-system -l component=etcd --field-selector spec.nodeName=<当前主机>`,
   为空时回退 `etcd-<inventory_hostname>`
3. 输出 `etcdctl endpoint status --cluster --write-out=table` (failed_when: false, 仅展示)
4. `etcdctl member list` 获取成员表; 默认输出字段: `ID, STATUS, NAME, PEER ADDRS, CLIENT ADDRS, IS LEARNER`
5. 用 awk 按 `NAME` 前缀 `<节点名>-` 提取成员 ID (匹配全部残留/重复成员)
6. 无匹配成员: debug 提示并结束 (幂等)
7. 安全守卫:
   - 非目标成员 (NAME 不以 `<节点名>-` 开头) 的 CLIENT ADDRS 必须全部通过
     `etcdctl endpoint health --endpoints=<逗号分隔>`; 否则 fail
   - 移除后剩余成员数 (`成员总数 - 匹配数`) 必须 >= 2; 否则 fail (避免丢 quorum)
8. 逐个 `etcdctl member remove <ID>`
9. 再次 `member list` 断言无 `<节点名>-` 前缀成员

所有 etcdctl 调用通过:
`kubectl exec -n kube-system <etcd-pod> -- etcdctl ... --endpoints=https://127.0.0.1:2379
--cacert=<tls>/server-ca.crt --cert=<tls>/<client-cert> --key=<tls>/<client-key>`

说明: RKE2 静态 etcd pod 使用 hostNetwork 并挂载宿主机
`/var/lib/rancher/rke2/server/tls/etcd`, 因此 pod 内 127.0.0.1:2379 与宿主机证书路径均可用;
rke2 数据目录的 bin 下没有 etcdctl, 不依赖宿主机 etcdctl。

## 角色改动

`roles/rke2-server/tasks/91-rke2-deployServer.yml`:

在"获取集群初始化 RKE2 SERVER 节点"之后新增回退:

```yaml
- name: add-master 时未找到 init_master, 回退到首个其他 SERVER 节点
  set_fact:
    first_master_node: "{{ groups['rke2_server'] | difference([inventory_hostname]) | first }}"
  when:
    - rke2_add_master | default(false) | bool
    - first_master_node is not defined
  run_once: true
```

"等待 kube-vip 在首个 MASTER 接管 VIP 地址" 任务增加条件
`not rke2_add_master | default(false) | bool`: 新增 master 时 VIP 已由现有 master 持有,
无需也通常无法在新节点侧等待首个 master (init_master) 接管 VIP。

全量部署 (`all.yml` / `rke2-server.yml`) 不定义 `rke2_add_master`, 行为不变。

## rke2ctl 改动

- 新增 `require_master_node` (镜像 `require_worker_node`)
- 新增 `hosts_node_is_init_master`: 识别节点行内 `init_master=true|yes|1|on`
- 泛化 `node_ip`: 同时匹配 `[rke2_server]` 与 `[rke2_agent]` 节点
- 新增 `cmd_add_master` / `cmd_del_master`:
  - `add-master`: 校验 + `ansible-playbook ... -e env_dir=... -e add_master=<node> --limit <node> playbooks/add-master.yml`
  - `del-master`: 校验 + 交互确认 + `ansible-playbook ... -e env_dir=... -e del_master=<node> playbooks/del-master.yml`
  - `del-master` 成功后调用 `comment_hosts_node <hosts> <node> "rke2_server"`
- 将 `comment_hosts_node` 的 section 改为可传参 (默认 `rke2_agent|gateway_infra_nodes`)
- `main()` 分发增加 `add-master` / `del-master`

## tab 补全

- 命令列表加入 `add-master` / `del-master`
- 将 `_rke2ctl_workers` 泛化为 `_rke2ctl_group_nodes <env> <group>`:
  - `add-worker|del-worker` 第三参数使用 `rke2_agent`
  - `add-master|del-master` 第三参数使用 `rke2_server`
- 第二参数仍按环境名补全

## 文档

- `usage()` 增加命令说明与示例
- README 命令速查表与 playbooks 目录结构更新

## 非目标

- `del-master` 要求目标节点可达; 节点失联时需手动 `etcdctl member remove`, 本次不提供 `--force`
- 不自动重新分配 `init_master` 标记
- `global.partition.enabled=true` 时, 同节点重装需先手动清理磁盘挂载
- 不处理只剩 2 个成员时继续缩容 (守卫会拒绝)

## 验证

- `bash -n rke2ctl`、补全脚本语法检查
- `ansible-playbook --syntax-check` 两个新 playbook
- hosts 注释逻辑单测 (含 `[rke2_server]` section)
- 参数/角色防护用例 (worker 节点执行 del-master、init_master=true 执行 add-master 等)
- 不实际对真实集群执行
