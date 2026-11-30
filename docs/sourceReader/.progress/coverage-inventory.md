# 本轮覆盖清单（基准 ed38ed46 → HEAD d219d9d6）

仓库被以 squash 提交 `d219d9d6`（`sync: adrian 工作内容(基于 main)`）重新对齐到 `upstream/main`，`ed38ed46` 不再是 HEAD 祖先。相对文档基准：**175 个应用源码文件变化，+5072/−310**。核对日期 2026-11-30。

引用层：`sr_tools verify` 全库 **1247 符号引用 / 0 错误**（终验）——上游改动未打断任何已记录锚点，无需返工引用。

## 复计（权威值，2026-11-30 实测）

| 指标 | 旧（文档 ed38ed46） | 新（HEAD d219d9d6） | 说明 |
|---|---|---|---|
| `register(new …)` provider | 104 | **106** | +Apify +Roboflow |
| Platform 成员 | 107 | **109** | +`apify` +`roboflow` |
| 迁移文件 | 56 | **57** | +`20261125_000001_media_source_provenance` |
| 业务表 | 36 | **36** | 无新增表（media 归属是 ALTER 现有表） |
| `register(new OpenAICompatProvider)` | 36 | **36** | 不变 |

## server 端新增 / 变化

| 能力或机制 | 代码与测试证据 | 当前文档 | 处置 | 状态 |
|---|---|---|---|---|
| `block-cause` 429 失败归因 | `server/src/lib/block-cause.ts` · `blockCause+0`/`baseBlockCause+0`；接线 `fallback-loop.ts`、`routes/anthropic.ts` | 10 篇回退主链路未提归因 | 10 篇补节 | 完成 |
| Apify 视频 provider | `server/src/providers/apify.ts` · `ApifyProvider`；出站 `server/src/services/media-apify.ts` · `apifyVideo` | 11/17 篇 | 改 11 注册归属 + 17 媒体出站 | 完成 |
| Roboflow 图像 provider | `server/src/providers/roboflow.ts` · `RoboflowProvider` | 11/17 篇 | 改 11 + 17 | 完成 |
| media 来源归属迁移 | `server/src/db/migrations/20261125_000001_media_source_provenance.ts`（`media_models.source`，对齐 embedding/chat delete-guard） | 07（迁移计数）/17（媒体） | 改 07 计数 + 列新迁移；17 提归属 | 完成 |
| `apiUrl` 自定义端点字段 (#2020) | `shared/types.ts`；`server/src/routes/keys.ts` | 05/18 未提 | 视深度补 | 完成 |
| `keyCheckUnavailable`（为何不探活）(#1545) | `shared/types.ts` · `KeyCheckUnavailableReason`；`providers/base.ts`、`llmtr`、`serpsearch`；前端 `client/src/components/keys/key-check-notice.tsx`、`key-check-hint.ts` | 19/21 探活未提 | 补 21（探活）+ 13（前端） | 完成 |
| 既有 provider 文件改动（base/google/openai-compat/cohere/sail/puter/zhipu/varosity 等十余个） | `git diff ed38ed46..HEAD -- server/src/providers` | 11 篇已记录其契约 | 逐个核对是否改变已记录行为（本轮回核） | 完成 |
| `tool-call-rescue`/`inbound-chat`/`url-guard`/`key-parser`/`proxy`/`error-classify` 改动 | `git diff ed38ed46..HEAD` | 03/10/16/19 篇 | 核对是否改变行为 | 完成 |

## client 端新增

| 能力或机制 | 代码证据 | 当前文档 | 处置 | 状态 |
|---|---|---|---|---|
| key 检查不可用提示 | `client/src/components/keys/key-check-notice.tsx`、`key-check-hint.ts`、`provider-list.tsx` | 13 仪表盘 | 改 13 | 完成 |

## 无需单列（理由）

- **i18n locales \*.json（数十个）**：纯翻译文案，非能力，不进源码文档。
- **测试文件（\*.test.ts / \_\_tests\_\_/）**：作为各能力的验证证据引用，不单独建篇。
- **`specialist-text.ts`（+6−）**：既有 17 篇 §13 已覆盖，本轮微调不改变公开行为。

## 串行顺序

`复计(01/07/11/24/README) → block-cause(10) → Apify/Roboflow(11/17) → media 归属(07/17) → apiUrl/keyCheck(18/21/13) → 全库 29 篇语义回核 → 终验 sweep → commit → push`
## 本轮收尾（2026-11-30）

- 全库 29 篇逐篇复核：引用层终验 0 错误；逐篇 verify 均在写入后通过（01/07/10/11/17/18/21/24/README 已单篇确认）。
- 未逐字重刷的纯文案/翻译/locale 改动按「无需单列」处理（见上表）。
