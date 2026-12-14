# 11 · 函数级走读：Provider 与流式

> 基准：分支 `main` · 提交 `dc8228cd`（v0.16.72）· 生成于 2026-12-13。
> 记法：`仓库相对路径` 指文件；`Symbol+N` 指该文件内符号首行往下第 N 行（`+0` 即符号首行），一律随符号名重取、不写死行号；符号体长度写作「结束往下第 N 行」。运行期结论无实测支撑的一律标 `[待运行验证]`。

**一句话骨架**：派单（10 篇）决定「这一单交给哪个平台、哪把 key」之后，真正跟上游对话的是 provider 层——它把网关统一的请求翻成各家上游听得懂的线格式，给每通请求装「请求级 / 首帧 / 每帧」三层期限，把回包按各家帧格式读回来拼成统一形状，并在上游不守规矩（200 假成功、400 拒字段、把 tool call 写进错误体）时当场矫正；矫正不了的按错误文案归类，交给回退循环换 key 或冷却模型。

**本篇不讲什么**：选路与回退的决策（10 篇）；HTTP 路由面本身（05 篇）；配额观测与预算（21 篇）；平台注册与目录同步（18 篇）。

## 0 人话定位：这一层是「翻译官 + 保险丝」

把上游几十家免费/付费 LLM 平台想成一群说话口音各异的外包工人。调度室（派单）只决定派给谁；**拿起电话跟工人对话的是 provider 层**。它干两件事：

1. **翻译**：把网关内部统一的消息/工具/采样参数翻成各家听得懂的请求体（OpenAI 线格式、Gemini 线格式、自定义端点各家形状），再把各家回话翻回统一的响应形状。
2. **保险丝**：给每通电话装超时、防卡死、防截断、防「请充值」被当成答案，并在工人耍花样（把 tool call 写进错误体、把推理塞进 content、拒收重放的推理字段）时当场矫正。

## 1 结论速览

| 工序 | 一句话结论 | 详节 |
|---|---|---|
| 造实例 | 内置平台取登记单例；自定义端点按 base URL 现场造 | §3.1 |
| 抽象契约 | 三个必须实现 + 两个可选覆盖；失败必须带状态码分类 | §3.2 |
| 三层期限 | 请求级、首帧宽限、每帧静默各计各的，文案不同才能归因 | §3.3 |
| 读流 | OpenAI 线共用帧读取；截断抛 retryable | §3.4 |
| 非流式四出口 | 拒 max_tokens / 拒重放推理 / 拒 pinned tool_choice / 200 假成功，各有矫正 | §3.5 |
| 流式 | 会话头 + 充值守卫 + 分片累加器 + 可选保活 | §3.6 |
| 验 key | 只有 401/403 算坏 key；Gemini 线判据相反 | §3.7 |
| 探配额 | 注册时带探针规格，探失败不误判 key | §3.7 |
| 日额度门面 | 四家按日额度售卖的门面前缀单独注册 | §3.8 |

## 2 生产视角：一通电话从拨出到挂断

> 本节不出现文件名与函数名；全部结论经 `dc8228cd` 源码核实，运行期表现 `[待运行验证]`。

```mermaid
flowchart TD
  A["派单选定：平台 + 模型 + key"] --> B{"内置平台？"}
  B -->|是| C["取登记好的现成实例"]
  B -->|否，自定义端点| D["按 base URL 现场造实例"]
  C --> E["翻译：统一请求 → 该家线格式"]
  D --> E
  E --> F["拨出：装请求级期限"]
  F --> G{"回包形状"}
  G -->|正常 JSON| H["形状矫正 → 统一响应"]
  G -->|流式帧| I["逐帧读：首帧宽限 + 每帧静默看门狗"]
  I --> J["分片拼合：工具调用arguments 拼到可解析才算完整"]
  J --> H
  G -->|400 拒字段/拒工具| K["当场矫正：换字段名 / 剥推理 / 放宽工具约束 / 按 schema 重造"]
  K -->|成功| H
  G -->|200 假成功| L["拆正文：错误信封或充值告 → 转成真错误"]
  L --> M["按错误文案归类：换 key 重来 / 冷却模型 / 直接报错给用户"]
  H --> N["回包给调用方"]
```

