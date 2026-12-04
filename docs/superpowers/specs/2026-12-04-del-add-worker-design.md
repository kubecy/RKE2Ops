# rke2ctl del-worker / add-worker 子命令设计

日期: 2026-12-04
状态: 已确认

## 背景

现有 `rke2ctl` 只支持按环境整体部署 master / worker, 缺少单节点扩缩容能力。运维场景中需要:

- 下线一台 worker: 从 K8S 集群优雅移除, 并卸载主机上的 RKE2
- 新增一台 worker: 在已存在的环境下把新节点加入集群

## 命令接口

```bash
./rke2ctl del-worker <环境名> <节点名>
./rke2ctl add-worker <环境名> <节点名>
```

示例:

```bash
./rke2ctl del-worker cq-moone cq-moone-worker1
./rke2ctl add-worker cq-moone cq-moone-worker1
```

### 前置条件

- `<环境名>` 对应 `inventory/<环境名>/` 已存在, 且 `hosts` 中已配置该节点
- `<节点名>` 必须位于 `[rke2_agent]` 组; 属于 `[rke2_server]` 的节点拒绝执行
- 节点需已配置 `ansible_host` 与 `secretsRoot.yml` 中的 root 密码; SSH 公钥已分发
  (未分发时先执行 `./rke2ctl setup install <环境名> ssh-copy`)

### 校验与交互

- `del-worker` 执行前交互确认 `(Yes|No)`, 展示节点名与 IP, 与现有 `del` 命令风格一致
- 两个命令都复用现有 `--ask-vault-pass -e env_dir=<env_dir>` 调用方式

## del-worker

### playbooks/del-worker.yml

剧本通过 `-e del_node=<节点名>` 接收目标节点, **不使用 `--limit`**
(`--limit` 会同时限制 master Play, 导致 drain/delete 被跳过)。

Play 0 —— `hosts: localhost` 断言:

- `del_node` 已定义、非空、属于 `groups['rke2_agent']`、不属于 `groups['rke2_server']`
- 防止手动执行剧本时误操作全部 worker

Play 1 —— `hosts: "{{ groups['rke2_server'][0] }}"` (首个 master):

1. `kubectl get node <node> --ignore-not-found -o name` 判断节点是否存在
2. 节点存在时: `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --force --timeout=300s`
3. 复制现有角色任务的 `KUBECONFIG=/home/<k8s_user>/.kube/config` 与
   `PATH=$PATH:<rke2_data_dir>/bin` 导出方式

Play 2 —— `hosts: "{{ del_node }}"` (仅目标节点):

1. `stat /usr/local/bin/rke2-uninstall.sh`
2. 存在则执行该脚本
3. 不存在则 fail, 提示脚本缺失

Play 3 —— `hosts: "{{ groups['rke2_server'][0] }}"`:

1. `kubectl delete node <node> --ignore-not-found`

delete node 放在卸载之后, 避免 kubelet 在 delete 与卸载脚本执行之间重新注册 Node 对象。

### rke2ctl 编排

- 校验环境、节点角色, 交互确认
- 执行 `ansible-playbook -i inventory/<env>/hosts --ask-vault-pass -e env_dir=<env_dir> -e del_node=<node> playbooks/del-worker.yml`
- 退出码非 0 直接退出, 不修改 `hosts`

### 成功后自动注释 hosts

由 bash + awk 按 section 处理 `inventory/<env>/hosts`:

- `[rke2_agent]` 与 `[gateway_infra_nodes]` 两个 section 中, 以该节点名开头的
  未注释行, 行首加 `#`
- 保留 `ansible_host` 与行内注释原内容
- `secretsRoot.yml` 为加密文件, 不自动修改, 仅打印手动清理提醒

## add-worker

### playbooks/add-worker.yml

结构同 `rke2-agent.yml` (`prepare` + `rke2-agent` 角色), 额外传入:

```yaml
rke2_label_nodes: "{{ ansible_play_hosts }}"
rke2_gateway_label_nodes: "{{ ansible_play_hosts | intersect(groups['gateway_infra_nodes'] | default([])) }}"
```

### 角色调整

`roles/rke2-agent/tasks/92-rke2-operationsManagement.yml`:

- node-role 标签 loop: `{{ rke2_label_nodes | default(groups['rke2_agent']) }}`
- gateway 标签 loop: `{{ rke2_gateway_label_nodes | default(groups['gateway_infra_nodes']) }}`

全量部署 (`rke2-agent.yml` / `all.yml`) 未定义这些变量, 行为保持不变;
`add-worker` 时仅对本次 `--limit` 的节点打标签, 避免 hosts 中未上线节点导致失败。

### rke2ctl 编排

- 校验环境、节点在 `[rke2_agent]` 组
- 执行 `ansible-playbook -i inventory/<env>/hosts --ask-vault-pass -e env_dir=<env_dir> --limit <node> playbooks/add-worker.yml`
- 退出码透传

## 文档与补全

- `usage()`: 增加两个命令说明、示例
- `cmd_install_completion`: 命令列表加入 `add-worker` / `del-worker`;
  第二个参数按环境补全, 第三个参数按 `[rke2_agent]` 组节点补全
- README 命令速查表补充两行

## 非目标

- 不自动修改加密的 `secretsRoot.yml`
- 不清理 `prepare` 角色创建的 LVM/挂载; `global.partition.enabled=true` 时,
  同一节点重装 (del-worker 后再 add-worker) 需先手动清理磁盘挂载
- 不支持 master 节点增删

## 验证

- `bash -n rke2ctl` 语法检查
- `ansible-playbook --syntax-check playbooks/del-worker.yml playbooks/add-worker.yml`
- shellcheck (可选)
- 不实际对真实主机执行 playbook
