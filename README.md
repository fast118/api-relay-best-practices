# API Relay Best Practices

> Token 中转站 (API Relay) 运营最佳实践
>
> 成本 / 路由 / 监控 / 限速 / 灾备 5 大维度
>
> 中文圈最系统的 AI API 运营手册

---

## 这是什么?

**API Relay** = 把上游 AI (OpenAI / Anthropic / Google / DeepSeek 等) 包一层,提供 OpenAI 兼容接口给下游,中间赚差价 + 解决国内访问问题。

但运营一个 relay 容易踩坑:
- 上游按 token 计费,自己**没监控**就是给别人刷钱
- 限速 / 配额 / 计费策略各家不同,没**路由策略**就崩
- 出问题 (上游挂了 / 网络断 / 配错) 没**灾备**就丢客

本教程给运营者 5 章实战指南,**配套 5 个 ops 脚本**,复制就能用。

---

## 目录

| # | 章节 | 主题 | 时长 |
|---|------|------|------|
| [01](docs/01-cost-optimization.md) | **成本优化** —— 中转 vs 官方 / 多家比价 / 缓存 / 计费策略 | 20 min |
| [02](docs/02-multi-model-routing.md) | **多模型路由** —— 智能 fallback / 限速避让 / 优先级队列 | 25 min |
| [03](docs/03-monitoring-billing.md) | **监控计费** —— token 计量 / 异常告警 / 客户用量 | 30 min |
| [04](docs/04-rate-limit-handling.md) | **限速处理** —— RPM/TPM 解读 / 排队 / 重试 / 退避 | 20 min |
| [05](docs/05-disaster-recovery.md) | **灾备** —— 多上游 / 健康检查 / 自动切换 / 灰度发布 | 25 min |

---

## 一句话摘要

> **如果只能记一句: relay = 计费清楚 + 路由聪明 + 监控实时 + 出事能切。**

---

## 跟开源项目关系

本教程引用以下 fast118 工具:

- [codex-pp](https://github.com/fast118/codex-pp) —— 客户端示例(多 provider / 国内直连)
- [free-ai-router](https://github.com/fast118/free-ai-router) —— 多后端 fallback 路由器
- [ai-agent-skills](https://github.com/fast118/ai-agent-skills) —— 13 个跨 AI 工具的 skills
- [cc-switch](https://github.com/fast118/cc-switch) —— 桌面 GUI 切换 AI 工具

---

## 谁该看

- 运营自有 token 中转站的人 (你!)
- 想了解 AI API 行业套利的独立开发者
- 公司内训给 IT 部门看(降本 / 风险管控)

---

## 贡献

- **Issue:** GitHub 提
- **PR:** 欢迎补充章节 / 实战案例
- **微信群:** 见主页