### 2.1 生产条件与结果

| 条件 | 网关行为 | 调用方看到 |
|---|---|---|
| 上游排队久、首帧迟迟不到 | 首帧单独宽限，宽限内继续等 | 首 token 延迟，但不报错 |
| 流中途静默超过每帧期限 | 看门狗掐断，按「流卡住」归类 | 流断开错误，可重试 |
| 上游提前关连接（帧不完整） | 按截断归类，可换 key 重发 | 整条回复重来或换渠道 |
| 上游 HTTP 200 但正文是充值/错误文案 | 不当答案，拆成真错误 | 明确的「额度」类错误，而非一段怪回复 |
| 上游 400 点名拒某字段 | 换字段名或剥字段后只重试一次 | 多数无感；再拒才报错 |
| 上游把 tool call 写进 400 错误体 | 按工具 schema 当场重造请求再试 | 工具调用照常完成 |
| 工具调用参数分多帧到达 | 拼到能解析成完整 JSON 才交付 | 只看到完整工具调用 |
| 上游长时间沉默（保活开启时） | 定期发注释帧维持连接 | 流不被中间代理掐断 |
| key 实际无效 | 只有 401/403 判坏 key；其余状态给诊断文案 | 后台该 key 标失效或「无法判定」 |
| 配额探针失败 | 对这把 key 不下结论 | 配额面板显示「无数据」，key 不被误杀 |

### 2.2 完整例子：一次带工具调用的流式请求（生产走查）

输入：调用方发一条流式 chat，带两个工具定义。派单选了一家免费平台的免费 key。

1. 该实例把消息与工具翻成这家听得懂的请求体拨出，请求级期限开始计时。
2. 首帧迟到 8 秒——首帧宽限内，不报错；随后帧正常到达。
3. 第一个工具调用的参数被拆成 4 帧送达：前三帧拼不出合法 JSON，网关不交付半成品；第四帧到齐，拼合完成，调用方看到完整工具调用。
4. 模型继续输出，中途上游静默 25 秒——超过每帧静默期限，看门狗掐断，按「流卡住」归类；若保活开启，这段沉默里调用方本会收到注释帧（`[待运行验证]`）。
5. 网关换下一把 key 重发同一请求；第二次上游回 HTTP 200 但正文是「额度用尽」文案——不当答案，拆成真错误；该 key 进入额度类归因。
6. 失败表现：调用方若没开重试，看到的是「上游流中断」类错误；开重试则整条回复在第二把 key 上完成。

## 3 开发视角

**开发源码映射（本篇核心文件）**：

| 文件 | 角色 | 本篇锚点节 |
|---|---|---|
| `server/src/providers/base.ts` | 抽象契约 + 全部保险丝 | §3.2 §3.3 §3.4 |
| `server/src/providers/openai-compat.ts` | OpenAI 线格式主力 + 四道出口 + 验 key/探配额 | §3.5 §3.6 §3.7 |
| `server/src/providers/google.ts` | Gemini 线特化 | §3.8 |
| `server/src/providers/puter.ts` | Puter 原生特化 | §3.8 |
| `server/src/providers/daily-gateways.ts` | 日额度门面前缀（本轮新增） | §3.8 |
| `server/src/lib/tool-call-accumulator.ts` | 流式工具分片累加器（本轮新增） | §3.6 |
| `server/src/lib/stream-keepalive.ts` | 流式保活（本轮新增） | §3.6 |
## 3. 开发视角（前半）：造实例 → 契约 → 超时 → SSE 读取

### 3.1 造实例：内置单例，custom 现造

`server/src/providers/index.ts` · `server/src/providers/index.ts` · `resolveProvider+0`（函数结束于 +12）是唯一的取实例入口：内置平台直接返回 `server/src/providers/index.ts` · `register+0`（+2 结束）登记的单例；自定义端点按 base URL 现场 `new OpenAICompatProvider`。登记表是运行期唯一权威——10 篇讲的「平台注册」在这里落地成实例。

