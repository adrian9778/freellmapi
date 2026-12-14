# 本轮覆盖清单（基准 d219d9d6 → dc8228cd）

基线间：117 个提交，570 个文件变化（+39227/−14294）；新增文件 131 个（含测试/文档/资产），其中**非测试应用源码 35 个**。核对日期 2026-12-14。

引用层：`sr_tools verify --strict` 全库 **28 文件 / 1561 符号引用 / 0 错误**（终验）。

## 复计

以 [canonical-counts.md](canonical-counts.md)（重建于 2026-12-14）为唯一权威：provider 适配器 70→**74**、迁移 57→**63**（新增 6 个）、Platform 109→**115**。文档内不写裸数字，写「配方 + 当时基准值」。

## 新增源码文件 → 承载篇目（35/35 全核销）

| 新文件 | 承载篇目 | 状态 |
|---|---|---|
| `server/src/middleware/missing-v1.ts` | 01/02/03/04/05/08/12/16 | 完成 |
| `server/src/lib/specialist-ids.ts` | topics 两篇 + 18 | 完成 |
| `server/src/lib/model-capabilities.ts` | 01/04/18 + topics 两篇 | 完成 |
| `server/src/lib/docker-local.ts` | 01/04/08/19 | 完成 |
| `server/src/lib/reasoning-control.ts` | 01/03/04 | 完成 |
| `server/src/lib/gemini-thinking.ts` | 03/04 | 完成 |
| `server/src/lib/tool-call-accumulator.ts` | 01/03/04/11 | 完成 |
| `server/src/lib/wrapped-video.ts` | 01/04 | 完成 |
| `server/src/services/model-egress.ts`（+迁移 20261209_000002） | 01/02/03/04/06/10/13/21 | 完成 |
| `server/src/services/playground-attachments.ts`（+迁移 20261211_000001） | 01/04/07/13 | 完成 |
| `server/src/services/specialist-allowance.ts` | 01/04 | 完成 |
| `server/src/services/catalog-export-capabilities.ts` | 01/04 | 完成 |
| `server/src/services/apify-run.ts` / `apify-embeddings.ts` | 04/17 | 完成 |
| `server/src/services/media-hfspaces.ts` | 17 | 完成 |
| `server/src/providers/hfspaces.ts` / `sttai.ts` / `cloudinary-nyckel.ts` / `daily-gateways.ts` | 01/04/11/17 | 完成 |
| 迁移 20261130_000001_custom_decision_format | 07 | 完成 |
| 迁移 20261201_000001_request_attempts_pointer | 02/07/10 | 完成 |
| 迁移 20261203_000001_chain_retirement_mark | 04/07/10 | 完成 |
| 迁移 20261209_000001_chain_keyword_rules | 07/10 | 完成 |
| `client/src/lib/model-egress.ts` | 01/02/03/04/06/10/13/21 | 完成 |
| `client/src/lib/model-sort.ts` / `paused-keys.ts` / `paused-keys-banner.tsx` | 04/13 | 完成 |
| `client/src/lib/chain-keywords.ts` | 04/13 | 完成 |
| `client/src/lib/playground-attachments.ts` / `playground-reasoning.ts` / `components/playground/chat-image.tsx` | 01/04/13 | 完成 |
| `client/src/components/wrapped-dialog.tsx` | 04/13 | 完成 |
| `cli/src/opencode-credential.ts` | 04/14 | 完成 |
| `desktop/src/popover-position.ts` | 15（§7 popover 行联动） | 完成 |

desktop 发布链三脚本（`release-checksums.mjs`/`win-sign-hook.mjs`/`verify-win-signatures.ps1`）为发布工程件，其行为（checksum 合入 Release notes、SignPath 两段式签名、Authenticode 校验）已由 09 篇 §1.4 测试切面与 §6 发布工作流覆盖，不单列入表。

## 无需单列（理由）

- `README.{ar,be,pt-BR,vi,zh-HK}.md` 与 `docs/**` 新增产品文档：翻译/产品文案，非源码能力。
- `client/public/wrapped-sample.{jpg,mp4}`：静态资产。
- 各 `*.test.ts`/`__tests__/`：作为能力证据引用，不单独建篇。

---

# 上一轮覆盖清单（ed38ed46 → d219d9d6，历史归档）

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
