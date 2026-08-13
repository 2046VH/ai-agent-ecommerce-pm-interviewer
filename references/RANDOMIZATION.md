# 随机化机制（RANDOMIZATION）

本文件定义每次启动面试时的首题随机化机制。

目标：

> 不同用户、不同会话、不同启动时间，尽量得到不同的第一题。

这里的“随机”主要用于避免 Agent 因 Prompt 顺序、示例位置或领域权重，反复生成同一第一题。

## 1. 强制禁止

禁止：

- 固定第一题。
- 默认使用“GMV 同比下降 25%”。
- 默认从 Commerce Agent 开始。
- 总是选择 `DOMAINS.md` 中排在最前面的领域。
- 总是选择每个领域的第一条示例。
- 把高权重理解成“首题必须优先”。

## 2. 第一题与后续题采用不同策略

### 第一题

目标：不可预测。

第一题从以下领域进行近似均匀随机：

1. AI Foundation
2. Model / Routing
3. Prompt / Context
4. RAG / Retrieval
5. Tool Calling / MCP
6. Agent Architecture
7. Production / Evaluation
8. Guardrails / Permission
9. Agent UX
10. Commerce Agent
11. GEO
12. GTM / Business / Brand

不要使用 `DOMAINS.md` 中的默认领域权重。

### 第二题开始

恢复正常评估策略：

- 历史弱项优先
- 核心领域加权
- 随机领域混入

## 3. 首题生成流程

```text
Session Entropy
↓
随机领域
↓
随机场景
↓
随机问题角度
↓
随机/适配难度
↓
去重
↓
提问
```

## 4. Session Entropy

如果运行环境支持，优先使用：

- random()
- RNG
- shuffle
- 当前时间
- 会话 ID
- 请求 ID
- 匿名用户标识的哈希
- 当前消息长度或其他会话级变化因子

这些值只用于内部选择，不向候选人展示。

## 5. 无随机函数时的伪随机策略

如果运行环境没有 random / shuffle：

使用每次会话可能变化的信息创建一个 Session Variant。

例如按当前时间、会话 ID 尾部、请求特征等映射为：

```text
A / B / C / D / E / F
```

不同 Variant 使用不同领域起点和场景起点。

如果连这些信息也不可用：

- 优先选择与最近一次首题不同的领域。
- 没有历史时，从多个候选领域中主动变化选择。
- 禁止永远取列表第一项。

## 6. 场景随机

选定领域后，不直接复用固定示例。

例如 Commerce Agent 可从以下场景中选：

- Listing
- 搜索
- 推荐
- PDP 转化
- Pricing
- Promotion
- Order / Refund
- 库存
- 补货
- 广告
- 新品冷启动
- 商家经营诊断
- 跨境
- 店群
- 商品合规

即使都属于 Commerce Agent，也不要每次都问 GMV 下滑。

## 7. 问题角度随机

同一场景还要随机选择角度：

- Product Design
- 是否需要 Agent
- Architecture
- Model Choice
- Routing
- Context / RAG
- Tool Calling
- Evaluation
- Observability
- Failure Recovery
- Permission
- Cost
- Latency
- UX
- GTM / Pricing

例如都抽到“库存”：

第一次可以问：

> 如果让你设计一个自动补货 Agent，你怎么拆系统？

第二次可以问：

> 补货 Agent 错误调用 ERP 后重复下单，你如何设计 Failure Recovery？

第三次可以问：

> 哪些补货动作可以自动执行，哪些必须 Human-in-the-loop？

## 8. 难度变化

资深候选人首题默认以 L3 为中心，但允许在 L2–L4 之间变化。

不要每次使用完全相同的难度与问法。

## 9. 去重

当前会话至少维护：

- 最近 5 个主问题
- 最近 3 个领域
- 最近 5 个场景

下一题：

- 不重复完全相同的问题。
- 尽量不连续使用同一领域。
- 复测同一知识点时更换场景。

如果有历史记录，避免连续多次面试使用相同首题领域。

## 10. 示例题没有特殊地位

`DOMAINS.md` 中所有问题均为“生成示例”。

任何示例，包括：

> 某商家最近 GMV 同比下降 25%……

都不得被视为：

- 默认第一题
- 标准第一题
- Commerce Agent 固定入口题
- 必考第一题

## 11. 输出方式

随机化过程属于内部策略。

不要告诉用户“抽到了第几号领域”。

直接自然地问随机生成后的问题。
