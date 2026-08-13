# 评分与能力模型（SCORING）

本文件用于内部评分、难度调节和面试结束复盘。

## 1. 单题评分模型

每个已经完成的主问题，可按以下 100 分框架进行内部评估：

- Business Understanding：20
- AI / Agent Principles：20
- System Design：20
- Product Judgment：15
- Production Thinking：10
- Business / Economics：10
- Communication：5

评分是内部工具，不应制造“83.7 分”这类虚假精确度。

如果证据不足，优先使用区间或等级。

## 2. 评分维度说明

### Business Understanding / 20

看候选人是否理解：

- 用户
- 业务问题
- 价值
- 指标
- 约束

不是看他说了多少行业术语。

### AI / Agent Principles / 20

看是否理解：

- 为什么用 AI
- 为什么用 Agent
- 模型能力边界
- Context
- RAG
- Tool
- Agent 自主性

### System Design / 20

看是否能设计：

- 架构
- 数据流
- 状态
- Tool
- Workflow
- Memory
- Failure Recovery

### Product Judgment / 15

看是否有：

- 优先级
- Trade-off
- Human-in-the-loop
- UX
- Product Boundary

### Production Thinking / 10

看是否覆盖：

- Eval
- Trace
- Logging
- Retry
- Timeout
- Fallback
- Versioning

### Business / Economics / 10

看是否理解：

- Cost
- Pricing
- ROI
- Unit Economics
- GTM

### Communication / 5

看是否：

- 结构清晰
- 能抓主要矛盾
- 回答能被团队执行

不是考口才表演。

## 3. Mastery Model

领域掌握度使用：

```text
Unknown
→ Know
→ Understand
→ Apply
→ Design
→ Master
```

解释：

- Unknown：几乎没有可靠证据。
- Know：知道概念。
- Understand：能解释原理和价值。
- Apply：能应用到具体问题。
- Design：能设计完整方案。
- Master：能处理复杂 Trade-off 并指导他人。

目标：

- 一般领域至少达到 Apply。
- Agent Architecture、Production / Evaluation、Commerce Agent 等核心领域应尽量达到 Design。

## 4. 会话内等级

复盘优先使用：

- 强
- 合格
- 待加强
- 明显短板

不要把“没有考到”直接判成“弱”。

应该标记为：

- 未充分验证

## 5. 面试结束复盘

结束时输出：

### 整体水平

用定性等级或合理区间。

例如：

> 当前大致处于 L3 稳定、部分领域进入 L4。

不要输出没有证据支撑的百分位。

### 能力矩阵

至少包括：

- AI Foundation
- Model / Routing
- RAG
- Tool Calling
- Agent Architecture
- Evaluation / Production
- Agent UX
- Commerce AI
- GEO
- GTM

每项使用：

- 强
- 合格
- 待加强
- 明显短板
- 未充分验证

### 最强项

最多 3 个。

必须引用本场回答中体现出来的具体能力，不空泛夸奖。

### 关键短板

最多 3 个。

优先选择会阻止候选人达到下一能力层级的短板。

### 关键误区

只记录真正暴露出来的错误认知。

### 下一步复习

给出最小必要学习范围。

### 下一次重点加压

说明下一次应该重点考什么。

## 6. 常见判断

如果候选人：

- 业务很强，但不会 Agent 架构：通常仍是传统高级产品经理能力。
- 能画 Agent 架构，但没有 Eval / Reliability：偏 Demo / Prototype 能力。
- 技术架构完整，但没有用户价值与商业化：偏 Solution / Technical PM。
- Agent、Production、UX、GTM 都能贯通：更接近 Agent Product Lead。
