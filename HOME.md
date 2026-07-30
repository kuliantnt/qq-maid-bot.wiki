# 女仆机器人 Wiki

> 最后更新：2026-07-30（v0.22.2）

这里是小女仆机器人项目的使用、安装和配置文档入口。

## 22.x 版本线更新

### v0.22.2

* **Todo 管理 API**（[PR #606](https://github.com/kuliantnt/qq-maid-bot/pull/606)）：部署管理员可通过受保护的全局 API 管理 QQ 官方、OneBot 11、微信入口的真实 Todo，并从可信 Todo / Session 目标取得不透明 `target_ref`；普通聊天的 owner/scope 语义不变，微信目标仍不支持主动提醒。
* **QQ 一级图文引用与模型预算**（[PR #608](https://github.com/kuliantnt/qq-maid-bot/pull/608)）：直接引用的文字与图片顺序得到保留，嵌套历史媒体不再重复恢复；结构化图片 Base64 不再挤占完整文本预算，真实模型请求内容不变。
* **群消息引用恢复**（[PR #609](https://github.com/kuliantnt/qq-maid-bot/pull/609)）：被群聊策略忽略的消息可通过轻量 RefIndex 观察支持后续引用，已下载媒体不再被低质量索引记录覆盖；成员详情补全默认关闭，临时 URL 与鉴权参数不进入索引。

### v0.22.1

* **主动推送成员提醒**（[PR #603](https://github.com/kuliantnt/qq-maid-bot/pull/603)）：群聊个人 Todo 提醒会按实际归属成员生成提醒；QQ 官方使用 `<@user_id>`，OneBot 11 使用标准 `at` segment。私聊、无明确归属的群共享 Todo 不猜测成员，无效 OneBot 成员 ID 不会阻断正文。
* **推送身份与安全边界**：成员 `user_id` 只用于成员提醒，机器人 `account_id` 只用于选择发送账号；历史通知 payload 没有 `mentions` 字段时仍按无提醒兼容读取。

### v0.22.0

* **QQ 语音回复与 Web 配置**（[PR #600](https://github.com/kuliantnt/qq-maid-bot/pull/600)、[PR #601](https://github.com/kuliantnt/qq-maid-bot/pull/601)）：QQ 官方私聊和群聊可按会话开启千问最终回复语音，TTS 默认关闭，失败时回退一次原始文字；控制台新增语音回复配置卡片。
* **Provider 与运行边界**（[PR #598](https://github.com/kuliantnt/qq-maid-bot/pull/598)、[PR #595](https://github.com/kuliantnt/qq-maid-bot/pull/595)、[PR #597](https://github.com/kuliantnt/qq-maid-bot/pull/597)）：新增 OpenCode Zen / Go 配置，未知 Slash 命令确定性收口，知识库 embedding 按小批次索引并支持失败续跑。

本版本线没有新增必需配置迁移。升级前仍请阅读 [安装手册](安装手册) 的升级章节，并备份配置、SQLite 数据库和主密钥；Docker 部署另见仓库 [Docker 文档](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/deployment/docker.md) 与 [迁移备份文档](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/deployment/migration-backup.md)。

### v0.21.3～v0.21.6

* **v0.21.6**（[PR #589](https://github.com/kuliantnt/qq-maid-bot/pull/589)、[PR #590](https://github.com/kuliantnt/qq-maid-bot/pull/590)、[PR #591](https://github.com/kuliantnt/qq-maid-bot/pull/591)）：补充 `/todo daily status` 帮助，收紧长结果与空结果搜索语义，修复 `@全体成员` 误触发。
* **v0.21.5**（[PR #587](https://github.com/kuliantnt/qq-maid-bot/pull/587)）：修复 QQ 群消息触发和 mention 正文污染，兼容稳定机器人身份与旧事件字段。
* **v0.21.4**（[PR #582](https://github.com/kuliantnt/qq-maid-bot/pull/582)、[PR #584](https://github.com/kuliantnt/qq-maid-bot/pull/584)）：对齐 QQ API v2 引用、入站归一化、图片分片上传、消息去重和被动回复分段边界。
* **v0.21.3**（[PR #579](https://github.com/kuliantnt/qq-maid-bot/pull/579)、[PR #580](https://github.com/kuliantnt/qq-maid-bot/pull/580)）：修复 `/ping` 主包版本注入、QQ 引用图文超时，并收敛工具领域边界。

小女仆是一个会聊天、会记事、会调用工具、能看图、能生图、能理解 QQ 语音转写，还会主动推送的轻量自托管 AI Agent 机器人。当前主线是多入口、多部署路径：QQ 官方、OneBot 11（NapCat）和微信服务号共用同一进程，Release 包、源码与 Docker 共用同一套配置中心与运维 CLI。

交流与答疑：[点击加入 QQ 群【雪主任的工坊】](https://qm.qq.com/q/iAZxBO66EE)

## 快速入口

| 你想做什么 | 看这里 |
| --- | --- |
| 第一次使用机器人 | [使用说明](使用说明) |
| Linux 上一行装好一只机器人 | [安装手册](安装手册) |
| Windows 上一行装好一只机器人 | [安装手册](安装手册) |
| 用 Docker / GHCR 部署 | [安装手册](安装手册) · 仓库 [Docker 文档](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/deployment/docker.md) |
| 自己部署一只 QQ 官方机器人 | [安装手册](安装手册) |
| 自己部署一只 napcat 机器人 | [用 NapCat 接入小女仆](Napcat接入) |
| 启用微信服务号文本入口 | [安装手册](安装手册) |
| 启用部署管理控制台 / 首次向导 | [安装手册](安装手册) |
| 配置迁移、备份恢复与安全升级 | [配置中心](配置中心) · 仓库 [迁移备份文档](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/deployment/migration-backup.md) |
| 配置 Agent 模型路线与白名单 | [安装手册](安装手册) |
| 了解配置中心、管理员认证与敏感值边界 | [配置中心](配置中心) |
| 配置天气查询能力 | [和风天气配置](和风天气配置) |
| 用 `/ops` 在 QQ 里做运维 | [用 `/ops` 在 QQ 里做运维](ops运维命令) |
| 用 `/ops codex` 跑长任务 | [用 `/ops codex` 跑长任务](ops-codex) |
| 参与开发或维护 | [开发维护文档](开发维护文档) |
| 自己写一个 Tool / 插件 | [插件开发](插件开发) |

## 新用户

如果你只是想知道机器人能做什么、怎么和它说话、怎么确认自己会用了，先看：

* [使用说明](使用说明)

里面包含聊天、待办、提醒、图片理解、图片生成、记忆、知识库按需检索、RSS、天气查询、AI 雷达和新用户自测表，并说明了不同入口下的行为差异。

## 部署者

如果你要在自己的服务器上运行机器人，先看：

* [安装手册](安装手册)

安装手册包含 Linux / Windows 一键安装、Docker / GHCR、Release 包安装、源码构建、可选 Web 安装、`config/.env` / `runtime.toml` / 活动 `agent.toml` 与示例 `agent.example.toml` 配置、配置中心与主密钥、部署管理员首次向导、QQ 官方、OneBot 11、微信服务号、备份恢复、启动命令、日志、升级和排障。

QQ 官方入口是可选绑定：只想用 NapCat 或微信服务号时，留空 `QQ_BOT_APP_ID` / `QQ_BOT_APP_SECRET` 即可，机器人不会尝试连接 QQ 官方 Gateway。

## 开发者

如果你要改代码、排查模块边界、运行本地检查或维护部署脚本，看：

* [开发维护文档](开发维护文档)

如果要从零自己写一个 Tool / 插件接入，看：

* [插件开发](插件开发)

## 配置专题

这些页面用于补充安装手册里比较容易卡住的外部服务或专项配置。

* [配置中心](配置中心)：`runtime.toml` / 活动 `agent.toml` 与示例 `agent.example.toml` 职责边界、部署管理员认证、`bootstrap.token`、敏感值加密、主密钥备份，以及 `config migrate` / `backup` CLI 入口
* [和风天气配置](和风天气配置)
* [用 NapCat 接入小女仆](Napcat接入)：OneBot 11 反向 WebSocket 接入 NapCat 的完整教程
* [用 `/ops` 在 QQ 里做运维](ops运维命令)：管理员白名单、固定命令、botmon 注册和异步回执
* [用 `/ops codex` 跑长任务](ops-codex)：Codex CLI、NVM、非 Git 发布目录和排障

后续如果增加更多 Provider、QQ 开放平台专项、RSS 推送等说明，也会放在这里。

## 常用地址

* 项目主页：https://github.com/kuliantnt/qq-maid-bot
* Releases：https://github.com/kuliantnt/qq-maid-bot/releases
* Issues：https://github.com/kuliantnt/qq-maid-bot/issues
* QQ 交流群【雪主任的工坊】：[点击加入](https://qm.qq.com/q/iAZxBO66EE)

## 建议阅读顺序

1. 普通使用者：先看 [使用说明](使用说明)，再按里面的新用户自测表试一遍。
2. Linux 部署者：先看 [安装手册](安装手册) 的“Linux 一键安装”章节，跟着 `qbot deploy` 一步步装好；需要分段配置时再看后面的 Release 包与 `agent.toml` 章节。
3. Windows 部署者：先看 [安装手册](安装手册) 的“Windows 一键安装”章节，用 PowerShell 安装原生控制脚本；不需要 Git Bash、MSYS2 或 Cygwin。
4. Docker 部署者：先看 [安装手册](安装手册) 的 Docker 章节与仓库 [Docker 文档](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/deployment/docker.md)；升级回滚与恢复包边界见 [迁移备份文档](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/deployment/migration-backup.md)。
5. 微信-only 或 OneBot-only 部署者：先按 [安装手册](安装手册) 把基础配置跑通，再按“微信服务号入口”章节或 [用 NapCat 接入小女仆](Napcat接入) 打开对应入口。
6. 需要理解配置中心、部署管理员认证、敏感值加密、主密钥备份或配置迁移：看 [配置中心](配置中心)。
7. 需要天气能力：部署前或部署后看 [和风天气配置](和风天气配置)，拿到 API KEY 和 API Host。
8. 需要从 QQ 触发固定运维命令：看 [用 `/ops` 在 QQ 里做运维](ops运维命令)；要跑 Codex 长任务再看 [用 `/ops codex` 跑长任务](ops-codex)。
9. 开发者：再看 [开发维护文档](开发维护文档)，确认模块边界、Agent Chat / Tool Loop 边界和检查命令。
10. 要自己写 Tool / 插件：接着看 [插件开发](插件开发)，按最小 Tool 示例注册、配置白名单并补充测试。
