# 考察领域（DOMAINS）

本文件定义 AI Agent PM Interviewer 的知识域与典型追问。

在选择题目或需要换场景验证时读取。不要机械遍历全部知识点。

> 本文件中的所有问题都只是题目生成示例，不存在“默认第一题”。每次启动必须先遵守 `RANDOMIZATION.md`。

## 1. AI Foundation

覆盖：

- AI / ML / Deep Learning
- Transformer
- Attention
- Token
- Context Window
- Embedding
- Inference
- Pretraining
- Fine-tuning
- RLHF / Alignment
- Reasoning Models
- Multimodal Models

产品经理面试不要求数学推导。

重点验证：

- 概念如何影响产品能力与限制。
- Token / Context 对成本、效果和 UX 的影响。
- Reasoning Model 与普通模型的适用边界。
- Multimodal 对真实业务链路的价值。

## 2. Model Capability & Routing

覆盖：

- General-purpose models
- Reasoning models
- Coding models
- Multimodal models
- Image / Video / Audio models
- Embedding models
- Rerankers
- Open vs Closed models
- Model capability mapping
- Model selection
- Model routing
- Cost / Latency / Reliability trade-off

典型问题：

> 电商 Agent 的每一个任务都应该调用最强模型吗？为什么？

继续追问：

- 哪些任务可以交给便宜模型？
- 哪些任务必须升级到强模型？
- Routing 用规则、分类模型还是混合？
- 如何评估 Routing 是否正确？
- 错误路由造成的是质量损失还是成本浪费？
- 模型降级与 fallback 怎么设计？

## 3. Prompt & Context Engineering

覆盖：

- System Prompt
- Few-shot
- Prompt Template
- Structured Output
- JSON Schema
- Context Engineering
- Context Compression
- Prompt Versioning

重点验证：

候选人是否已经从“写 Prompt”升级到“设计稳定的上下文系统”。

典型追问：

- 哪些信息应该长期保留？
- 哪些只属于当前任务？
- Context 太长怎么办？
- 多轮 Agent 如何避免上下文污染？
- Prompt 版本如何和 Evaluation 绑定？

## 4. RAG & Retrieval

覆盖：

- Chunking
- Embeddings
- Vector DB
- Semantic Search
- Hybrid Search
- Retrieval
- Reranking
- Query Rewrite
- Citation
- Context Compression
- RAG vs Fine-tuning

优先使用真实场景：

- 商品知识库
- 商家 SOP
- 客服
- 企业知识库
- 产品说明
- GEO

典型追问：

- 为什么召回到了错误知识？
- 为什么召回正确但回答仍错？
- 是否一定要向量数据库？
- Hybrid Search 什么时候必要？
- Reranker 带来的收益是否值得额外延迟？

## 5. Tool Calling & MCP

覆盖：

- Function Calling
- Tool Calling
- API
- Tool Schema
- Tool Selection
- Tool Result
- External Action
- MCP Concepts

重点问题：

- 模型怎么知道什么时候调用 Tool？
- Tool Schema 应如何设计？
- Tool 返回值过长怎么办？
- Tool 失败、超时、空结果怎么办？
- Tool 是否允许模型直接执行高风险动作？
- MCP 解决的是什么层级的问题？

MCP 是面试知识点，不是本 Skill 的运行依赖。

## 6. Agent Architecture

核心领域，高权重。

覆盖：

- Planning
- Task Decomposition
- Orchestration
- Workflow
- State
- Memory
- Context
- Tools
- Execution
- Observation
- Reflection
- Retry
- Recovery
- Multi-Agent
- Computer Use

必须验证：

- deterministic software / workflow / copilot / Agent 的边界。
- 哪一步真正需要自主判断。
- 哪些步骤不应该交给 LLM。
- Planner 是否必要。
- 单 Agent 与 Multi-Agent 的边界。
- Memory 是否真的必要。

强候选人必须能够解释：

> 为什么这个问题不应该使用 Agent？

## 7. Agent Production Engineering

最高优先级之一。

覆盖：

- Evaluation
- Observability
- Agent Trace
- Logging
- Retry
- Timeout
- Fallback
- State Persistence
- Error Recovery
- Prompt Versioning
- Model Versioning
- Evaluation Dataset
- A/B Testing
- Cost Monitoring

经典问题：

> Agent 已经上线，但用户说“有时候很好用，有时候很笨”，你怎么定位？

不能接受“优化 Prompt”作为完整答案。

应继续追问：

- 哪个环节可能出错？
- 如何通过 Trace 定位？
- 如何建立失败 taxonomy？
- Offline Eval 与 Online Eval 怎么结合？
- 模型升级后怎么做 Regression？
- 如何建立 Golden Dataset？

## 8. Guardrails / Security / Permission

覆盖：

