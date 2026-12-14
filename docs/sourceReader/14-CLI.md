# 14 · CLI —— freellmapi 命令行：配置生成、子进程注入、体检、provider 密钥管理

> **层级**：第四层 · 源码补齐（模块篇）。**基准**：分支 `main` · 提交 `dc8228cd`（v0.16.72）· 生成于 2026-12-14。
> **定位记法**：`完整路径` · `Symbol+N`，`+0` 为符号声明起点，偏移 = 目标行 − 声明行；文末索引只给「符号 → 文件」。
> **实测声明**：本篇全部为静态源码走读，**没有运行 CLI、没有向网关或上游发送任何请求**；涉及运行期行为处均为代码事实，不是实测结果。

---

## 0. 人话定位：网关的「装机工具箱」

网关本体（server）跑起来之后，用户手里的 Claude Code、Codex、Cline 等客户端**默认并不知道它的存在**。CLI（`cli/` 工作区，npm 包 bin 名 `freellmapi`）就是解决「最后一公里」的工具箱，各命令各司其职：

| 命令族 | 人话 | 动不动用户的配置文件 |
|---|---|---|
| `setup-*`（23 个） | 「装修队」：把网关地址和 key **写进**各客户端自己的配置文件 | 动，先备份、文件级替换、可 `--dry-run` 预览 |
| `launch` / `launch-codex` | 「临时工」：**不改任何文件**，把凭证注入子进程环境变量，用完即走 | 不动 |
| `doctor [tool…]` | 「验收员」：检查某客户端的请求**到底**发没发到这个网关 | 不动（只读配置 + 探测 `/livez`） |
| `list` | 「注册表查询」：打印支持的编码代理列表（id/protocol/baseUrlSupport），不是模型列表 | 不动 |
| `keys add/list/remove/test` | 「库房管理员」：经仪表盘 API 管理 provider 密钥 | 不动本地文件，写远端数据库 |

```mermaid
flowchart TD
    U[用户终端] --> M["cli/src/index.ts · main"]
    M --> P["parseArgs 通用参数解析"]
    P -->|setup-*| S["setup → GenerateContext → tools 样例 → applyGeneratedFiles 落盘"]
    P -->|launch / launch-codex| L["catalogs 双 roster → resolvePinnedModel → claudeLaunchEnv / codexArgs → runChild 启子进程"]
    P -->|doctor| D["diagnose → LAYER_RESOLVERS 层解析 → probeGateway /livez"]
    P -->|keys| K["runKeys → request ~/.models /api/keys 等"]
    P -->|list| T["tools 注册表打印：id\tprotocol\tbaseUrlSupport"]
    S --> G[(网关 /v1/models)]
    L --> G
    K --> A[(网关 /api/keys, /api/models)]
    D --> Z[(被检配置指向的 /livez)]
```

**边界澄清**：CLI 不是网关的运行时组成部分——server 不 import cli；cli 只通过 HTTP 与网关对话（`/v1/models` 拉目录、`/api/*` 管密钥、`/livez` 做体检）。它与仪表盘（[13-仪表盘.md](13-仪表盘.md)）是**平行的两个前端**：一个写文件/起子进程，一个渲染页面。

---

## 1. 结论速览表

