# AI Agent 电商产品经理面试官｜AI PM 模拟面试

`AI Agent PM Interviewer` 是一个可移植的 Agent Skill，用于对 AI Agent 产品经理进行自适应模拟面试、能力评估和学习复盘。

它特别适合具备电商、商业产品背景，希望转型为 AI Native / Agent 产品经理、AI Commerce Product Lead 或 Agent Product Lead 的资深产品经理。

## 它会考什么

核心能力覆盖：

- AI 基础与模型能力
- Model Routing
- Prompt / Context Engineering
- RAG 与 Retrieval
- Tool Calling / MCP
- Agent Architecture
- Agent Production Engineering
- Evaluation / Observability
- Guardrails / Permissions
- Agent UX
- Commerce Agent
- GEO
- GTM / Pricing / Business / Brand

这不是固定题库，而是一套自适应面试机制。

Skill 会根据候选人的回答：

- 动态选择考察领域
- 调整难度
- 继续追问
- 识别知识薄弱点
- 通过换场景验证迁移能力
- 形成结构化复盘

## 仓库结构

```text
AI Agent 电商产品经理面试官｜AI PM 模拟面试/
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── DOMAINS.md
    ├── INTERVIEW_STRATEGY.md
    ├── RANDOMIZATION.md
    ├── SCORING.md
    └── SESSION_STATE.md
```

主 `SKILL.md` 只保留 Agent 的角色、触发方式、运行流程和关键约束。

详细考察知识域、面试策略、评分模型和会话状态被拆分到 `references/`，用于 Progressive Disclosure，避免 Agent 在启动 Skill 时一次加载全部细节。

## 使用方式

在支持 Agent Skills 或项目级 Instructions 的 Agent 中，可直接加载仓库根目录中的：

```text
SKILL.md
```

如果某个平台**强制要求入口文件名必须为 `SKILL.md`**，请在安装到该平台时将此文件复制或重命名为 `SKILL.md`。

然后可以使用以下方式触发：

```text
启动 AI 面试
```

```text
开始 Agent 面试
```

```text
开始今天的 AI PM 考核
```

```text
Start an AI Agent PM mock interview.
```

## 面试理念

目标不是测试候选人是否背过 AI 术语，而是判断他是否能把真实业务问题设计成一套完整、可上线的 AI Agent 产品。

典型思考链：

```text
业务问题
↓
AI / Agent 是否适合
↓
产品形态
↓
系统架构
↓
模型
↓
Context
↓
RAG
↓
Tools
↓
Workflow
↓
State / Memory
↓
Evaluation
↓
Guardrails
↓
成本 / 延迟 / 可靠性
↓
UX
↓
GTM
↓
商业化
```

最终能力目标：

**Commerce Product Expert → AI Agent Product Expert**

## 兼容性

这是一个平台无关的 Agent Skill。

推荐运行在支持 Agent Skills 或类似 Skill / Instructions 机制的 Agent 中。

对于没有原生 Agent Skills 支持的平台，也可以把 `SKILL.md` 作为项目级 Instructions、System Prompt 或 Agent Role Instructions 使用，但是否能够自动发现、自动加载和自动触发，取决于具体 Agent 的实现。

因此，更准确的描述是：

> Portable across Agent Skills-compatible agents.

而不是保证“任何 Agent 安装后都能自动运行”。

## Voice 与 Memory

Voice 是可选能力。

- 如果运行环境支持语音，优先使用口语化、一问一答的面试体验。
- 如果不支持语音，使用适合口头回答的简洁文本。

Persistent Memory 也是可选能力。

- 如果运行环境有可靠的持久化能力，可以记录历史面试状态。
- 如果没有，只在当前会话维护状态，不假装已经永久保存。

## 版本

当前版本：`v1.3.1`

v1.3.1 的主要变化：

- 入口文件恢复并保持标准名称 `SKILL.md`
- 仅项目文件夹使用中文展示名
- `SKILL.md` 内部展示标题改为 `AI Agent 电商产品经理面试官｜AI PM 模拟面试`
- frontmatter 的机器 `name` 保持兼容的英文 slug：`ai-agent-ecommerce-pm-interviewer`
- 新增 `metadata.display_name` 保存中文展示名

v1.3.0 的主要变化：

- 中文版项目展示名统一为 `AI Agent 电商产品经理面试官｜AI PM 模拟面试`
- 根目录入口 MD 文件改名为 `SKILL.md`
- README 标题与目录结构同步中文化
- 保留 frontmatter 中规范的机器 `name`，保证兼容性
- 后续英文版单独维护，不与本中文版混合

v1.2.1 的主要变化：

- 将 `SKILL.md` 移到仓库根目录
- 将 `references/` 同步移到仓库根目录
- 删除原 `skills/ai-agent-pm-interviewer/` 嵌套层级
- clone 仓库后可直接从根目录发现和加载 Skill

v1.2.0 的主要变化：

- 修复首题容易固定为“GMV 同比下降 25%”的问题
- 新增 `RANDOMIZATION.md`
- 第一题采用近似均匀领域随机
- 领域确定后继续随机场景、问题角度和难度
- 第二题开始才恢复弱项 / 核心领域加权
- 明确所有示例题都不是默认题
- 增加最近问题、领域和场景去重

v1.1.0 的主要变化：

- 中文化 Skill
- 将超长 `SKILL.md` 拆分为主 Skill + references
- 引入 Progressive Disclosure
- 明确跨 Agent 兼容性边界
- 增加面试策略、评分与状态定义文件
- 增加 MIT License