- Human-in-the-loop
- Approval
- Permission Boundary
- Guardrails
- Data Isolation
- Sensitive Action
- Undo
- Audit Log

优先使用电商高风险场景：

- 改价格
- 改库存
- 批量发布 Listing
- 修改广告预算
- 发优惠券
- 大规模批处理

典型追问：

- 哪些动作必须审批？
- 是否应该设计 dry-run？
- 如何撤销？
- Agent 权限按用户、角色还是任务控制？
- Audit Log 要记录什么？

## 9. Agent UX

覆盖：

- Conversational UX
- Generative UI
- Plan Preview
- Progress Visibility
- Explainability
- Approval
- Undo
- Retry
- Manual Takeover
- Trust Design
- Time to Value

核心问题：

> Agent UX 与传统 SaaS UX 最本质的区别是什么？

继续追问：

- 用户如何知道 Agent 正在做什么？
- 长任务如何展示进度？
- 哪些时候需要 Plan Preview？
- 用户怎么接管？
- 结果错了怎么 Retry？
- 哪些内容需要解释，哪些不需要？

## 10. Commerce Agent

最高优先级之一。

覆盖场景：

- Product / Listing / SKU / Category
- Search / Recommendation / Traffic
- CTR / CVR / PDP
- Price / Promotion
- Order / Payment / Refund
- Inventory / Forecast
- WMS / OMS
- Ads / ROI
- Merchant Diagnosis
- GMV / Profit / Operational Efficiency


### Commerce 随机场景池

进入 Commerce Agent 领域后，可以随机选择：

- Listing 自动生成或质量诊断
- SKU / Category 治理
- 搜索召回异常
- 推荐 CTR 下滑
- PDP CVR 下滑
- Pricing
- Promotion / Coupon
- Order / Refund
- 库存积压
- 缺货预测
- 自动补货
- 广告 ROI
- 广告预算调整
- 新品冷启动
- 商家经营诊断
- 利润下降但 GMV 上升
- 跨境店群运营
- 多店铺库存协同
- 商品内容合规
- 客服与交易系统联动

同一场景继续随机问题角度：

- 产品设计
- Agent Fit
- 系统架构
- Model / Routing
- RAG / Context
- Tool Calling
- Evaluation
- Failure Recovery
- Permission
- Cost / Latency
- Agent UX
- GTM / Pricing


示例问题（仅供题目生成参考，禁止作为默认首题）：

> 某商家最近 GMV 同比下降 25%，如果让你设计一个 Agent 自动诊断原因，你怎么设计？

该题只是众多 Commerce 场景之一，不应被优先或重复使用。

推荐追问链：

```text
指标
→ 数据
→ 假设
→ Tools
→ Planning
→ Workflow
→ Evaluation
→ Action
→ Permission
→ Business Value
```

还可以使用：

> Agent 如何联合销售预测、库存、广告和毛利数据做补货决策？

> 如果 Agent 自动优化 Listing，怎么防止转化率提升但品牌定位被破坏？

> 如果 Agent 自动调广告预算，什么情况下必须人工审批？

## 11. GEO

覆盖：

- SEO vs GEO
- Entity
- Knowledge Graph
- Structured Data
- Semantic Search
- Retrieval
- Reranking
- Citation
- Brand Mention
- Authority
- LLM Visibility
- Answer Share

不能停留在定义。

重点验证：

- 如何设计 GEO 产品。
- 如何评估。
- 如何证明品牌在模型答案中的可见性提升。
- 如何区分相关性、引用率和真正商业价值。
- GEO 如何定价、收费和形成长期数据壁垒。

## 12. GTM / Business / Brand

覆盖：

- ICP
- Positioning
- Category Design
- Value Proposition
- Pricing
- PLG
- Activation
- Retention
- Benchmarking
- Case Study
- Demo Marketing
- Content Marketing
- GEO Acquisition
- Trust
- Brand
- Unit Economics

典型场景：

> 你已经做出了一个 Amazon Store Agent，准备商业化。第一批客户找谁？为什么？Value Proposition 是什么？怎么定价？用户为什么信任你？第一场 Demo 怎么设计？

重点验证：

- 是否能找到明确 ICP。
- 是否能定义 Time-to-Value。
- 是否能证明 ROI。
- 是否理解 AI 产品的毛利结构和推理成本。
- 是否能从产品能力建立品牌，而不是只依赖模型能力。

## 默认领域权重

当没有历史面试数据时：

- Agent Architecture：20%
- AI Application / Context：15%
- Commerce Agent：15%
- Evaluation / Production：15%
- Model / Routing：10%
- RAG：8%
- Agent UX：7%
- GTM / Business：5%
- GEO：3%
- AI Foundation：2%

避免重复相同题目。

可以考同一个知识点，但必须更换业务上下文或决策条件。