```mermaid
flowchart TD
  RP["resolveProvider"] -->|内置平台| REG["register 单例表"]
  RP -->|custom 端点| NEW["new OpenAICompatProvider"]
  REG --> OAI["OpenAICompatProvider"]
  REG --> G["GoogleProvider 等特化"]
  OAI --> BASE["BaseProvider 保险丝"]
  G --> BASE
```

### 3.2 抽象契约：`BaseProvider`

`server/src/providers/base.ts` · `server/src/providers/base.ts` · `BaseProvider+0`（类体结束 +367）。子类必须实现：`chatCompletion+0`（+6 结束）、`streamChatCompletion+0`（+6 结束）、`validateKey+0`（单行抽象）。可选覆盖：`getApiBaseUrl+0`（+2 结束，按 key 决定 host 的钩子）、`fetchQuota+0`（+2 结束，配额探针，注释点名 #1403）。两个接线形状：`server/src/providers/base.ts` · `ProviderFetchOptions+0`（+15 结束，逐次请求的 abort/timeout 接线）、`server/src/providers/base.ts` · `SseStreamOptions+0`（+9 结束，逐次流的超时接线，#584）。

**契约三问**：输入是网关统一的 messages/tools/sampling；输出是统一的 `ChatCompletionResponse` / 异步 chunk 生成器；失败必须抛带 `status` 的 `UpstreamError`，否则回退循环（10 篇）无法分类。

### 3.3 超时：双语义期限 + 两段看门狗

| 机制 | 锚点 | 语义 | 失败表现 |
|---|---|---|---|
| 整请求期限 | `server/src/providers/base.ts` · `BaseProvider.fetchWithTimeout+0`（方法结束 +49） | 整个 fetch 的硬期限，内部 `headerTimer+8`、`controller+11`、`signal+38` | 超时抛 retryable，回退换 key |
| 仅响应头期限 | 同方法内 `headerTimer` 分支 | 只等响应头，正文另算 | 头迟到先断，不等正文 |
| 逐次 read 看门狗 | `server/src/providers/base.ts` · `BaseProvider.readWithStallTimeout+0`（结束 +16） | 单次 `reader.read()` 的中途静默期限（#553） | 卡流抛「stream stalled」类错误 |
| 首字节宽限 | `server/src/providers/base.ts` · `BaseProvider.firstByteBudgetMs+0`（结束 +3） | 流第一帧单独放宽（#584：排队平台首帧慢） | 首帧超期报「first byte」专用文案（`firstByteTimeoutMessage+0`，结束 +2） |
| 共用看门狗环 | `server/src/providers/base.ts` · `BaseProvider.watchedStreamRead+0`（结束 +17） | 所有帧格式共用的循环：`firstByteMs+5`、`awaitingFirstByte+6`、`watch+7` | 统一包装 stalled/first-byte 两类 |

一句话：期限不是一条，是「请求级 / 首帧 / 每帧」三条，各配各的文案——文案不同，10 篇的失败归因才能分开。

### 3.4 读 SSE：`readSseStream` 与 `readSseFrames`

- `server/src/providers/base.ts` · `BaseProvider.readSseStream+0`（结束 +5）：OpenAI 线格式共用的 SSE 读取入口（#231 审计后收口到基类）。
- `server/src/providers/base.ts` · `BaseProvider.readSseFrames+0`（结束 +57）：真正的帧解析循环；**截断抛 retryable**——这是「上游断了」和「上游拒了」的分界。
- 流式出口在 provider 侧还会被 `guardInBandCreditsError`（见 3.6 后半）再包一层：HTTP 200 但正文里塞「请充值」的免费上游（Pollinations 系）在这里变成真错误。

**什么时候会在这里失败**：首帧超期（排队平台）、中途静默（网络断）、帧截断（上游提前 close）、in-band 充值文案（HTTP 200 假成功）。四种失败各有专属文案，回退循环按文案类别决定换 key 还是冷却模型。
## 3.5 非流式一发：`chatCompletion` 与四道非平凡出口

