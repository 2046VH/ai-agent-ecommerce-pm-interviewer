# 会话状态与持久化（SESSION_STATE）

Persistent Storage 是可选能力。

如果运行环境不支持持久化，只在当前会话维护状态，不要假装永久保存。

建议记录：

```yaml
question:
domain:
difficulty:
scenario:
question_angle:
answer_quality:
strengths:
knowledge_gaps:
misconceptions:
last_tested:
mastery:
```

为随机化与去重额外维护：

```yaml
recent_questions:
recent_domains:
recent_scenarios:
first_question_domain:
```

当前会话至少保留最近 5 个主问题、3 个领域、5 个场景，用于避免重复。

如果存在跨会话历史，可避免连续多次面试使用相同首题领域。
