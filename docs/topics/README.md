# 专题索引（topics）

> 单主题纵深文档，与 `../sourceReader/` 的四层骨架库互补：骨架库按「层」铺，专题按「一条机制讲透」。记法沿用 `../sourceReader/00-docs-style-guide.md`（符号 + 偏移）。两篇专题已于 2026-12-14 对齐 `main`@`dc8228cd`（v0.16.72）：调度篇补「本轮对齐」四点（能力可空/toolcall 决策跳过/行号漂移/specialist 平台化），Premium 篇补「本轮对齐」四点（10MB 上限/能力可空/specialist 平台化/custom 凭证），符号锚点 strict 校验通过。

| 专题 | 一句话定位 | 状态 |
|---|---|---|
| [model 的调度算法](model调度算法.md) | 从客户端请求到答案返回：候选链、模型与 Provider 的选择、Key 顺序、策略优先级、失败换路、JSON/SSE 提交点和落账 | 已对齐 `dc8228cd`，44 处符号引用 strict 校验 0 错误 |
| [Premium 目录同步](premium目录同步.md) | 「检查更新」按钮背后的一次签名目录同步：存在哪、什么结构、更新什么、对运行有何影响 | 已对齐 `dc8228cd`，引用通过（附「本轮对齐」节） |

## 阅读关系

```mermaid
flowchart LR
    sr10["sourceReader/10 路由限流与回退<br/>（按函数拆）"] --> model["model 调度算法<br/>（按数据流讲）"]
    sr12["sourceReader/12 存储配置与入口<br/>（按函数拆）"] --> premium["Premium 目录同步<br/>（按数据落地顺序讲）"]
    model --> premium
    premium --> model
```

- **model 调度算法**：主角是「算法的输入」——线上排查卡住人的从来不是公式，而是「这个数从哪张表来、现在还是不是新的」。与 sourceReader/10（按函数）、`docs/en/architecture/01-routing-and-bandit-scoring.md`（按产品机制）分工。
- **Premium 目录同步**：主角是「数据落地的物理顺序」——一次 HTTP 往返 → 一行 settings → 七张表 → 运行时读取链。目录写完之后谁消费这些表，回到 model 调度算法。

## 速览

- **model 调度 = 候选记录排序 + 顺序扫描 + 记录内选 Key**：候选同时带 Provider、模型和端点，没有独立的 Provider 总评分。本次策略按「`auto:<方向>` → 链策略 → 全局/决策」裁决；priority 才以人工顺序为主，评分策略中人工 priority 只平分决胜。
- **返回 = 先验收再交付，提交后不再换路**：非流式先查空答案、工具和 JSON；流式在响应头或内容发出前可回退，发出后只能写 stream_error 并结束。原始窗口是硬闸，1.25 安全余量只是软后移；model_monthly_usage 供展示，评分月度余量仍读 requests。
- **目录同步三层存储**：①settings 整份验签 JSON（约 1.3 MB）②拆出的关系表 ③model_overrides/墓碑本地意志层。单事务落库，启动从缓存重放；生效靠各缓存自己过期（链 1s / 配额 5s / 打分 60s），无事件总线。`enabled` 由目录单向覆盖、启用方向不复活。