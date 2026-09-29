# 女仆机器人 Wiki

> 最后更新：2026-09-29（v0.25.3 发布准备）

这里是小女仆机器人项目的使用、安装和配置文档入口。

小女仆是一个会聊天、会记事、会调用工具、能看图、能生图、能理解 QQ 语音转写，还会主动推送的轻量自托管 AI Agent 机器人。当前主线是多入口、多部署路径：QQ 官方、OneBot 11（NapCat）和微信服务号共用同一进程，Release 包、源码与 Docker 共用同一套配置中心与运维 CLI。

## v0.25.3 发布准备

> 当前已发布稳定版仍为 v0.25.2；v0.25.3 正在准备，正式可用性以 [Releases](https://github.com/kuliantnt/qq-maid-bot/releases) 为准。

* **会话摘要权限隔离**（PR #705）：新旧摘要作为非指令历史数据读取，独立系统规则禁止摘要覆盖能力、权限和工具边界；无需清空旧会话或数据库。
* **视觉候选原图保留**：普通聊天、流式和 Tool Loop 仅对非视觉候选副本降级图片，后续视觉候选仍收到原图。候选顺序不变，文本首候选成功时仍直接返回，不会自动跳过它。
* **升级边界**：无 SQLite migration、配置迁移或新增必填环境变量。真实模型识图效果需部署后验证；如需优先识图，应把支持视觉的模型放在候选链前面。

## v0.25.2 更新

* **工具成功后不再追加错误回执**（PR #701）：列车查询、联网搜索等只读工具成功后再出现退化缺参调用时，服务端调用轨迹把冗余续调关联到已有成功结果，回复只保留真实成功事实，不再在正确结果后追加参数错误块；原始失败仍回填模型并附带纠正提示，模型可以补全参数继续调用。同请求只读缓存命中的紧凑回执不再被 Train 误判为解析失败。
* **诊断与边界**：脱敏响应诊断新增 `agent_tool_attempts`，按 `round`、`result_index`、`retry_of`、`redundant_of` 记录轮次与结果关系，只输出服务端轮次和下标，不含参数、`call_id` 或正文。新目标、新日期、新选项、批量调用、写操作、超时和未知错误仍是独立失败，不会被已有成功隐藏。
* **升级提示**：本版本不新增 SQLite migration、配置迁移、必填环境变量或运行时入口；升级前仍建议备份 `config/`、`APP_DB_FILE` 和主密钥。

## v0.25.1 更新

* **基础先攻与暗骰**（PR #698）：新增 `/ri` 先攻录入和 `/init` 查看、推进、清空、维护，支持固定值、D20 修正、指定骰式、优势／劣势与批量录入；`/rh` 在私聊直接返回暗骰结果，OneBot 群聊经 Notification Outbox 私发，QQ 官方群缺少可信 C2C 目标时明确拒绝。`/rx`、`/rxh`、`/rhx` 已建立确定性边界，当前不执行骰点。
* **紧凑命令与当前玩家提醒**（PR #699）：`/init` 子命令支持 `initlist`、`initend`、`inited`、`initclr`、`initclear`、`inithelp`、`initset`、`initdel`、`initrm` 紧凑写法；`/ri18`、`/ri+5`、`/ri优势+4` 等 SealDice 风格录入复用统一解析。推进到使用默认名称录入的玩家时，QQ 官方群使用 `<@...>`、OneBot 群使用原生 `at` 结构化提醒。
* **升级提示**：先攻表只保存在进程内，重启后清空；本版本不新增 SQLite migration、配置迁移、必填环境变量或运行时入口。暗骰私发依赖 OneBot 私聊能力和 Notification Outbox，升级前仍建议备份 `config/`、`APP_DB_FILE` 和主密钥。完整用法见 [骰子使用教程](骰子使用教程)。

## v0.25.0 更新

* **统一供应商管理**（PR #691）：Web Console 供应商页新增“＋ 新建供应商”弹窗，支持 OpenCode 三预设以及 OpenAI、DeepSeek、BigModel、Gemini 等受信模板，也支持自定义 Connection 的新建、编辑、启停与删除；自定义连接使用服务端生成的独立 Credential Slot，Secret 走认证加密存储与双 revision 校验。内置供应商可一键发起最小真实连接诊断，返回分阶段状态、耗时、HTTP 状态与脱敏分类，不返回上游正文。
* **Effective Model Catalog 与本地模型覆盖**（PR #692）：程序内嵌 Models.dev 规范化快照作为模型信息事实源，可完全离线启动；支持 `config/models.json`（路径可用 `MODELS_CONFIG_FILE` 指定）本地追加、字段覆盖与 `enabled=false` 禁用，禁止覆盖 Base URL、auth、Credential、Adapter、Route、工具权限等敏感字段。
* **模型发现与管理闭环**（PR #694）：供应商卡片新增“管理模型”，读取连接自身 `/models` 并与 Catalog 合并补全显示名、上下文窗口、最大输出、模态、价格、能力及逐字段 provenance；支持搜索、筛选、分批展示，通过受保护 metadata / override API 落盘，并可把 `provider:model-id` 直接追加进现有 Route（保留候选顺序）。
* **DeepSeek Responses 接入**（PR #696）：新部署默认 DeepSeek 模型为 `deepseek-v4-flash`（Responses 协议）；旧 `deepseek-chat` / `deepseek-reasoner` 继续走 Chat Completions，协议选择在请求前完成，不根据 HTTP 错误切换。`provider_native` 搜索可通过 `deepseek:<model>` 使用原生 `web_search`；旧 Chat 模型在搜索前收到可操作的迁移提示。同时修复 Responses 流式搜索收到 `response.completed` 后等待 EOF 导致的卡死。
* **Codex Radar 修复与并发优化**（PR #693）：适配新版效能接口，`/radar codex` 的模型 IQ 榜单重新显示 Astra；陈旧额度不再误报当前 5h 暂停状态；metrics 与社区评分并发请求，最坏等待从约 30 秒收敛到一个基础请求加一个可选请求的并行窗口。
* **升级提示**：本版本不新增 SQLite migration、必填环境变量或运行时入口；`models.json` 为可选新文件，缺省时使用内嵌快照；停用或删除仍被 Route / 搜索引用的连接会被服务端拒绝并列出引用位置。升级前仍建议按常规备份 `config/`、`APP_DB_FILE` 和主密钥。详见 [配置中心](配置中心)。

## v0.24.6 更新

* **微信服务号客服长文本安全分片**（PR #690）：慢请求客服补发按 2048 个 UTF-8 字节上限和 Unicode 字符边界切分，分片按顺序发送，超过限制的整轮回复不再被微信接口直接拒绝。
* **微信客服补发并发保护**（PR #690）：同一收件人的多轮慢回复不会交错，不同收件人仍可并行；单次客服请求有超时保护，空闲收件人锁会自动回收。
* **周易起卦中文别名与带参提示**（PR #690）：`/起卦`、`/算卦`、`/卜卦` 和 `/iching` 都可发起本地起卦；带问题文本时不会回显或送入起卦流程，会提示默念后重新发送无参数命令。
* **升级提示**：本版本不新增 SQLite migration、配置迁移、必填环境变量或运行时入口；微信客服补发仍需要配置 AppID / AppSecret，升级前仍建议备份 `config/`、`APP_DB_FILE` 和主密钥。

## v0.24.5 更新

* **周易起卦命令**（PR #687）：`/算卦` 或 `/iching` 使用固定六轮三钱法在本地起卦，展示六爻、本卦、动爻、之卦和卦辞、译文、注释，结果可在当前会话中继续追问。
* **QQ C2C 静默回执**：Core 明确抑制的无正文响应不会再被 Gateway 转成空正文提示或额外消息。
* **升级提示**：本版本不新增 SQLite migration、配置迁移、必填环境变量或运行时入口；升级前仍建议按常规备份 `config/`、`APP_DB_FILE` 和主密钥。

## v0.24.4 更新

* **DND / CoC 骰子规则偏好**（PR #686）：使用 `.set dnd` / `.set coc` 为当前 conversation 选择默认 D20 / D100 和对应的 Entertainment DM 判定方向；显式骰式不受默认规则影响。
* **AI DM fallback 文案修复**（PR #686）：Provider 错误、超时或非法结构化输出时，fallback 文案从实际骰点结果派生；`.set coc` 后实际使用 D100 时不会再显示矛盾的 D20。
* **通用骰点引擎与 SealDice 兼容**（Issue #682、PR #683）：支持修正、多段骰子、重复投掷、取骰、优势/劣势、奖励/惩罚骰，以及 `/r2d6`、`.r2d6` 等常见写法。
* **本地原因与 AI DM 分流**：`/r`、`/rd` 后面的文字只作为本地原因；只有 `/roll <骰式> <问题>` 进入 Entertainment DM。DC 由 Core 根据理论范围计算，模型看不到骰值。
* **独立教程**：完整语法、示例、限制和排错见 [骰子使用教程](骰子使用教程)。
* **升级提示**：本版本新增幂等 SQLite migration `roll_preference_schema_v1`，不新增必填环境变量或运行时入口；升级前仍建议按常规备份 `config/`、`APP_DB_FILE` 和主密钥。

## v0.24.2 更新

* **轻量骰子与 AI DM 判定**（PR #679）：`/roll` 新增 `dM` / `NdM` 简单骰子表达式，例如 `/roll d100`、`/roll 2d6`，由 Core 本地生成并结算骰值。
* **自然语言 D20 判定**（PR #679）：`/roll <问题>` 由独立 AI DM 只制定并校验判定方案，Core 随后使用 CSPRNG 掷 D20，并按固定难度、DC、成功/失败和 Natural 1 / 20 规则输出结果。
* **安全降级与边界**：AI DM 看不到实际骰值，不进入普通 session、pending 或 Tool Loop；Provider 错误、超时或非法输出会明确回退为普通本地 D20。
* **升级提示**：本版本不新增 SQLite migration、配置迁移、必填环境变量或运行时入口；升级前仍建议按常规备份 `config/`、`APP_DB_FILE` 和主密钥。

## v0.24.0 更新

* **Memory 管理 API 与 Web Console**（PR #668、#669）：部署管理员可在受保护的控制台中发现目标、分页筛选、创建、编辑、归档和恢复 Memory；清空目标、停用群画像和永久删除使用 opaque reference、版本校验与二次确认，管理身份不会变成平台用户或 Memory owner。
* **Agent 回执与失败回退收口**（PR #667）：自然语言 Agent 正常成功时以可信模型最终正文为主体，搜索来源不再重复完整结果；未完成、取消或未知 Tool Loop 不会伪装成成功，确定性领域结果仍可按规则安全回退。
* **Codex Slash 彩蛋与 Todo 展示**（PR #671、#666）：新增不进入模型和 session 的白名单彩蛋命令，待办日期、截止时间和提醒时间统一显示完整中文星期。
* **升级提示**：已有数据库会自动执行 Memory revision 与管理审计字段 migration；升级前请备份 `config/`、`APP_DB_FILE` 和 `config/secrets/master.key`。Memory 管理仅在 `WEB_CONSOLE_ENABLED=true` 时注册，不新增必填配置。

## v0.23.7 更新

* **启动配置诊断**（PR #650）：`setup_required` 和 `config check` 会区分 Agent、Ops、Provider 与 Gateway 配置问题，报告安全的配置文件路径及错误首行；顶层失败保留完整错误链，日志写入 stderr，不污染 CLI 的机器可读输出。
* **联网查询参数兼容**（PR #652）：模型把可选的 `time_range` 序列化为字符串 `"null"` 时按未设置处理；无效工具参数会返回明确的本地提示，不再误报为上游网络故障。
* **Agent 最终正文边界**（PR #652）：工具调用后的模型草稿会等领域结果投影完成后再发送，只投影可信最终正文，避免错误回执与模型草稿重复出站。
* **升级提示**：本版本不新增 SQLite migration、配置迁移或运行时入口；Bootstrap / 密码重置令牌仍只在新生成时输出一次，但改为结构化 `info` 启动日志事件，升级前仍建议备份 `config/`、`APP_DB_FILE` 和主密钥。

## v0.23.6 更新

* **QQ 官方流式协议迁移**（PR #649）：QQ C2C 流式回复统一使用官方 `/stream_messages` 累计替换模型，后续请求复用同一 `stream_msg_id` 和 `msg_seq`，并严格使用连续 `index`。
* **候选正文恢复**：最终候选改写已展示正文前缀时，先完成旧 StreamSession，再以一次新的普通可见回复发送完整候选；长度回退、同长度改写和更长改写都不会丢正文或重复旧正文。
* **限流和引用索引**：HTTP 429 与 QQ `err_code=50002` 使用新 index 进行有限指数退避重试；普通 4xx、鉴权错误和其他不可重试错误不重试。`ext_info.ref_idx` 保留最近一次成功响应的非空值，complete 新值优先，缺失时沿用旧值。
* **升级提示**：本版本不新增 SQLite migration、配置迁移或运行时入口；升级前仍建议按常规备份 `config/`、`APP_DB_FILE` 和主密钥。

## v0.23.5 更新

* **知识库托管文件**（PR #644）：启用 Web Console 后，部署管理员可以上传 Markdown、查看 `pending` / `processing` / `ready` / `failed` 状态、下载、删除和重试知识文件；目录来源文档保持只读，检索结果会区分 `managed` 与 `directory` 来源。
* **知识库控制台页面**（PR #645）：新增知识库页面，支持分页、上传限制提示、状态轮询、删除确认和失败重试；窄屏、登出和上传阻断也有对应保护。
* **Agent 与 LLM 稳定性**（PR #638、#646）：Web Search 参数错误会以结构化结果反馈给 Agent 进行自纠；流式结束、SSE 尾部、Responses EOF 和回退预算边界得到修复。
* **升级提示**：本版本会自动执行知识库 V4 与控制台用户文件用途 V3 SQLite migration；升级前备份 `APP_DB_FILE`、数据库父目录下的 `console-files/`、`config/` 和主密钥。可选的 `KNOWLEDGE_MAX_FILE_BYTES` 默认 50 MiB，只影响知识库托管文件，不改变通用文件的 10 MiB 限制。

## v0.23.4 更新

* **Release 下载链路**（PR #633）：Linux / Windows 安装器支持官方源与多个代理候选的顺序回退，并在安装前校验归档结构和 SHA-256。
* **AI Radar 公开指标**（PR #636）：`/radar` 增加预测、额度、模型 IQ 和社区评分等可选数据，并按真实更新时间展示可用字段。
* **升级提示**：本版本无 SQLite migration 和必需配置迁移；升级前仍建议按常规备份配置、数据库和主密钥。

## v0.23.3 更新

* **配置中心先收口**（PR #627）：按业务场景重组配置页面，移除没有其他调用方的 Provider 连接测试入口，保留正式启动预检、自动保存、revision 冲突和 Secret 脱敏边界。
* **模型请求再讲清楚失败原因**（PR #629）：LLM 与联网搜索沿请求、首包、响应读取和 SSE 流程保留真实超时分类，不再把全部超时误报成泛化的“服务不可用”。
* **前端模块化后更容易维护**（PR #630）：配置中心和 Todo 页面按职责拆分，模型路线、筛选、创建弹窗、删除位置、特殊背景布局等交互同步优化；前端契约文档从 `web-console/docs/` 统一迁移到仓库根 `docs/`。
* **Todo 支持只写截止日期**（PR #631）：只填日期时保存 `due_date`，补填时间后才生成 `due_at`；只填时间会被明确拒绝。
* **升级提示**：本版本无新增 SQLite migration 和必需配置迁移；升级前仍建议备份 `config/`、`APP_DB_FILE` 和 `config/secrets/master.key`。

## v0.23.2 更新

* **控制台合并收口**：控制台背景状态统一为服务端权威（新增 `background_mode` 服务端字段），补全 Todo 管理页面，默认不再展示背景图，嵌入背景资源约 14.4 MB → 0.5 MB；新增 `console_user_data_background_mode_v2` migration，旧库自动补齐列、历史偏好不丢数据。
* **主题语义化**：控制台配色由三色预设重构为语义化主题 token 预设（console-dark / night-green / light），旧主题自动迁移；同步修复静态资源缓存、导航状态机、自动保存与 Secret 并发保存等问题。
* **升级提示**：本版本仅新增 `console_user_data_background_mode_v2` migration（启动时自动执行），无必需配置迁移，升级前照常备份 `config/` 与 `APP_DB_FILE`。

## v0.23.1 更新

* **Tool Loop 上下文诊断与收敛**：Tool / Agent Loop 增加分阶段上下文尺寸与内存诊断（明细默认 DEBUG 输出，PSS / PrivateDirty 采样需 `QQ_MAID_MEMORY_DIAGNOSTICS=1`）；私聊中确定性的 Todo 完成 / 恢复在快照新鲜、编号明确且会话类型匹配时直接从可见快照执行，不再携带完整聊天上下文进入 LLM，歧义、缺快照或需确认场景保持原流程。
* **联网搜索韧性**：联网搜索保留上游 HTTP 状态、Provider 与模型身份，仅对 429、502 / 503 / 504、超时和网络瞬断按固定预算补发一次；同一请求内不会重复执行不可重试的只读失败，失败日志补齐结构化字段且不记录查询正文。
* **升级提示**：本版本无新增 SQLite migration 和必需配置迁移，升级前照常备份 `config/` 与 `APP_DB_FILE` 即可。

## v0.23.0 更新

* **控制台用户数据**：独立前端可以通过受保护 API 读写当前部署管理员自己的颜色、背景文件列表和其他偏好，并上传、分页列出、读取和删除通用文件。文件 ID 与磁盘存储名由服务端生成，不使用原始文件名作为路径。
* **自定义 Provider 路由**：自定义 `openai_compatible` / `openai_responses` Provider 复用统一图片请求；模型候选保留完整 `provider:model` 身份，`provider_native` 搜索也按 Provider 路由。Responses 上游认证 401/403 会允许候选链切换。
* **升级提示**：本版本会自动执行 `console_user_data_schema_v1` SQLite migration。已有部署需要保留 `APP_DB_FILE` 父目录下的 `console-files/`，备份和恢复时连同文件内容一起保护；详细步骤见 [安装手册](安装手册) 与 [配置中心](配置中心)。

交流与答疑：[点击加入 QQ 群【雪主任的工坊】](https://qm.qq.com/q/iAZxBO66EE)

## 快速入口

| 你想做什么 | 看这里 |
| --- | --- |
| 第一次使用机器人 | [使用说明](使用说明) |
| 学习骰式、SealDice 写法和娱乐判定 | [骰子使用教程](骰子使用教程) |
| Linux 上一行装好一只机器人 | [安装手册](安装手册) |
| Windows 上一行装好一只机器人 | [安装手册](安装手册) |
| 用 Docker / GHCR 部署 | [安装手册](安装手册) · [Docker 部署](Docker) · 仓库 [Docker 文档](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/deployment/docker.md) |
| 自己部署一只 QQ 官方机器人 | [安装手册](安装手册) |
| 自己部署一只 napcat 机器人 | [用 NapCat 接入小女仆](Napcat接入) |
| 启用微信服务号文本入口 | [安装手册](安装手册) |
| 启用部署管理控制台 / 首次向导 | [安装手册](安装手册) |
| 了解控制台用户偏好与文件接口 | [仓库 API 契约](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/development/console-user-data-api.md) |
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
* [骰子使用教程](骰子使用教程)

里面包含聊天、待办、提醒、图片理解、图片生成、记忆、知识库按需检索、RSS、天气查询、AI 雷达和新用户自测表，并说明了不同入口下的行为差异。骰点完整语法单独见 [骰子使用教程](骰子使用教程)。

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
4. Docker 部署者：先看 [安装手册](安装手册) 的 Docker 章节和 [Docker 部署](Docker)，再看仓库 [Docker 文档](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/deployment/docker.md)；升级回滚与恢复包边界见 [迁移备份文档](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/deployment/migration-backup.md)。
5. 微信-only 或 OneBot-only 部署者：先按 [安装手册](安装手册) 把基础配置跑通，再按“微信服务号入口”章节或 [用 NapCat 接入小女仆](Napcat接入) 打开对应入口。
6. 需要理解配置中心、部署管理员认证、敏感值加密、主密钥备份或配置迁移：看 [配置中心](配置中心)。
7. 需要天气能力：部署前或部署后看 [和风天气配置](和风天气配置)，拿到 API KEY 和 API Host。
8. 需要从 QQ 触发固定运维命令：看 [用 `/ops` 在 QQ 里做运维](ops运维命令)；要跑 Codex 长任务再看 [用 `/ops codex` 跑长任务](ops-codex)。
9. 开发者：再看 [开发维护文档](开发维护文档)，确认模块边界、Agent Chat / Tool Loop 边界和检查命令。
10. 要自己写 Tool / 插件：接着看 [插件开发](插件开发)，按最小 Tool 示例注册、配置白名单并补充测试。