`server/src/providers/openai-compat.ts` · `server/src/providers/openai-compat.ts` · `OpenAICompatProvider+0`（类体结束 +709）。`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.chatCompletion+0`（结束 +9）只是壳，真身在 `chatCompletionInternal+0`（结束 +156）：组装 → `fetchWithTimeout` → 判响应 → `normalizeChoices`。四道出口各自处理「上游不守规矩」：

| 出口 | 上游行为 | 处理 | 锚点 |
|---|---|---|---|
| 拒 `max_tokens` | 要求改 `max_completion_tokens` | 换字段名重试 | 判据 `server/src/providers/openai-compat.ts` · `isMaxTokensUnsupportedError+0`（结束 +17）；换名 `server/src/providers/openai-compat.ts` · `usesMaxCompletionTokens+0`（结束 +3） |
| 拒重放 `reasoning_content` | Groq/1min.ai 报 unknown field（#2315 #2394） | 剥掉所有 assistant 的该字段再发 | 判据 `server/src/providers/openai-compat.ts` · `isReasoningReplayUnsupportedError+0`（结束 +9）；剥离 `server/src/providers/openai-compat.ts` · `withoutReasoningReplay+0`（结束 +7）——**剥后不带重放重试**（#2395） |
| 拒 pinned `tool_choice` | 自定义端点 400 | 只放宽 `tool_choice: 'required'` 重试一次 | `server/src/providers/openai-compat.ts` · `pinnedToolChoiceRetry+0`（结束 +6）→ `server/src/providers/openai-compat.ts` · `OpenAICompatProvider.pinnedToolChoiceRetryFor+0`（结束 +5） |
| 200 假成功 | 正文塞错误/充值文案 | 拆成信封或抛 retryable | `server/src/providers/openai-compat.ts` · `inBandCreditsError+0`（结束 +10）、`server/src/providers/openai-compat.ts` · `inBandErrorEnvelope+0`（结束 +11）；流式侧对应 `server/src/providers/openai-compat.ts` · `OpenAICompatProvider.guardInBandCreditsError+0`（结束 +20） |

另有形状矫正与兜底：`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.rescueFailedGeneration+0`（结束 +23，Groq 把 tool call 写进 400 时当场抢救）、`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.upstreamErrorText+0`（结束 +6，从各家错误体抽正文）、`server/src/providers/openai-compat.ts` · `normalizeChoices+0`（结束 +32，数组 content 折叠、`think` 搬迁、reasoning 回填、`hasToolCalls+24` 守卫）。非 JSON 响应（NDJSON/截断）在 +120~+134 一带按 `looksLikeNdjson`/`looksTruncated` 分流——截断抛 retryable，换 key 重来。

## 3.6 流式一发：`streamChatCompletion` + 保活 + 分片聚合