| 命令 / 行为 | 结论（含锚点） | 命中章节 |
|---|---|---|
| `list` 只打印工具注册表（23 个 setup 命令 + doctor/keys/launch/launch-codex），**不列出模型** | 没有 `list-models` 子命令（文案引用不存在的命令） | §1.1 |
| `--context-window` 设计用于 Claude Code（setup-claude / launch）指定 `max` 或 token 数 | `cli/src/models.ts · parseContextWindow+0`（支持 200k/1m） | §2.4 |
| `--` 之后的所有参数（如 `launch -- --sandbox workspace-write`）传给子进程 | `cli/src/index.ts` · `ownArgs+0` 拆分本 CLI 参数、`cli/src/index.ts` · `main+7~+8` 对非 launch 命令拒绝多余选项 | §1.1 |
| provider key 共三路来源：`FREELLMAPI_PROVIDER_KEY` 环境、stdin（`cli/src/index.ts` · `readStdin+0`）、交互式 stdin（`cli/src/index.ts` · `promptForKey+7~+8` 懒加载 readline） | `cli/src/index.ts` · `promptForKey+7~+8` 按顺序使用 **supplied** → stdin（非 TTY 时 `cli/src/index.ts` · `readStdin+0`） → TTY 交互 | §2.2 |
| opencode credential 自动同步（新版要求 Node.js 22.13+ 支持 node:sqlite） | `opencode-credential.ts · syncOpencodeCredential+0` 更新 freellmapi key | §3.2 |
| 上游请求默认超时 10s（catalog 测 `/v1/models`）、医生探 `/livez` 可用 `--timeout` 抬高（默认 30s） | `cli/src/index.ts` · `catalog+0` 使用 `AbortSignal.timeout(10_000)`，`DEFAULT_PROBE_TIMEOUT_MS+0` 在 doctor | §2.3 |
| 配置合并分四种格式：json、toml、yaml/yaml-entries（支持继续合并）、env；数组可 `ownedBy` 去重后追加（`union`） | `cli/src/config-files.ts` · `renderFile+0` 按格式分派；`cli/src/config-files.ts` · `mergeJsonArray+0` 支持两种规则；`cli/src/config-files.ts` · `mergeMarked+0` / `cli/src/config-files.ts` · `markerPattern+0` 标记块 | §3.4 |
| 配置落盘二阶段：先 `planGeneratedFile` 读全合并（任一失败整批中止），再 `applyGeneratedFiles` 阶段写入（临时文件 + rename + 回滚） | `cli/src/config-files.ts` · `applyGeneratedFiles+7~+8` 三阶段：plans → staged → committed | §3.4 |
| doctor V3 层优先级：LANDED env → managed-settings.d/*.json（alphabetically last wins）→ 用户设置 → 进程 env | `managedSettingsPaths+110` dropInDir 排序逆序；`Claude Layers+173` layers[0].effective | §5.1 |
| VAULT 模式的 OpenCode（2.4+）key 存 SQLite `credential` 表，freellmapi 凭证通过 `syncOpencodeCredential +0` 更新行内值 | `opencode-credential.ts · syncOpencodeCredential +0` UPDATE credential SET value = ... WHERE integration_id = 'freellmapi' | §3.2 |
| 默认模型选择：setup 生成器偏好 `auto`（路由器自选）；launcher 必须「具体 id」，否则可能选不可用模型导致会话挂 | `cli/src/models.ts` · `resolveLaunchModel+7~+8` 用 `defaultModelId(available)`；`cli/src/tools.ts` · `primaryModel+7~+8` pin 优先；`resolveLaunchModel` 无法找到时抛 `UnknownModelError` 且文案提示 `list-models`（不存在） | §2.3 |

---

## 2. 生产视角

### 2.1 命令速查表

```
freellmapi <command> [--url URL] [--api-key KEY] [--profile NAME] [--model ID] [--context-window TOKENS|max] [--dry-run] [---- FORWARD_ARGS后传]
```

| command | 覆盖的对象 | 典型场景 |
|---|---|---|
| `list` | 工具注册表（23 个 setup 命令 + doctor/keys/launch/launch-codex），不是模型目录 | 生成器新增/移除时查阅可用子命令；排查「找不到工具」 |
| `setup-<tool>`（23 个：setup-claude / setup-codex / setup-cline / setup-continue / setup-aider / setup-opencode / setup-goose / setup-qwen / setup-roo / setup-kilo / setup-crush / setup-dsh / setup-mimo / setup-atomcode / setup-openclaw / setup-hermes / setup-pi / setup-reasonix / setup-zcode / setup-zero / setup-dyad / setup-cursor / setup-generic） | 各工具配置文件（jsonc、toml、yaml-entries、env） | 初次接入网关、首次跑 Claude Code / Codex / Continue 等 |
| `launch` | Claude Code 环境变量注入（不写文件），子进程直接运行 | 需要零持久的临时调试、CI 环境 |
| `launch-codex` | Codex CLI 环境变量注入，新闻告 provider 配置（wire_api、env_key） | 需要零持久的 Codex 临时调试 |
| `doctor [tool…]` | 检查某工具的 base URL 是否及为何不是本网关 | 配置改变后排查「为什么请求仍是内部 Anthropic/Codex socket」 |
| `keys add <platform> [--key KEY]` | 远端 provider key，验证失败键仍保留、退出 1 | 添加新 provider 后立即确认可用 |
| `keys list` | 会计数：enabled chat model 数量，受 modelScope 过滤 | 查看当前可用的模型概览 |
| `keys remove <platform> [--id ID]` | 删除 provider key | 切换到新 key/重启 service |
| `keys test <platform> [--id ID]` | 逐个检查 key 健康状态（lastHealthError、status） | 线下验证某 key 是否可用 |

### 2.2 流程图：client 初始化 → 错误监测

```mermaid
flowchart TD
    U[用户终端执行 CLI] --> M["main+536 主分发"]
    M --> P["parseArgs 解析命令与选项"]
    P -->|ownArgs 拆分--前参数 vs --后转发| POWN["ownArgs+0"]
    P -->|--context-window | PWIN["parseContextWindow"]
    M -->|setup-*| S["setup+345"]
    S --> RES["resolvePinnedModel 钉死模型并警告"]
    S --> GET["tool.generate 生成器"]
    GET --> APPF["applyGeneratedFiles 落盘：plan→staged→committed"]
    APPF -->|成功| OK["成功"]
    APPF -->|失败| ROLL["回滚已提交：反转序列 restore temp+rename 或 delete"]
    M -->|promtForKey/provider key| PROMPT["promptForKey+165"]
    PROMPT --> SUPPLIED["FREELLMAPI_PROVIDER_KEY"]
    PROMPT --> STDIN{"stdin 是否 TTY?"}
    STDIN -->|是| READSTDIN["readStdin+0"]
    READSTDIN --> PROMPT
    STDIN -->|否| INTER
    INTER --> IREAD["懒加载 readline createInterface"]
    IREAD --> RQ["rl.question 交互输入 <0> + muted 避扰"]
    M -->|launch | LAUNCHCLAUSE["launchClaude+481"]
    LAUNCHCLAUSE --> RESOLVE["resolvePinnedModel 警告"]
    LAUNCHCLAUSE --> ENV["claudeLaunchEnv+424"]
    ENV --> OUT["stderr.write CLAUDE_ROUTING_NOTE"]
    ENV --> CHILD["runChild('claude', args, env)"]
    CHILD --> CPC[子进程 Stdin inherit]
    M -->|launch-codex| LCODEX["launchCodex+508"]
    LCODEX --> PROV["codexArgs+496"]
    PROV --> ARGSPROV["与 options.args 合并"]
    ARGSPROV --> CJP["runChild('codex', args, env)"]
    CJP --> PENV["进程环境注入 FREELLMAPI_API_KEY"]
    M -->|doctor| RDOCTOR["runDoctor+521"]
    RDOCTOR --> DIAG["diagnose+367"]
    DIAG --> RESOLVELAYER["claudeLayers 或 codexLayers"]
    RESOLVELAYER --> EFFECT["layers[0].effective 第一生效层"]
    EFFECT --> PROBGW["probeGateway /livez"]
    PROBGW --> VERDICT["verdict: routed/degraded/shadowed/unreachable/unknown"]
    M -->|keys| RUNKEYS["runKeys+69"]
    RUNKEYS --> CONS["前端参数校验：动作/超时/platform/非 dryRun/多 key 指定 ID"]
    CONS --> AUTH["dashboard token 通过 --token/FREELLMAPI_DASHBOARD_TOKEN"]
    AUTH --> REQ["request() 发送 Bearer 请求 /api/keys/resolvers"]
    REQ --> ADDS["add: POST /api/keys, 立即 check 复核，失败但 key 保留"]
    ADDS --> LIST["list: GET keys + GET /api/models + modelCount 权重"]
    LIST --> REMOVE["remove: DELETE /api/keys/:id"]
    LIST --> TEST["test: POST /api/health/check/:id 后再 list，inconclusive 状态"]
```

### 2.3 条件/结果表：doctor verdict 真正的含义

| verdict | 含义 | 对用户的典型人话翻译 | 触发条件（代码） |
|---|---|---|---|
| `routed` | 所有层都是本网关，且探针确认 `/livez` 健康且是本服务 | 「完全正常」，可以信任 | `gateway.health && !overridden` 在 `cli/src/doctor.ts` · `diagnose+0~+115`（verdict 判定链后半） |
| `shadowed` | 有生效层是本网关，但低优先级层写了别的 URL，被压住 | 「你改的那个文件没生效」 | `overridden` 在 `cli/src/doctor.ts` · `diagnose+0~+115`（verdict 判定链后半） |
| `unreachable` | 生效层指向的 URL 没人应答 | 「网关没起来」 | `!gateway.reachable` 在 `cli/src/doctor.ts` · `diagnose+7~+8` |
| `degraded` | URL 能连、探针 identified 本站，但站点自报不可服务 | 「网关起来了，但它说它现在不提供请求」 | `gateway.identified && !gateway.healthy` 在 `cli/src/doctor.ts` · `diagnose+0~+115`（verdict 判定链后半） |
| `unknown` | 不认识这个工具的层解析方式，或配置文件没写 base URL | 「这个客户端我没装配置解析器，默认走厂商地址」 | `!resolve` 或 `!effective` 在 `cli/src/doctor.ts` · `diagnose+7~+8` |
| `elsewhere` | URL 有人应答但 `/livez` 看起来不像本站（同端口别的服务） | 「你指的网关是上一个服务」 | `!gateway.identified` 在 `cli/src/doctor.ts` · `probeGateway+7~+8` |

### 2.4 材料：单次命令行会话示例

**用户场景**：首次上 Claude Code，用网关转发上游免费模型。

```bash
# 0. 跑上游启动（在此处略）
docker run -d -p 3001:31415 --name freellmapi my-freellmapi

# 1. 用 list 确认有哪些 setup 子命令
freellmapi list
# 输出示例：
# claude    Claude Code    code    file    Anthropic Messages    root    setup-claude
# codex    Codex CLI    ...
# (全部 23 个 plus doctor/keys/launch/launch-codex，无 list-models)

# 2. 跑 setup-claude 生成 ~/.claude/settings.json
freellmapi setup-claude \
  --url http://localhost:3001 \
  --api-key "$FREELLMAPI_API_KEY" \
  --profile default

# 输出示例：
# Updated /Users/foo/.claude/settings.json
# Backup: /Users/foo/.claude/settings.json.backup-2026-12-14T08-25-00-123456
# Claude Code context window: 128000 tokens.
# For zero-persistence credentials, prefer: freellmapi launch

# 3. 验证真实 base URL（确认配置生效）
freellmapi doctor claude
# 输出示例：
# claude: routed (ANTHROPIC_BASE_URL http://localhost:3001)
# Exit code: 0

# 4. 用 launch 起零一会的 Claude Code（不做持久配置）
FREELLMAPI_API_KEY=x freellmapi launch --model auto
# fork 出 claude 进程，环境变量已注入 BASE_URL/AUTH_TOKEN/MODEL 等，子进程直接与网关对话，配置不会残留到文件系统
```

**诊断另一种情况**：用户改了 settings.json 手动改成 `https://prod.anthropic.com/api`，外代 proxy 仍然访问本机 3001。用 doctor 查：

```bash
freellmapi doctor claude
# 输出示例：
# claude: shadowed (ANTHROPIC_BASE_URL http://localhost:3001)
# explanation: the layer .claude/settings.json (env block) is shadowed by Claude Code MANAGED env block (has higher precedence)
# Exit code: 1
```

这个 verdict 帮助用户意识到「手动改的文件实际上没有生效」，进而去检查 `managed-settings.d/*.json` 等更高优先级层（CAS shell 导出的 `env` 快照等）。

---

## 3. 开发视角

### 3.1 命令分发与参数处理

`cli/src/index.ts` 的 `cli/src/index.ts` · `main+7~+8` 是主入口，接收 `argv`（不含 `node` / script name）。参数解析与分发逻辑：

| 步骤 | 代码位置 | 行为 |
|---|---|---|
| 解析命令与选项 | `cli/src/index.ts` · `parseArgs+65` | 识别 flag、命令、`--` 分隔符；`--context-window` 记入 `options.contextWindow` |
| 拆分本 CLI 参数与转发参数 | `cli/src/index.ts` · `ownArgs+3` | 返回 `argv.slice(0, index)`（在 `--` 之前），之后所有词放入 `options.args` |
| help 流程 | `cli/src/index.ts` · `main+7~+8` | 无命令 / `help` / `--help` / `-h` 或 keys--help → 打印 help，返回 0 |
| 标志互斥检查 | `cli/src/index.ts` · `main+7~+8` | `--token/--key/--id` 仅 keys；`--context-window` 仅 setup-claude/launch；`--api-key/--profile/--model` 仅 keys |
| the `--` 分隔符处理 | `cli/src/index.ts` · `parseArgs+31` | 遇到 `--` 向前截断；后面所有词放入 `options.args` |
| launch 命令白名单 | `cli/src/index.ts` · `LAUNCH_COMMANDS+0` (Set<`'launch','launch-codex'`>) | 只有这两个命令能通过未知选项（`unknownOption`） |
| 多余位置参数拦截 | `cli/src/index.ts` · `main+7~+8` | 除 doctor/keys/launched 命令外，如果有 `options.args[0]` 则报错 |
| `list` 命令 | `cli/src/index.ts` · `main+7~+8` | 遍历 `tools` 注册表，逐行打印 `id[tab]protocol[tab]baseUrlSupport` |
| `setup-*` 分发 | `cli/src/index.ts` · `main+7~+8` | 去掉 `setup-` 前缀，走 `cli/src/index.ts` · `setup+7~+8` |
| doctor/keys/launch 处理 | `cli/src/index.ts` · `main+7~+8` | 分别走 `runDoctor`、`runKeys`、`launchClaude` / `launchCodex` |
| 未知命令处理 | `cli/src/index.ts` · `main+7~+8` | 错误 `Unknown command` + 全文 help 打印 |
| Node 版本检查 | `cli/src/index.ts` · `unsupportedNodeVersion+7` | `<20` 时打印错误信息并退出 1 |

**关键点**：`ownArgs` 的存在让 launcher 有能力把子进程需要的参数也传给子进程（如 `--model`、`--sandbox user-write`），同时确保其他命令不会静默吞掉 typo（老代码曾在 `setup branch` 后检查 stray word 才报错，改动后提前拦截）。`LAUNCH_COMMANDS` Set 与 `--` 分隔符共同构成了「 launcher 命令可以容忍多余参数」的设计边界。

### 3.2 keys 命令的完整流程（带代码事实）

`cli/src/keys.ts` · `runKeys+69` 接收 `options`（url/timer/token/key/keyId/dryRun）和 `prompt` 回调（用于交互输入）。前置校验（`cli/src/keys.ts` · `runKeys+74~+97`）：

| 校验项 | 约束 | 代码位置 | 失败行为 |
|---|---|---|---|
| 动作必须为 add/list/remove/test | 有且仅此四者 | `cli/src/keys.ts` · `runKeys+80` | 抛 `Expected keys add, ..., . command` |
| 位置参数与动作匹配 | list 不接受 rawPlatform；add/remove/test 必须有 rawPlatform | `cli/src/keys.ts` · `runKeys+80` | 抛 `Invalid arguments for keys` |
| 非 dryRun | keys 不支持 dryRun | `cli/src/keys.ts` · `runKeys+93` | 抛 `--dry-run is not supported by keys` |
| `--key` 仅 add 用 | set 时其他动作拒绝 | `cli/src/keys.ts` · `runKeys+95` | 抛 `--key is only supported by keys add` |
| `--id` 仅 remove/test 用 | 只允许这两个动作指定 ID | `cli/src/keys.ts` · `runKeys+98` | 抛 `--id is only supported by keys remove and keys test` |
| platform 格式 | 小写字母数字下划线开头 | `cli/src/keys.ts` · `runKeys+100` | 抛 `Invalid provider platform identifier` |
| dashboard token | 必须通过 `--token` 或 `FREELLMAPI_DASHBOARD_TOKEN` | `cli/src/keys.ts` · `runKeys+102` | 抛 `Set FREELLMAPI_DASHBOARD_TOKEN or pass --token` |
| timeout 格式 | 1 <= N <= 2147483647 | `cli/src/keys.ts` · `runKeys+105` | 抛 `--timeout must be a positive integer...` |

内部 helper（嵌套函数，非导出符号）：

| helper | 功能 | 代码位置 | 关键行为 |
|---|---|---|---|
| `request+95` | 封装 GET/POST，Bearer 认证，超时，重定向错误 | `cli/src/keys.ts` · `runKeys+95` | 401/403 统报「认证失败」；Provider 错误体绝不回显；状态码非 204 时一律返回 JSON |
| `listKeys+119` | GET `/api/keys` 校验回传行形状 | `cli/src/keys.ts` · `runKeys+7~+8` | `row.id` 非安全整数或 `platform` 非字符串则抛 `invalid key list` |
| `check+128` | POST `/api/health/check/:id` → 立即复核 `listKeys` | `cli/src/keys.ts` · `runKeys+0~+116`（check 分支复核） | 验证 `result.keyId === id`，然后比对当前 key 的 `status` 与 `lastHealthError`，`inconclusive` 判断后打印状态行并返回 exit code |

四个动作的具体行为（`cli/src/keys.ts` · `runKeys+7~+8`）：

| 动作 | 核心动作 | 验证与返回 |
|---|---|---|
| add | 1. GET `/api/keys/providers` 获取合法 platform 列表（含 `keyless`）<br>2. 若平台支持 `keyless` 不提示 key，否则用 `prompt` 或 `--key` 或 stdin 或 TTY 交互<br>3. POST `/api/keys` {platform, key} 保存，返回 `id`<br>4. 立即调用 `check` 验证，失败保留 key 且退出 1 | check 成功（routed/healthy 且非 inconclusive）返回 0；check 失败退出 1（key 仍存在） |
| list | 1. GET `/api/keys` 构造 table<br>2. GET `/api/models` 获取模型列表<br>3. `modelCount` 按 platform/enabled/modelScope/keyId 过滤统计 enabled chat 模型数<br>4. 逐行打印 `ID\tPLATFORM\tMODELS\tENABLED\tSTATUS`（STATUS 经 `statusOf` 过滤为 {healthy/invalid/unknown/rate_limited/error}） | 无钥返回空；有键列出（exit 0） |
| remove | 1. 按 platform 过滤 key，若 `options.keyId` 未指定且多于 1 行则报错提示先行 list<br>2. DELETE `/api/keys/:id` 删除 | 成功返回 0 |
| test | 1. 同 add 一样按 platform 过滤 key 且允许 `keyId` 指定<br>2. 对每个 key 调用 `check`，取 max exitCode | 任一失败返回非 0 |

### 3.3 opencode credential 自动同步（OpenCode 2.4+）

OpenCode 2.4 把它存储的 freellmapi key 放在 SQLite 数据库 `opencode.db` 表 `credential`（行 `integration_id='freellmapi'`，列 `value` 存 JSON）。首次连接用 auth.json 填充该表；后续只读这个表，config 和 auth.json 变更不影响已存储行。若以前用错误 key 连接过，需要重新同步。

freellmapi CLI 新增 `opencode-credential.ts`，在 `setup-opencode` 后一步调用（`cli/src/index.ts` · `setup+7~+8`（opencode 同步尾段））：

| 符号 | 功能 | 关键逻辑 |
|---|---|---|
| `cli/src/opencode-credential.ts` · `opencodeDbPath+3` | 找 `~/.local/share/opencode/opencode.db`（或 via `$XDG_DATA_HOME`） | `XDG_DATA_HOME ?.trim() || path.join(homeDir, '.local', 'share')` |
| `cli/src/opencode-credential.ts` · `nodeSqliteOpener+7` | 懒加载提取 `node:sqlite`：22.13+ 或 Electron on Node 22 |
| `cli/src/opencode-credential.ts` · `syncOpencodeCredential+7~+8` | 1. 检库是否存在；2. 检 SQLite driver；3. `PRAGMA busy_timeout=3000`；4. 查表 `credential` WHERE `integration_id='freellmapi'`<br>5. 遍历每行：JOSN.parse `value`，比对 `key` 与本次 API key<br>6. 若不同，更新 SET `value = ..., time_updated = now` WHERE `id`<br>7. 返回 `CredentialSync` 状态 | 不插入行；只 upsert 已有行 |
| `cli/src/opencode-credential.ts` · `credentialSyncNote+7~+8` | 输出建议字符串：updated / unavailable（缺 driver）/ failed | 用于 setup-opencode 的 notes 最后追加 |

**交互说明**：若用户安装了具备 `node:sqlite`（Node 22.13+ 或 Electron 28+）的 OpenCode 2.4+，freellmapi 在 setup-opencode 后会自动同步 key；若 OpenCode 由旧的 launcher 跑、或在此 Node.js 环境， 则 `unavailable` 状态建议用户手动删除 `credential` 表行或重新跑 Connect。此字段后续在勘误表注明「provider key 存在两套快照（文件 + DB），DB 以此为准」。

### 3.4 配置落盘：二阶段提交与冲突处理

`app GeneratedFiles` 的落盘逻辑从单文件原子写升级到全文件级并发防塌：

| 阶段 | 符号 | 行为 |
|---|---|---|
| 读全合并 | `cli/src/config-files.ts` · `planGeneratedFile+7~+8` | 对每个生成文件：<br>1. 检文件是否存在 → `plan.exists`<br>2. 读旧内容 → `plan.previous`<br>3. `renderFile` 按格式调用合并函数（见 §3.5）<br>4. 比较新旧 → `plan.changed` |
| 阶段化写入 | `cli/src/config-files.ts` · `applyGeneratedFiles+7~+8` | **三个阶段**：<br>1. `staged`：全部规划失败时跳过；对每个 changed：<br> a. `mkdir -p` 静默<br> b. `cat` 写临时文件（`mode:0o700`（敏感）/ `0o600`（已存在保持原权限））使用 flag `'wx'`（原子替换）<br> c. 若原文件存在，复制备份 `<path>.backup-TIMESTAMP-RANDOMUUID.0600`（`COPYFILE_EXCL` 避覆盖）<br>2. `committed`：在 rename 前用 `fs.readFileSync` 再确认原文件没被外部改（否则抛「Configuration changed」），然后 `fs.renameSync` 临时文件覆盖原文件，并将结果填入 `plan.backupPath`<br>3. 异常回滚：catch 分支逆序 restore 已提交的 write（用 backup 恢复，或删云原文件） |
| dry-run 简省 | `cli/src/config-files.ts` · `applyGeneratedFiles+7~+8` | 若 `options.dryRun=true` 则只生成 plans，不执行 staged/committed，直接返回 plans 转成的 `ApplyResult[]` |

**冲突处理细节**：

| 合并格式 | 核心函数 | 冲突策略 |
|---|---|---|
| json | `cli/src/config-files.ts` · `mergeJson+28`, `applyPatch+44`, `mergeJsonArray` | 递归 merge 对象；按 dot 路径（如 `providers.azure.key`）`arrays` 规则处理数组字段；`undefined` delete 目标键（`applyPatch` 检查 `next === undefined`） |
| yaml/yaml-entries | `cli/src/config-files.ts` · `mergeYamlDocument+7~+8`, `applyPatch` | 基于 `yaml` 的 Document API 进行 tree 操作：`setIn` 写入、`deleteIn` 删除、`getIn(true)` 允许访问内部节点无需 trim；entries 模式对应 cordis patch 格式：外层 SEQ ⟨{id,config}⟩，按 `id` 排序去重（`applyPatch` 对序列项用 `add` 而非覆盖） |
| toml | `cli/src/config-files.ts` · `mergeToml+7~+8`, `splitTomlSections+285`，`tomlBlocks+270` | 1. split `generated` → `generatedRoot`（顶键族）+ `generatedTables`（`[[array]]` 头块）<br>2. 对原文件同法 split → `existingRoot` + `existingTables`<br>3. 保留顶层键在 `existingRoot` 中不在 `generatedRoot` 的行；同时匹配 table 名字在 `existingTables` 中的丢弃其整块（`drop table` 行逻辑）<br>4. `[[array]]` 同名 entry 仅当组 key 和值均匹配时覆盖；否则保留全部 entry 并在末尾追加（`droppedArray` 逻辑） |
| env | `cli/src/config-files.ts` · `mergeEnv+7~+8` | 按行 `KEY=val` 贪心替换；未被显式写入的 key 保留原样；若 line 匹配 `if (separator<1 \|\| line.trimStart().startsWith('#'))` 不做任何处理 |

**二阶段提交的价值**：先读全合并任一失败则整批中止不留半改状态；写入时用 `rename` 替换实现原子性；并发保护在 rename 前又加了一层 `readFileSync compare`，避免修改 README 时被其他进程同时间写入覆盖；回滚策略保证即使中途出错也能恢复已有文件。

#### 3.5 合并函数的符号表

| 函数 | 格式分支 | 符号 | 关键细节 |
|---|---|---|---|
| `mergeJson` | json | `cli/src/config-files.ts · mergeJson+28` | 使用 `jsonc-parser` 的 `parse/render`，`allowTrailingComma`、`disallowComments` 决定注释保留；`formattingOptions` 写入 writer |
| `mergeJsonArray` | json 数组 | `cli/src/config-files.ts · mergeJsonArray+19` | `ownedBy`：过滤旧项中所有 `ownedBy` 字段均匹配者再追加；`union`：仅过滤严格相等的人再追加 |
| `mergeYamlDocument` | yaml / yaml-entries | `cli/src/config-files.ts · mergeYamlDocument+81` | `entries` 模式时把 `value` 转为 `[{id,config}]` 序列；关联 cordis patch 文件的有序插入；`setIn` / `deleteIn` 接受任意 path |
| `mergeMarked` | 标记块 | `cli/src/config-files.ts · mergeMarked+132` | 块内匹配 `<regexp>^[ \\t]*(?:#|//) freellmapi:start[\\s\\S]*?^[ \\t]*(?:#|//) freellmapi:end\\s*$`；有则 replace 整段，无则追加并自动补换行分隔符 |
| `markerPattern` | 二次匹配用 | `cli/src/config-files.ts · markerPattern+125` | 返回正则，用于 `replace` / `test` |
| `mergeContinueYaml` | 特殊 yaml（FreeLLMAPI provider） | `cli/src/config-files.ts · mergeContinueYaml+179` | 检查 `generated` 是否缺少 `name/version/schema`；若 `existing` 有 `models:` key 则在其后插入或替换已有 FreeLLMAPI ENTRY |
| `removeYamlKeys` | yaml 冲突清理 | `cli/src/config-files.ts · removeYamlKeys+154` | 移除顶键在 `generatedYamlKeys` 集合中的行，并去除多余的空行 |
| `continueModelLines` | 提取模型行 | `cli/src/config-files.ts · continueModelLines+170` | 找 `models:` 行索引到 `# freellmapi:end` 之间的行作为生成模型行（provider） |
| `mergeYaml` | yaml（普通） | `cli/src/config-files.ts · mergeYaml+219` | 有 `# freellmapi:start/end` → `mergeMarked`；否则先移除冲突顶键（`removeYamlKeys`）；再标记插入 |
| `mergeToml` | toml | `cli/src/config-files.ts · mergeToml+303` | `splitTomlSections` → root 改前插、table 改后插；`[[array]]` 覆盖规则按 `table header \0 entry name` 匹配；结果用 `# freellmapi:start/end` 包裹各段 |
| `mergeEnv` | env | `cli/src/config-files.ts · mergeEnv+348` | key 按行存在则替换，新增补在末尾；保留第一行空行（全空原文件）不产生空首行 |
| `renderFile` | 总分发 | `cli/src/config-files.ts · renderFile+374` | 按格式选择对应合并函数；不规则格式（toml/yaml/env）采用 `content` 字段逐块标记替换 |

### 3.6 catalog 与 resolvePinnedModel：模糊模型判定

`cli/src/index.ts` · `catalog+0` 请求 `/v1/models` 带 `?available=true`（默认10s 超时），非 200/204 必写错信息；`cli/src/index.ts` · `catalogs+0` 先拉 available（必需），再尽力拉 full（`availableOnly=false`）：

| 阶段 | 符号 | 行为 |
|---|---|---|
| catalog（可用名字册） | `cli/src/index.ts · catalog+221` | 默认10s超时；`stack amplify` 错误码为人话报错；不满 200 截前 200 字符 |
| catalogs（全量名字册） | `cli/src/index.ts · catalogs+268` | full 失败时降级为 `available` 并记录错误到 `degradedReason`；**只记录不静默恢复** |
| resolvePinnedModel | `cli/src/index.ts · resolvePinnedModel+290` | 接收 `requested`、`rosters`、warn 回调。若 `rosters.degradedReason` 存在则 warn（调用者如 `setup$+9` 或 `launchClaude$+485`）。若 `resolved.unavailable` 则 warn（模型存在但暂时不可服务）。返回 `ResolvedModel { id, contextWindow?, unavailable }` |
| UnknownModelError | `cli/src/models.ts · UnknownModelError+22` | `cli/src/models.ts` · `resolveLaunchModel+7~+8` 在找不到模型时抛，错误文案为「No model 'ID' in this gateway's catalog. Did you mean: X,Y,Z? Run `freellmapi list-models` to see what is registered.」 |

**对立澄清**：在当前代码中，`list` 打印的是工具注册表（23 个 setup 子命令），而不是占位符列表；`models.ts` 错误文本错误地号召使用不存在的 `list-models`，这是一个已知矛盾，会在 §4 的事实勘误中指明。

### 3.7 CLAUDE_ROUTING_NOTE：模型 picker 显示

`CLAUDE_ROUTING_NOTE` 为字符串每行固定内容：

> Claude names in the model picker are routing labels. The gateway may select a different model. Check the request log or the response model to see which one answered.\n

在两个时机写入 stderr（均不干扰终端输入）：
- `setup+388 ... && process.stderr.write(CLAUDE_ROUTING_NOTE)`（setup-claude 在 setup 完成后）
- `cli/src/index.ts` · `launchClaude+7~+8` 在子进程 fork 前 stderr.write

其目的是提醒用户，「系统在 model picker 中显示的模型名实际是路由 label，网关可能选择不同的实际模型」。

---

## 4. 证据边界与缺口

### 4.1 已核实项（源码）

| 命令 / 行为 | 符号 | 状态 | 备注说明 |
|---|---|---|---|
| `list` 只打印工具注册表（23 个 setup + doctor/keys/launch/launch-codex） | `cli/src/index.ts` · `main+7~+8` | ✅ 源码可证 | 无 list-models 分支，论文输出三列表（id/protocol/baseUrlSupport） |
| 模型查询文案错误：UnknownModelError 提示 `list-models` | `cli/src/models.ts` · `resolveLaunchModel+7~+8` | ✅ 源码可证 | 这是一个未修复的文案问题 |
| `--context-window` 支持 200k/1m 后缀 | `cli/src/models.ts` · `parseContextWindow+7~+8` | ✅ 源码可证 | `parse+44` 正则匹配 `\d+(?:\.\d+)?([km]?)`；tokens 计算含 1M 结尾 |
| `--` 之后所有参数传给 launcher 子进程 | `cli/src/index.ts` · `ownArgs+3`, `cli/src/index.ts` · `parseArgs+31` | ✅ 源码可证 | `ownArgs` 拆前 `--`，之后全部进 `options.args`；`cli/src/index.ts` · `main+7~+8` 对非 launch 拒绝多余参数 |
| provider key 三路来源（环境/stdin/TTY 交互） | `cli/src/index.ts` · `promptForKey+7~+8` | ✅ 源码可证 | 按顺序使用 `process.env.FREELLMAPI_PROVIDER_KEY?.trim() || (TTY ? '' : await readStdin()) || readline 交互` |
| stdin 超时提示（1s） | `cli/src/index.ts` · `readStdin+0~+23`（1s 提示 unref） | ✅ 源码可证 | `hint.unref?.()` 在 1s 后使提示不可见，避免在非 TTY 的管道里无止尽等待 |
| opencode-credential 自动同步 | `cli/src/index.ts` · `setup+7~+8`（opencode 同步尾段） + `opencode-credential.ts` | ✅ 源码可证 | setup-opencode 完成后调用 `credentialSyncNote(syncOpencodeCredential(...))`；依赖 node:sqlite |
| config 合并四种格式与数组规则 | `renderFile` × 多函数 | ✅ 源码可证 | 各 merge_* 函数已一一代码核实 |
| 配置落盘二阶段与并发保护 | `applyGeneratedFiles` × 三阶段 | ✅ 源码可证 | staging + committed + rollback 在 `applyGeneratedFiles` 中完整实现 |
| doctor layer 优先级（managed-settings.d 逆序） | `managedSettingsPaths+110` | ✅ 源码可证 | `fs.readdirSync` 排序后再 `reverse()` 保证字母序最后者 mix 最后 |
| doctor engineered verdict 含义 | `cli/src/doctor.ts` · `diagnose+0~+115`（verdict 判定链后半）。每 verdict 条件 | ✅ 源码可证 | 已成表 §2.3 记录每个 verdict 的触发条件与用户翻译 |
| keys check 复核逻辑 | `cli/src/keys.ts` · `runKeys+0~+116`（check 分支复核） | ✅ 源码可证 | check 后重新 listKeys，依据 `lastHealthError` 与当前 status 判定 inconclusive |

### 4.2 未核实项（源码/运行期）

| 项 | 待核实方式 | 原因 |
|---|---|---|
| keys list 的模型计数精度（modelScope 过滤逻辑） | 运行 `freellmapi keys list` 观察模型数是否符合规则 | 静态无法确认 provider 实际返回的 `modelScope` 值 |
| mergeJson/mergeYaml 在真实复杂文件下的边界反应 | 静态走读无法覆盖所有边界情况（嵌套深度、特殊字符、Unicode 等） | 需要真实文件测试 |
| opencode credential 与真实 OpenCode 2.4 运行态的同步行为 | 运行 OpenCode + freellmapi setup-opencode + 手动改 key + 重启观察 | 运行期交互 |
| doctor 时 `connected via @` 的 network delay | 整体健康检查前端未实现 | 属于 dashboard 层需求 |

### 4.3 事实勘误（已回源码核实的矛盾）

| 旧稿说法 | 新实现 | 原因与修正 |
|---|---|---|
| 「21 个 setup-* 子命令」 | 全局 23 个（+ zero + dyad），`setup-*-cursor/generic/cursor` 指向 guide 类生成器 | 注册表 `cli/src/tools.ts` · `metadata+0` 已更新，需重列 23 个（见 §1） |
| `list` 命令说「打印模型列表」 | `list` 打印工具注册表，模型列表在 `keys list` 中通过计数展示 | 命令表与流程图需修正 |
| `--model` 可用于 `keys` 命令 | 代码校验 `key`/`id` flags 仅限 `add`；`list/remove/test` 不接受 | §1 的互斥校验已反映 |
| `launch` 默认注入 `ANTHROPIC_MODEL=auto` | launcher 必须「具体 id」，`resolveLaunchModel` 可只选可用模型 | 律：launcher 默认选具体 |



---

## 5. 术语速查表

| 术语 | 人话解释 |
|---|---|
| CLI | SourceReader 第 14 篇对象：npm 包 `freellmapi` 在工作区 `cli/` 下的命令行入口 |
| bin | package.json 的 `bin.freellmapi` 字段，npm 安装后链接到 PATH |
| roster | 模型名册：`available roster`（/v1/models?available=true，此刻能服务的）<br>`full roster`（/v1/models 不加参数，注册过的全部）；无全量 roster 则无法区分「未知模型」与「配额耗尽」 |
| degradedReason | 全量 roster 拉取失败时记录的原因字符串，有值说明「未知模型」判定不再可靠 |
| pinned model / pin | 通过 `--model` 显式指定本次使用的模型 id |
| auto | 语法关键字，表示「让网关路由器逐请求挑最合适的模型」，（setup 生成器默认值，launcher 必须「具体 id」） |
| fusion | 保留关键字，多模型扇出聚合；生成器默认值刻意避开它 |
| GenerateContext | setup 传给生成器的上下文对象，包含 url/apiKey/profile/models/homeDir/requestedModelId/contextWindow/detectedClient/codexHome |
| ToolDefinition | 由 metadata 生成的生成器描述类型，包含 id/name/category/configType/protocol/baseUrlSupport/command/docsUrl/generate 函数 |
| guide 类生成器 | 不写文件只打印指引的生成器（dyad/cursor/generic），对应 `configType='guide'` |
| JSONC | 允许注释和尾逗号的 JSON 方言，`mergeJson` 使用 jsonc-parser 容错解析 |
| ownedBy / union | 数组合并规则：前者匹配所有字段则删旧项再追加；后者保留旧项值再补缺 |
| 标记块 | `# freellmapi:start` 到 `# freellmapi:end` 之间的生成内容，re-run 时整段替换 |
| 二阶段提交 | 先合并全部文件（plan），再逐个原子写入并备份；任一失败整批中止；已提交部分可安全回滚 |
| 原子写 | 写临时文件再 `rename` 覆盖，保证写进程看到半截文件 |
| dry-run | 只预览 diff 不真写盘 |
| stdio inherit | 子进程直接共用父进程的 stdin/stdout/stderr |
| SIGINT / SIGTERM | Ctrl-C 信号 / 终止信号；wrapper 忽略前者、转发后者 |
| /livez | 网关存活探针端点，返回 `{status,version,uptime_s}` |
| identified | doctor 探针术语：应答体同时有 status + version + uptime_s 且 status='ok' 时认为「是这个服务」 |
| shadowed | doctor verdict：你改的配置层被更高优先级层压住没生效 |
| degraded | doctor verdict：路由正确且身份确认，但网关自报不能服务 |
| dashboard token | keys 命令用的 Bearer token（`FREELLMAPI_DASHBOARD_TOKEN`），非 unified API key |
| unified API key | 网关对外统一密钥（`FREELLMAPI_API_KEY`），CLI 拉目录和 launch 注入用它 |
| keyless provider | 不需要密钥的 provider（配合无鉴权网门），keys add 时不提示输入 key |
| inconclusive | keys check 术语：服务器保留了旧状态且有 lastHealthError，本次检查结果不可信 |
| modelScope | 一把 provider key 被限定只服务哪些模型的过滤规则；list 的模型计数要尊重它 |
| TTY | 交互式终端；非 TTY 时 `promptForKey` 拒绝交互提示 |
| ownArgs | 本 CLI 自己解析的那段参数（`--` 分隔符之前），其余 `--` 之后全部传给儿子进程 |
| unknownOption | launcher 命令允许的额外参数设置名字，其他命令会报错 |
| contextWindow | 模型上下文 Token 数量；`auto` 在场时取池中多数模型能承载的窗口（`chosenContextWindow`） |
| max_context_window | 模型最大的能处理的窗口（仅 auto 模型有该字段） |
| LAYERS RESOLVERS | doctor 层解析注册表 keys：{'claude': claudeLayers, 'codex': codexLayers} |
| STATUS OF | keys 状态过滤函数：仅输出 {'healthy','invalid','unknown','rate_limited','error'}，否则视作 unknown |
| MODEL COUNT | keys list 的计数逻辑：enabled + 同 platform + key 模型过滤 + custom ids 过滤 |

---

## 源码索引（符号 → 文件，不给行号）

| 符号 | 文件 |
|---|---|
| main / parseArgs / ownArgs / readStdin / promptForKey / recordStdin / validateProfile / parseTimeout / catalog / catalogs / resolvePinnedModel / help / setup / runChild / launchClaude / claudeLaunchEnv / codexArgs / launchCodex / runDoctor / list / isDirectExecution / unsupportedNodeVersion / LAUNCH_COMMANDS / unsupported | `cli/src/index.ts` |
| resolveLaunchModel / defaultModelId / contextWindowOf / chosenContextWindow / parseContextWindow / UnknownModelError / ResolvedModel | `cli/src/models.ts` |
| metadata / tools / getTool / primaryModel / catalogModels / contextWindow / outputLimit / claude / codex / cline / continueDev / aider / opencode / goose / qwen / roo / kilo / crush / dsh / mimo / atomcode / openclaw / hermes / pi / reasonix / zcode / zero / dyad / cursor / generic | `cli/src/tools.ts` |
| renderFile / mergeJson / mergeJsonArray / mergeYamlDocument / mergeYaml / mergeContinueYaml / removeYamlKeys / continueModelLines / mergeMarked / markerPattern / mergeToml / mergeEnv / planGeneratedFile / applyGeneratedFiles / applyGeneratedFile / printDryRunDiff / ApplyResult / PlannedWrite / StagedWrite | `cli/src/config-files.ts` |
| diagnose / probeGateway / claudeLayers / codexLayers / LAYER_RESOLVERS / DOCTOR_TOOLS / formatReport / exitCodeFor | `cli/src/doctor.ts` |
| runKeys / keysHelp / gatewayRoot / modelCount / statusOf | `cli/src/keys.ts` |
| detectChatGptClient / clientNotes / desktopAppPath / executableOnPath / DetectedClient | `cli/src/detect.ts` |
| syncOpencodeCredential / credentialSyncNote / nodeSqliteOpener / opencodeDbPath / SqliteLike / OpenSqlite / PROVIDER_ID | `cli/src/opencode-credential.ts` |
| ToolDefinition / GenerateContext / Generation / GeneratedFile / JsonArrayMerge / CatalogModel / ContextWindowChoice | `cli/src/types.ts` |

---

## 导航

- 上级：[README](README.md)（四层学习路径）
- 上游：[12-函数级走读-存储配置与请求入口](12-函数级走读-存储配置与请求入口.md)（CLI 打的 /v1/models、/api/keys 在服务端怎么接）
- 平行前端：[13-仪表盘](13-仪表盘.md)
- 下游：[15-桌面端](15-桌面端.md)、[16-多协议入口](16-多协议入口.md)（CLI 生成的配置最终打到哪些协议端点）、[18-模型与端点管理](18-模型与端点管理.md)、[19-认证与安全](19-认证与安全.md)（unified key 与 dashboard token 的服务端校验）、[21-后台探测与配额](21-后台探测与配额.md)（keys test 触发的健康检查）
