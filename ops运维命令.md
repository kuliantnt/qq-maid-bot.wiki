# 用 `/ops` 在 QQ 里做运维

> 最后更新：2026-07-18  
> 交流群：[点击加入 QQ 群【雪主任的工坊】](https://qm.qq.com/q/iAZxBO66EE)


有时候你只想让机器人帮忙看一眼状态、跑个备份、采样一次监控，又不想 SSH 上服务器。`/ops` 就是干这个的。

先把预期说死：

- 它**不是**远程终端
- 你在 QQ 里**不能**指定任意程序路径
- **不能**拼 Shell、管道、重定向、`$()`
- 只能跑你事先写在配置里的固定命令

内置的 `/ops codex` 是另一条高权限入口，默认单独关闭，不会因为普通命令开了就顺带启用。Codex 专题见 [用 `/ops codex` 跑长任务](ops-codex)。

建议顺序：**先只开私聊**，确认好了再考虑群聊。

## 五分钟先跑通私聊

### 1. 先拿到你自己的稳定用户 ID

私聊机器人发：

```text
/ping
```

回复里“当前消息”那一块会直接给你完整 `user_id`。后面白名单就填这个，不要填昵称、备注，也不要自己截断。

### 2. 准备一个固定脚本

下面默认部署目录是 `/opt/qq-maid/runtime`。你的路径不一样就改，别照抄不存在的目录。

```sh
#!/bin/sh
set -eu

exec /opt/qq-maid/runtime/botctl.sh status
```

保存成：

```text
/opt/qq-maid/ops/status.sh
```

并给机器人运行账号执行权限：

```bash
chmod 700 /opt/qq-maid/ops/status.sh
```

先用**机器人实际运行账号**在服务器上手工跑一遍。能正常退出、输出也对，再交给 `/ops`。  
权限、sudo、systemd 这些，`/ops` 不会替你搞定。

### 3. 写一份私有配置

在运行目录：

```bash
cd /opt/qq-maid/runtime
cp config/ops.example.toml config/ops.toml
```

`config/ops.toml` 是私有文件，仓库会忽略它，别把真实用户 ID、群 ID、脚本路径提交出去。

最小私聊配置可以长这样：

```toml
enabled = true

[private]
enabled = true
allowed_user_ids = ["填写 /ping 返回的完整 user_id"]

[group]
enabled = false
allowed_group_ids = []

[commands.status]
program = "/opt/qq-maid/ops/status.sh"
timeout_seconds = 10
max_stdout_bytes = 4096
max_stderr_bytes = 2048
min_args = 0
max_args = 0
```

几个容易踩坑的点：

- `program` 必须是**绝对路径**
- 程序启动时不要求文件已经存在；路径写错会在真正执行时报“启动失败”
- 配置语法、参数范围、正则写坏了，机器人会**直接拒绝启动**——这是故意的，避免带着错误权限跑起来

### 4. 重启，然后私聊试一把

配置只在启动时读取：

```bash
/opt/qq-maid/runtime/botctl.sh restart
```

私聊发：

```text
/ops status
```

校验通过会先回你一句：

```text
运维任务 status 已受理，完成后会通知你。
```

脚本跑完后，结果会异步推回同一个私聊。判断标准很朴素：

| 情况 | 结果 |
| --- | --- |
| 退出码 `0` | 成功 |
| 退出码非零 | 失败 |
| 超过配置时间 | 超时 |
| 进程都起不来 | 启动失败 |

## 命令需要参数怎么办

用户参数会作为独立 argv 传给固定程序，**不会**拼成 Shell 字符串。你可以限制：

- 参数个数
- 允许的枚举值
- 完整匹配正则

比如只允许重启 `gateway` 或 `core`：

```toml
[commands.restart]
program = "/opt/qq-maid/ops/restart-component.sh"
timeout_seconds = 60
max_stdout_bytes = 4096
max_stderr_bytes = 4096
min_args = 1
max_args = 1

[commands.restart.args.0]
allowed_values = ["gateway", "core"]
```

用法：

```text
/ops restart gateway
```

脚本里最好自己再挡一层：

```sh
#!/bin/sh
set -eu

case "${1-}" in
  gateway|core) ;;
  *) echo "unsupported component" >&2; exit 2 ;;
esac

# 在这里调用固定的受控操作，不要把参数重新交给 eval 或 sh -c。
```

也可以用完整匹配正则：

```toml
[commands.inspect.args.0]
pattern = "[a-z][a-z0-9-]{0,31}"
```

同一位置同时写了 `allowed_values` 和 `pattern` 时，两项都要过。  
单条命令最多 16 个参数，单个参数最多 1024 字节；控制字符会被直接拒绝。

## 注册 botmon 监控

发布包和远程部署通常会把 `botmon.sh` 放到运行目录。它自己会解析 runtime 和 `.env`，一般**不用再包一层 wrapper**。

建议只开放只读和单次采样，别开放这些：

- `watch`：会一直循环
- `cron-install` / `cron-remove`：会改 crontab

示例：

```toml
[commands.botmon]
program = "/opt/qq-maid/runtime/botmon.sh"
timeout_seconds = 15
max_stdout_bytes = 8192
max_stderr_bytes = 4096
min_args = 0
max_args = 2

[commands.botmon.args.0]
allowed_values = ["status", "sample", "log", "alerts", "paths"]

[commands.botmon.args.1]
pattern = "[1-9][0-9]{0,3}"
```

怎么理解这组规则：

- `/ops botmon` 不带参数时，脚本默认跑 `status`
- 第 0 个参数只能是上面那几个安全子命令
- 第 1 个参数给 `log` / `alerts` 的行数用，匹配 `1` 到 `9999`

可以这样用：

```text
/ops botmon
/ops botmon status
/ops botmon sample
/ops botmon log 20
/ops botmon alerts 50
/ops botmon paths
```

改完配置记得重启：

```bash
/opt/qq-maid/runtime/botctl.sh restart
```

`program` 请改成你机器上的真实绝对路径。

## 想开群聊的话

私聊先验证通过，再开群：

```toml
[group]
enabled = true
allowed_group_ids = ["填写平台稳定群 ID"]
```

群聊要同时满足这三条：

1. 总开关和群聊开关都是开的
2. 当前群在 `allowed_group_ids` 里
3. 你在这个群里的可信角色是群主 `owner` 或管理员 `admin`

普通成员、角色拿不到、角色未知，都会被拒。  
`allowed_group_ids = []` 的意思是**一个群都不许**，不是“全部群都开放”。

群聊跑完后，结果回原群，不会偷偷私发给操作者。

## 内置 Codex 长任务

`/ops codex` 相当于让服务器上的 Codex 帮你做远程开发任务。它可能改固定工作目录里的文件，也可能跑 Cargo、Git、测试、编译器。

所以：

- 只给完全信任的管理员
- 默认关闭
- **不要**自己注册成 `[commands.codex]`

`codex`、`list`、`cancel`、`stop`、`kill`、`close` 都是保留名，写进 `[commands.<name>]` 会直接阻止启动。

入口实际启动大概是这样：

```text
<program> exec --skip-git-repo-check --ephemeral --profile <profile> --sandbox <sandbox> --cd <working_directory> --color never -- <完整任务描述>
```

人话版：

- `--skip-git-repo-check`：发布目录没 `.git` 也能跑
- `--ephemeral`：这次任务不持久化 Codex session
- 工作目录固定，聊天消息改不了
- `workspace-write` 时，Codex/Node 的安装目录必须在工作区外
- 任务超过 45 秒还在跑，会低频推“仍在运行”；结束前最多每 120 秒一条

完整配置、NVM、非 Git 发布目录和排障，见 [用 `/ops codex` 跑长任务](ops-codex)。

## 配置字段速查

| 字段 | 含义 |
| --- | --- |
| `enabled` | `/ops` 总开关，默认关 |
| `private.enabled` | 是否允许私聊 |
| `private.allowed_user_ids` | 允许的稳定用户 ID 列表 |
| `group.enabled` | 是否允许群聊 |
| `group.allowed_group_ids` | 允许的稳定群 ID 列表；空列表 = 全拒 |
| `commands.<name>.program` | 固定程序绝对路径 |
| `timeout_seconds` | 超时，1 到 3600 秒 |
| `max_stdout_bytes` | stdout 保留上限，最大 64 KiB |
| `max_stderr_bytes` | stderr 保留上限，最大 64 KiB |
| `min_args` / `max_args` | 参数个数范围，最多 16 个 |
| `commands.<name>.args.<n>.allowed_values` | 第 n 个参数允许值，从 0 开始 |
| `commands.<name>.args.<n>.pattern` | 第 n 个参数完整匹配正则 |
| `codex.*` | Codex 独立配置，详见 Codex 专题 |

默认读 `config/ops.toml`。默认路径不存在时功能保持关闭，机器人还能正常启动。  
如果你把配置放到别处，在 `config/.env` 里写：

```env
OPS_CONFIG_FILE=/opt/qq-maid-private/ops.toml
```

注意：显式指定了文件却找不到时，机器人会拒绝启动。

## 它实际怎么跑

流程可以记成这样：

```text
/ops 命令
  -> 先校验身份、权限、命令和参数
  -> 立刻回你“已受理”
  -> 后台启动固定程序
  -> 把真实退出状态和输出写进通知队列
  -> 推回原来的私聊或群聊
```

几个边界很重要：

- 通知重试只重发已经保存好的结果，**不会重新执行脚本**
- 同一条平台消息不会被重复 spawn
- 没有可信消息 ID 时，高副作用命令会直接拒绝
- 普通固定命令正常退出后，不会主动收拾它自己后台化出去的子进程；短命令脚本里别留后台任务

## 常见问题

### 回复“运维命令未启用”

看运行目录有没有 `config/ops.toml`，以及顶层是不是 `enabled = true`。  
用了 `OPS_CONFIG_FILE` 的话，确认路径对、进程读得到。

### 回复“当前未开放私聊运维命令”

把 `[private].enabled` 改成 `true`。

### 回复“你没有执行运维命令的权限”

重新私聊发一次 `/ping`，把完整 `user_id` 原样塞进 `allowed_user_ids`。

### 回复参数不合法

检查 `min_args`、`max_args`，以及对应位置的 `allowed_values` / `pattern`。  
命令按空白拆参数，不解释引号；带空格的复杂输入不适合走 `/ops`，改成短枚举，让脚本内部映射。

### 收到“启动失败”

检查：

- `program` 是不是绝对路径
- 文件在不在
- 机器人账号有没有执行权限
- shebang 指向的解释器在不在

### 收到“执行失败”

看退出码和 stderr。脚本自己打印“成功”但退出码非零，框架仍然当失败。

### 有受理回执，却一直没有结果

去看 Notification Worker、平台连接、发送权限。入队失败或平台投递失败不会伪装成成功；平台发送失败会重试结果，不会重跑脚本。

### 用脚本重启了机器人自己，最后没结果

这是当前明确限制。进程一退：

- 内存里的任务注册表没了
- 正在跑的后台任务没了
- 还没写出的结果也没了

同一条平台消息不会重跑，但也不会凭空补一条“最终结果”。需要可靠重启自身时，交给 systemd / 容器编排，并接受本轮可能只有受理回执。

## Windows 注意

`program` 还是得是绝对路径，由操作系统直接启动。优先写可直接跑的 `.exe`：

```toml
[commands.status]
program = 'C:\qq-maid\ops\status.exe'
timeout_seconds = 10
max_stdout_bytes = 4096
max_stderr_bytes = 2048
min_args = 0
max_args = 0
```

框架不会帮你调 `cmd /C` 或 PowerShell，所以别指望 `.cmd` / `.bat` / `.ps1` 在各环境都稳。复杂操作最好封成受控小 `.exe`。

## 上线前自检

- 总开关、私聊、群聊只开真正需要的范围
- 管理员和群列表用稳定 ID，不用昵称
- 每个 `program` 都是你自己控制的绝对路径
- 脚本和它的父目录，别让聊天用户或低权限账号能改
- 参数优先短枚举，必要时再上完整匹配正则
- 脚本里别用 `eval`，也别把 argv 再拼进 `sh -c`
- 超时和输出上限按真实需要设
- 用机器人运行账号手工验证：成功、非零退出、权限不足
- 先私聊，再按需开群
- 备份、重启这类命令，先想清楚幂等性和“重启自己会丢结果”这件事