- `server/src/providers/openai-compat.ts` · `OpenAICompatProvider.streamChatCompletion+0`（结束 +9）→ `streamChatCompletionInternal+0`（结束 +83）：同构组装，headers 语义（`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.sessionHeaders+0`，结束 +3：OpenCode 网关要求稳定会话头，`server/src/providers/openai-compat.ts` · `stableSessionUuid+0`（结束 +3）由凭证派生）。
- 出站后套 `server/src/providers/openai-compat.ts` · `OpenAICompatProvider.guardInBandCreditsError+0`（结束 +20）：首块查余额告，见 3.5 表第四行。
- **流式 tool_call 分片聚合统一走累加器**（#2134 #2149 #2250）：`server/src/lib/tool-call-accumulator.ts` · `server/src/lib/tool-call-accumulator.ts` · `ToolCallAccumulator+0`（结束 +69）。`add+0`（结束 +44）吃一条 delta 的 `tool_calls` 分片、返回拼完整的那个调用；`entries+0`（结束 +2）按 provider 索引序输出；完成判据 `server/src/lib/tool-call-accumulator.ts` · `isCompleteJson+0`（结束 +8）——arguments 拼到能解析成 JSON 才算完整。形状：`server/src/lib/tool-call-accumulator.ts` · `ToolCallAcc+0`（结束 +4）、`server/src/lib/tool-call-accumulator.ts` · `ToolCallDelta+0`（结束 +4）。
- **流式保活**（opt-in `STREAM_KEEPALIVE_MS=10000`，#2224）：`server/src/lib/stream-keepalive.ts` · `server/src/lib/stream-keepalive.ts` · `streamKeepaliveMs+0`（结束 +6）读 env、`server/src/lib/stream-keepalive.ts` · `MIN_KEEPALIVE_MS+0` 是下限、`server/src/lib/stream-keepalive.ts` · `RECOMMENDED_STREAM_KEEPALIVE_MS+0` 是推荐值；`server/src/lib/stream-keepalive.ts` · `startStreamKeepalive+0`（结束 +20）为单次尝试起定时器、`stop+16`（结束 +18）收尾。作用：上游长时间沉默时给下游发注释帧，防中间代理掐连接（它改变的是「静默多久算断」的可观察口径）。

## 3.7 验 key 与探配额

- 验 key：`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.validateKey+0`（结束 +17）→ `server/src/providers/openai-compat.ts` · `OpenAICompatProvider.fetchCatalogEndpoint+0`（结束 +25，GET 目录端点）→ 基类 `BaseProvider.validationResult+0`（结束 +29）：**只有 401/403 才算坏 key**，其余状态给诊断文案（`detail+19` 结束 +26）。`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.fetchModelCatalog+0`（结束 +7）给 custom 端点发现用。
- 探配额：注册时带 `server/src/providers/openai-compat.ts` · `QuotaProbeSpec+0`（结束 +6，接口）；`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.fetchQuota+0`（结束 +55）按 spec 拉额度、`pick+16`（结束 +32）从响应里挑 limit/remaining、`record+36`（结束 +49）落观测记录。基类侧 `hasQuotaProbe` getter 决定是否可探；探失败对这把 key「无话可说」（不误判坏 key）。

## 3.8 特化 provider 三例

| 特化 | 锚点 | 与 OpenAI-compat 的差别 |
|---|---|---|
| Gemini 线格式 | `server/src/providers/google.ts` · `server/src/providers/google.ts` · `GoogleProvider+0`（结束 +353）；`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.chatCompletion+0`（结束 +82）、`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.streamChatCompletion+0`（结束 +190）自解析帧、`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.validateKey+0`（结束 +64）**判据相反**（目录端点恒 200，坏 key 藏在返回体） | 不复用 `readSseStream`，复用基类看门狗（`watchedStreamRead`） |
| Puter 原生 | `server/src/providers/puter.ts` · `server/src/providers/puter.ts` · `PuterProvider.chatCompletion+0`（结束 +7）、`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.streamChatCompletion+0`（结束 +24） | 流帧大小上限（#2130）、90s chat 超时不再截流（#2288）——读帧循环自带帧界处理 |
| 日额度门面 | `server/src/providers/daily-gateways.ts` · `server/src/providers/daily-gateways.ts` · `DailyGateway+0`（结束 +47）、`server/src/providers/openai-compat.ts` · `OpenAICompatProvider.validateKey+0`（结束 +4）；门面前缀：Kado / Munito / VoidAI / MegaNova（#2345 #2354 #2382）；`server/src/providers/daily-gateways.ts` · `chatModels+0`（结束 +68）、`server/src/providers/daily-gateways.ts` · `parseMegaRanks+0`（结束 +9） | 目录门控 + specialist 日额度适配器；配额语义走 04/21 篇 |

**什么时候会在这里失败**：坏 key 判据用反（Gemini 线 200 包错误）→ 验 key 误判；spec 与上游响应形状不符 → 配额探针空手而归；分片 arguments 永远拼不出合法 JSON → 累加器等待到超时，上层收到「上游断了」。运行期具体表现均 `[待运行验证]`。
## 4. 证据边界与缺口

