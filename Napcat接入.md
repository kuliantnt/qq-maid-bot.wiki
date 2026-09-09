# 用 NapCat 接入小女仆

> 最后更新：2026-09-09（v0.25.1）
> 交流群：[点击加入 QQ 群【雪主任的工坊】](https://qm.qq.com/q/iAZxBO66EE)

这篇教你把 [NapCat](https://napneko.github.io/) 连到小女仆，让她通过 QQ 私聊和群聊陪你聊天、跑命令、收待办提醒。

我们先说清楚一个前提：NapCat 是你在自己机器上跑的 QQ 协议端，负责登录 QQ、收发消息；小女仆是“大脑”，负责理解你说什么并生成回复。两者之间用 **OneBot 11 反向 WebSocket** 连起来——也就是 NapCat 主动连过来，小女仆被动等连接。

> 这篇只讲 NapCat 与 OneBot 11 怎么配、怎么用、出问题怎么查。小女仆本身的安装、模型配置和基础使用请先看 [安装手册](安装手册) 与 [使用说明](使用说明)；开发者可继续看 [开发维护文档](开发维护文档) 和 [Gateway 模块说明](https://github.com/kuliantnt/qq-maid-bot/blob/master/qq-maid-gateway-rs/README.md)。

## 当前能做什么、不能做什么

动手前先对齐预期，免得配完发现不是想的那样。

**能：**

- 通过 NapCat 走 QQ 私聊和群聊跟小女仆聊天、跑 `/todo`、`/help` 等命令
- 群里要 `@` 她才回；引用当前进程内还能命中的机器人消息也可以免 `@` 继续追问，私聊直接说就行
- 接收有序的文本、图片、文件和未知消息段；安全的远程图片可以进入图片理解，文件和不可读媒体会生成摘要，但不会解析文件正文
- 普通回复使用纯文本，也可发送标准 OneBot `image` 图片段；群主动推送可额外发送标准 `at` segment 提醒成员
- 群聊 `/rh` 暗骰可由机器人私聊发言人（需 NapCat 允许主动私聊），群里只回执结果已进入私发队列
- 待办每日提醒、RSS 推送能发到 QQ 私聊或群

**暂不能：**

- 一个小女仆进程同时连接多个 QQ 账号（要多个账号得多开进程）
- 普通回复仍不发送文件、Markdown、平台原生引用、`@` 消息段、流式输出或图片之外的其他富媒体；主动群推送的成员提醒使用 `at` segment，不属于普通回复
- 普通群消息不 `@` 也响应（引用她在当前进程中发出的可命中消息除外；直接发 `/todo` 仍需先 `@`）
- 正向 WebSocket、HTTP 上报这些别的连接方式

## 准备工作：安装并登录 NapCat

小女仆本身的安装和模型配置按 [安装手册](安装手册) 完成。这里还需要安装 NapCat，并登录将作为机器人的 QQ 账号。

### Windows

当前最省事的是 NapCat 官方 Windows AMD64 一键包：

1. 打开 [NapCatQQ Releases](https://github.com/NapNeko/NapCatQQ/releases/latest)，下载 `NapCat.Shell.Windows.OneKey.zip`。
2. 解压后运行 `NapCatInstaller.exe`，等待自动配置完成。
3. 进入生成的 `NapCat.XXXX.Shell` 目录，运行 `napcat.bat`。
4. 从启动日志打开 WebUI 地址，按页面提示登录 QQ。

这个一键包已经内置 QQ 和 NapCat，不需要另外安装 QQ。若机器不是 Windows AMD64，或希望使用已安装的最新版 QQ，可按 [NapCat 官方 Shell 安装说明](https://napneko.github.io/guide/boot/Shell) 选择 `NapCat.Shell.zip` 或其他安装方式。

### Linux

NapCat 官方 Installer 当前支持 Ubuntu 20+、Debian 10+ 和 CentOS 9。终端执行：

```bash
curl -o napcat.sh https://nclatest.znin.net/NapNeko/NapCat-Installer/main/script/install.sh
bash napcat.sh --tui
```

在 TUI 中按提示选择安装方式、完成安装并登录 QQ。Docker、AppImage、Termux 和其他系统的安装入口见 [NapCat 官方 Shell 安装说明](https://napneko.github.io/guide/boot/Shell)。

NapCat 启动后，日志会打印带随机 Token 的 WebUI 地址。确认浏览器能打开 WebUI、目标 QQ 已登录，并保持 NapCat 运行，再继续下面的小女仆配置。

## 第一步：让小女仆打开 OneBot 11 入口

先找到实际使用的 `config/.env`：

- Linux 一键安装：运行 `qbot config path`。
- Windows 一键安装：运行 `& "$HOME\qq-maid-bot\qbot.cmd" config path`。
- 手动 Release：使用发布包内的 `config/.env`。
- 源码部署：使用 `runtime/config/.env`。

打开这个文件，找到 OneBot 11 那一段，按下面的样子改：

```env
ONEBOT11_ENABLED=true
ONEBOT11_BIND_HOST=127.0.0.1
ONEBOT11_BIND_PORT=8789
ONEBOT11_WEBSOCKET_PATH=/onebot/v11/ws
ONEBOT11_ACCESS_TOKEN=把你的那串口令填这里
ONEBOT11_REQUEST_TIMEOUT_MS=10000
ONEBOT11_MAX_MESSAGE_BYTES=1048576
```

几条要注意的：

- **口令必须填**。`ONEBOT11_ENABLED=true` 但口令空着，小女仆会启动失败并提示 OneBot Token 未配置，OneBot 入口根本起不来。
- **默认只在本机监听**（`127.0.0.1`）。也就是说，默认情况下只有和女仆同一台机器的 NapCat 能连过来。想跨机器连？看后面“跨主机连接”那一节，**不要**直接把这里改成 `0.0.0.0`。
- 其它默认值一般不用动。如果以后单条消息超过 `ONEBOT11_MAX_MESSAGE_BYTES` 的限制，连接会以 `message too large` 关闭，那时再回头调大这个值。

如果你只想用 QQ 聊天入口、不接 QQ 官方机器人，把 `QQ_BOT_APP_ID` / `QQ_BOT_APP_SECRET` 留空、`QQ_BOT_ENABLED=false` 就行，官方那套不会启动。

改完保存，启动（或重启）小女仆。Linux 一键安装执行：

```bash
qbot restart
qbot status
qbot log
```

Windows 一键安装在 PowerShell 中执行：

```powershell
& "$HOME\qq-maid-bot\qbot.cmd" restart
& "$HOME\qq-maid-bot\qbot.cmd" status
& "$HOME\qq-maid-bot\qbot.cmd" logs
```

手动 Release 或源码部署则继续使用运行目录里的 `botctl.sh` / `botctl.cmd`。

看到日志里有这么一行，就说明入口已经开了：

```text
OneBot 11 reverse WebSocket listening local_addr=127.0.0.1:8789 path=/onebot/v11/ws
```

## 第二步：在 NapCat 里加一条反向 WebSocket 连接

NapCat 启动后会在日志里打印一行 WebUI 入口，长这样：

```text
07-13 21:04:42 [info] [NapCat] [WebUi] WebUi User Panel Url: http://127.0.0.1:6099/webui?token=xxx
```

把这个地址（连同 `token=xxx` 那一段）复制到浏览器打开，就进到了 NapCat 的 WebUI。然后在左侧进到**网络配置**，点**新建**，选 **WebSocket 客户端**（也就是反向 WebSocket 客户端 / Reverse WebSocket Client）。按下表逐项填：

| NapCat 里的字段 | 填什么 | 说明 |
| --- | --- | --- |
| 启用 | 先关着，填完再开 | 这个开关一打开 NapCat 就会去连女仆，所以先把别的填好再开 |
| 名称 | 随便起，比如 `女仆` | 只是给你自己看的标签，不影响连接 |
| URL | `ws://127.0.0.1:8789/onebot/v11/ws` | **只有一个 URL 输入框**，不用分别填地址/端口/路径。地址、端口、路径要拼进这一个 URL 里 |
| 上报自身消息 | **关** | 关掉是为了减少无意义的事件上报和日志噪声。小女仆本身也会过滤掉 `message_sent` 事件和自身账号发的消息，不会把它们当成别人说的话再去回，但开着仍是无谓的流量，建议保持关闭 |
| 消息格式 | **Array** | 一定选 Array（数组）。选成 string（CQ 码）女仆会直接忽略 |
| Token | 跟小女仆里那串口令**一字不差** | **只贴口令本身，前面不要加 `Bearer `**。NapCat 会自己加好前缀再发 |
| 心跳间隔 | 保持当前 WebUI 显示的默认值就行 | NapCat 按这个节奏给女仆发“我还活着”的信号，不用改 |
| 重连间隔 | 保持当前 WebUI 显示的默认值就行 | 断线后 NapCat 自动按这个间隔重连，女仆这边不用配。不同 NapCat 版本显示的默认值可能不同，未填就用其当前默认 |
| SSL 证书验证 | 用正常 `wss://` 时保持**开**；只有自签名测试证书才考虑关 | 这个只对 `wss://`（加密连接）有意义。生产环境千万保持开 |

关于 URL 怎么拼：

- **和女仆同一台机器**（最常见、默认）：`ws://127.0.0.1:8789/onebot/v11/ws`。这正是上面服务端绑死在 `127.0.0.1` 的情况，NapCat 和女仆同机才会通。
- **NapCat 在另一台机器**：默认的 `127.0.0.1` 监听是连不过去的，请用下面“跨主机连接”里的 SSH 隧道方案；**不要**在保持 `127.0.0.1` 监听的同时，又去填 `ws://女仆机器的内网IP:8789/...` 直接连，那会一直连不上。
- 如果你确实要改成内网监听直连，必须先把服务端 `ONEBOT11_BIND_HOST` 改成受控内网 IP（不能用 `127.0.0.1`），并在机器防火墙上只放行可信来源，口令同时必填。算高风险方案，默认不推荐。
- **经反代加了 HTTPS**：`wss://你的域名/onebot/v11/ws`

不用单独填“自身 QQ 号 / SelfID”这类字段——NapCat 会自动把你登录的 QQ 号告诉女仆。

填完**保存**，然后把“启用”开关打开。NapCat 就会去连小女仆。

## 第三步：确认连上了

两边都配好后，这样验证：

- 小女仆的日志里出现 `OneBot 11 client connected`，就说明握手成功了。
- 在 QQ 私聊中发送 `/ping all`，或登录已启用的部署管理控制台 `http://127.0.0.1:8787/console/`，可以看到 OneBot 已连接和脱敏后的账号信息。也可以先用 `qbot status` / `qbot.cmd status` 确认进程正常。
- NapCat 那边一般也有“已连接”的提示。

接着用另一个 QQ 给这个机器人发一句私聊“你好”，看女仆是不是回话。群里第一次对话先 `@` 她，后续也可以引用当前进程内仍可命中的机器人消息继续追问。

## 群里怎么才会回

- **私聊**：直接发，她就会处理并回复。
- **群聊**：普通消息需要 `@` 她（@ 的是这个登录的 QQ 号本身）才会接；直接发 `/todo` 也需要先 `@`。
- **引用追问**：引用当前进程运行期间由她发出、且仍能被 ref_index 命中的消息时，可以不 `@` 继续追问。ref_index 是进程内缓存；重启后引用旧消息会安全 miss，不会误触发机器人。
- `@` 她的这一下只用来“敲门”，不会把 `@女仆` 这几个字混进她真正看到的正文里；你消息里 `@` 了别人，那个 `@` 也只会作为“提到了谁”的结构信息保留，不会污染正文。

## 验证范围与证据

这里把“自动化测过”和“真实环境用过”分开记录，避免把协议推断写成兼容结论：

| 对象 | 证据等级 | 当前结论 |
| --- | --- | --- |
| NapCat | 维护者实机验证 | 已在真实 NapCat 环境完成验证；现有记录未提供逐项人工测试结果，因此不扩写未经记录的细节 |
| fake OneBot | 自动化集成测试 | 覆盖私聊、群聊 `@`、引用机器人免 `@`、引用其他成员不误触发、媒体降级、文本回复、主动推送 `at` segment 和连接异常边界 |
| 其他 OneBot 11 实现 | 未验证 | 不声明实机兼容；当前协议范围仅为反向 WebSocket 和 Array 消息格式 |

## 几个常见场景

### 跨主机连接

女仆跑在 A 机器，NapCat 在 B 机器，两台同处可信内网：

- 女仆那台保持 `ONEBOT11_BIND_HOST=127.0.0.1` 不变（**不要**改 `0.0.0.0` 暴露公网）。
- 在 NapCat 那台机器上建一条 SSH 隧道把本地端口转到女仆机器：

  ```bash
  # 在 B 机器上跑，把本地 8789 转发到女仆所在 A 机器
  ssh -L 8789:127.0.0.1:8789 你的用户名@女仆机器 -N
  ```

- NapCat 的 URL 还填 `ws://127.0.0.1:8789/onebot/v11/ws`，就走本地隧道过去了。

如果要真正对外，建议前面挂个反代做 HTTPS，URL 用 `wss://你的域名/onebot/v11/ws`，并在反代层限制来源 IP。

### 同时用 QQ 官方入口

可以同时开。`QQ_BOT_ENABLED=true` 和 `ONEBOT11_ENABLED=true` 一起开没问题，两套是独立的，一边出问题不会拖垮另一边。各自的聊天记录、待办、记忆也互不串。

### 多个 QQ 账号

当前**一个小女仆进程只认一个账号**：第一个连上的 QQ 号会“占座”，之后别的 QQ 号再连会被直接拒绝。同一台机器是可以跑多个小女仆进程的，要多个 QQ 账号就多开进程，每个进程用不同的监听端口（比如一个 8789、一个 8790），并各自有独立的运行配置和口令。

## 出问题怎么办

| 你看到的现象 | 可能的原因和处理 |
| --- | --- |
| NapCat 连不上，女仆日志里写 `rejected unauthorized OneBot 11 WebSocket connection` | 两边口令不一致。检查 NapCat 的 Token 是不是和 `ONEBOT11_ACCESS_TOKEN` 一字不差——**前面不要带 `Bearer `**（NapCat 会自己加），也别带多余空格或换行 |
| NapCat 显示连上了，但 `/ping` 里一直是未连接 | 检查 `ONEBOT11_ENABLED=true` 且口令非空；女仆日志如果没有 `OneBot 11 reverse WebSocket listening` 那行，说明入口没起来，去看启动错误信息里是不是写了 `access token is required when enabled` |
| 刚连上很快就被踢，日志说 `self_id report timed out` | NapCat 登录态可能有问题，没发任何事件；或者把 `ONEBOT11_REQUEST_TIMEOUT_MS` 调大一点再试 |
| 日志说 `different self_id is not allowed` | 这个进程已经被另一个 QQ 号占座了。要么重启女仆进程重新认号，要么确认是不是有多个 NapCat 账号连到了同一个端口 |
| 群里 `@` 了也不回 | 确认你 `@` 的就是这个登录的 QQ 号、不是别人；确认模型可用（`/ping` 看健康）；看日志有没有 `group_not_triggered`（说明那条消息没被判定为 `@` 她） |
| 群里发 `/todo` 没反应 | 普通群命令必须先 `@` 她；只有引用当前进程内仍可命中的机器人消息时才能免 `@` 继续追问。私聊可以直接发命令 |
| 私聊有反应但她不回话 | 大概率是模型没配好。查 `/ping` 和运行日志里的 Core/LLM 报错，常见是 `OPENAI_API_KEY` 没填、或模型路由指到了没配 Key 的 provider |
| 机器人好像在自言自语无限循环 | 正常不会发生——她自己的消息和 `message_sent` 事件都会被过滤掉。真出现了，先确认 NapCat 是不是正常上报了 `post_type=message_sent`，以及“上报自身消息”是不是误开了 |
| 待办/RSS 推送提示账号未连接 | 推送目标里指定的女仆账号和你连上的 QQ 号对不上，或者 NapCat 已经断开。`/ping` 能看到最近的断开原因 |

## 安全上提醒一句

- **不要把监听地址改成 `0.0.0.0` 直接裸奔公网**。默认 `127.0.0.1` 是故意的。要远程连，用 SSH 隧道或反代，并在反代上做 TLS 和来源 IP 限制。
- **口令单独生成**，别复用 QQ 密码、别复用微信服务号 Token、别复用 QQ AppSecret。
- 日志默认是脱过敏的——你不会在日志里看到完整 QQ 号、完整口令或聊天正文。这是设计如此，不是哪儿坏了。

## 想加更多功能的看这里

以下能力这篇**不**覆盖，是后续会逐步补的，现在配了也没有：

- 正向 WebSocket、HTTP 上报等其它连接方式
- 普通回复时带平台原生引用、`@` 或文件（图片已支持标准 OneBot `image` segment；群主动推送成员提醒已支持 `at` segment）
- 普通群消息免 `@`、特定群免 `@`
- 一个女仆同时连多个 QQ 账号
- 群成员变动等通知类事件做业务

想了解后续方向的开发者，可以查看仓库里的 [OneBot 11 设计任务](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/tasks/onebot11-connect.md)。