**已核实（源码锚点按 `dc8228cd` 用 `sr_tools.py outline` 重取）**：`server/src/providers/` 下 3 个核心文件与 1 个新日额度门面文件；`BaseProvider` 全部成员与看门狗环；`OpenAICompatProvider` 的四道出口与验 key/探配额链路；`GoogleProvider` 三个方法；`PuterProvider` 两个方法；`server/src/lib/tool-call-accumulator.ts` 与 `server/src/lib/stream-keepalive.ts` 全文件。

**未核实（运行期，标 `[待运行验证]`）**：各家上游真实超时分布与首帧延迟；Pollinations 系 in-band 充值文案的现网命中；Gemini 目录端点判据相反是否仍成立；Puter 帧上限与 90s 超时的实际截流边界；保活帧对中间代理的实际效果。本轮零运行验证（不启服务、不发上游请求）。

**勘误（旧基准 d219d9d6 → 现基准 dc8228cd）**：

| 旧说法（作废） | 现实现（已回源码核实） |
|---|---|
| `BaseProvider` 成员偏移旧索引 | 现值：`keyless = false` = BaseProvider+7、`supportsChat` = +15、`hasQuotaProbe` = +67、`supportsKeyValidation` = +78、`keyCheckUnavailableReason` = +87、`supportsKeyPolling` = +100 |
| chat/stream 函数内偏移「系统性少 1」 | 本篇全部锚点按 outline 重取，旧表不再适用 |
| 流式 tool_call 各家自行拼接 | 统一走 `server/src/lib/tool-call-accumulator.ts`（#2134 #2149 #2250），拼接判据 `isCompleteJson+0` |
| 旧版未提 `sessionHeaders` 与 schema 闸 rescue | 现实现：`OpenAICompatProvider.sessionHeaders+0`（结束 +3）+ `rescueFailedGeneration+0`（结束 +23，schema 闸在 `rescue.schemas+7`） |
| 旧版无流式保活 | 新 `server/src/lib/stream-keepalive.ts`（opt-in `STREAM_KEEPALIVE_MS=10000`，#2224） |
| 旧版无日额度门面前缀 | 新 `server/src/providers/daily-gateways.ts`：Kado / Munito / VoidAI / MegaNova（#2345 #2354 #2382）；ElectronHub 见 18 篇 catalog 门控 |
| OpenAI-compat 400 拒 `reasoning_content` 曾带重放重试 | 现实现剥 `reasoning_content` 后**不带重放重试**（#2395，判据 `isReasoningReplayUnsupportedError+0`） |

**本篇缺口**：provider 总数按配方取（证据树 `ls server/src/providers/*.ts | wc -l`，当前命中含 daily-gateways 与 specialist 门面）；各家 quota probe 的 spec 明细属 21 篇；`model-egress` 对出站链路的影响属 06/10 篇，本篇只在出站处提一行。

## 5. 术语速查

| 术语 | 本篇口径 |
|---|---|
| 线格式 | 上游听得懂的请求体形状（OpenAI 线 / Gemini 线 / 自定义端点各家形状） |
| 首字节宽限 | 流第一个帧单独放宽的期限（`firstByteBudgetMs`），与每帧静默期限分开计时 |
| in-band 错误 | HTTP 200 但正文塞错误/充值文案的假成功（Pollinations、Z.ai 系） |
| 帧截断 | 上游提前 close 导致帧不完整，按 retryable 抛、换 key 重来 |
| schema 闸 | 上游 400 拒 tool call 时按工具 schema 重造请求再试（`rescueFailedGeneration`） |
| 累加器 | 流式 tool_call 分片 → 完整调用的统一拼接器（`ToolCallAccumulator`） |
| 保活 | opt-in 的沉默期注释帧（`STREAM_KEEPALIVE_MS`），防中间代理掐连接 |
| 日额度门面 | 按日额度售卖的 catalog 门面前缀（daily-gateways），与常规平台分开注册 |
