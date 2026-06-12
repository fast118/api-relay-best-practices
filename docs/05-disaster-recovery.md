# 05 - 灾备:多上游 / 健康检查 / 自动切换 / 灰度发布

> 目标:任何上游挂掉 1 分钟内自动切,用户无感

## 5.1 灾备原则

| 原则 | 实现 |
|------|------|
| **不把鸡蛋放一个篮子** | 至少 2 个上游,业务关键 3 个 |
| **健康检查常驻** | 每 30s ping,失败标记 unhealthy |
| **自动 failover** | 路由层跳过 unhealthy |
| **灰度发布** | 10% → 50% → 100% 切流 |
| **告警 + 人工介入** | 自动切 5 分钟不恢复,告警人 |

## 5.2 多上游配置

```yaml
# config/providers.yaml
providers:
  # Tier 1: 主
  - name: anthropic-main
    type: anthropic
    base_url: https://api.anthropic.com
    api_key: ${ANTHROPIC_KEY_MAIN}
    weight: 70           # 70% 流量
    models: [claude-3-5-sonnet, claude-3-haiku]

  # Tier 1 备
  - name: anthropic-backup
    type: anthropic
    base_url: https://api.anthropic.com
    api_key: ${ANTHROPIC_KEY_BACKUP}
    weight: 30
    models: [claude-3-5-sonnet, claude-3-haiku]

  # Tier 2 跨厂商
  - name: skillai-main
    type: openai_compat
    base_url: https://api.skillai.top
    api_key: ${SKILLAI_KEY}
    weight: 50
    models: [claude-3-5-sonnet, gpt-4o-mini, deepseek-v4-flash]

  # Tier 2 备 (同厂商不同 key)
  - name: skillai-backup
    type: openai_compat
    base_url: https://api.skillai.top
    api_key: ${SKILLAI_KEY_BACKUP}
    weight: 50
    models: [claude-3-5-sonnet, gpt-4o-mini, deepseek-v4-flash]

  # Tier 3 紧急 (免费层)
  - name: github-models
    type: openai_compat
    base_url: https://models.inference.ai.azure.com
    api_key: ${GITHUB_TOKEN}
    weight: 0  # 平时不接, 灾备时启用
    models: [gpt-4o-mini, phi-4]
```

## 5.3 健康检查 (后台守护)

```python
import asyncio
import aiohttp
import time

class HealthChecker:
    def __init__(self, providers: list, check_interval: int = 30):
        self.providers = providers
        self.interval = check_interval
        self.healthy = {p["name"]: True for p in providers}
        self.last_check = {p["name"]: 0 for p in providers}

    async def start(self):
        asyncio.create_task(self._loop())

    async def _loop(self):
        while True:
            await self.check_all()
            await asyncio.sleep(self.interval)

    async def check_all(self):
        await asyncio.gather(*[self.check_one(p) for p in self.providers])

    async def check_one(self, provider: dict):
        url = f"{provider['base_url']}/v1/models"
        headers = {"Authorization": f"Bearer {provider['api_key']}"}
        try:
            async with aiohttp.ClientSession() as session:
                async with session.get(
                    url, headers=headers,
                    timeout=aiohttp.ClientTimeout(total=5),
                ) as r:
                    healthy = r.status == 200
        except Exception as e:
            healthy = False
            print(f"Health check failed for {provider['name']}: {e}")

        prev = self.healthy[provider["name"]]
        self.healthy[provider["name"]] = healthy
        self.last_check[provider["name"]] = time.time()

        if prev and not healthy:
            alert("ERROR", f"Upstream {provider['name']} went DOWN")
        elif not prev and healthy:
            alert("INFO", f"Upstream {provider['name']} recovered")
```

## 5.4 智能路由

```python
class DRRouter:
    def __init__(self, providers: list, health: HealthChecker):
        self.providers = providers
        self.health = health

    def get_providers(self, model: str) -> list:
        """返回该 model 的可用上游,按 weight 排序"""
        available = [
            p for p in self.providers
            if model in p.get("models", [])
            and self.health.healthy[p["name"]]
        ]
        # 按 weight 降序
        return sorted(available, key=lambda p: p["weight"], reverse=True)

    async def route(self, model: str, messages: list, **kwargs) -> dict:
        candidates = self.get_providers(model)
        if not candidates:
            raise NoProviderError(f"No healthy provider for {model}")

        last_err = None
        for p in candidates:
            try:
                client = openai.AsyncOpenAI(
                    base_url=p["base_url"],
                    api_key=p["api_key"],
                    timeout=10,
                )
                response = await client.chat.completions.create(
                    model=model, messages=messages, **kwargs,
                )
                return {"provider": p["name"], "response": response}
            except Exception as e:
                last_err = e
                continue
        raise AllProvidersFailed(f"All {len(candidates)} failed: {last_err}")
```

## 5.5 灰度发布 (新上游接入)

**10% → 50% → 100% 三步走**:

```python
# 第 1 天: 10% 流量到新上游
for p in providers:
    if p["name"] == "new-provider":
        p["weight"] = 10
    else:
        p["weight"] = 90

# 跑 1 天, 观察延迟 + 错误率

# 第 2 天: 50%
for p in providers:
    if p["name"] == "new-provider":
        p["weight"] = 50

# 第 3 天: 100%
for p in providers:
    if p["name"] == "new-provider":
        p["weight"] = 100
```

**或者按用户分批**: 选 1% 客户 → 5% → 20% → 100%,每阶段观察 24h。

## 5.6 跨地域容灾

**主 + 跨地域备**:

```yaml
# us-west (主)
providers:
  - name: anthropic-us
    base_url: https://api.anthropic.com
    # 直连
  - name: skillai-cn
    base_url: https://api.skillai.top
    # 国内中转

# 灾备: 完全独立的基础设施
# 一旦主集群挂, 切到灾备集群 (DNS 切 / LB 切)
```

**DNS 切流** (Cloudflare):

```bash
# 切到灾备
curl -X PATCH "https://api.cloudflare.com/.../dns/..." \
  -d '{"content":"203.0.113.1"}'  # 灾备 IP
```

## 5.7 数据库备份

**关键表必须每日备份**:

```bash
# cron: 每天 03:00 备份
sqlite3 /data/relay.db ".backup '/data/backup/relay-$(date +%Y%m%d).db'"
# 保留 30 天
find /data/backup/ -name "relay-*.db" -mtime +30 -delete

# 上传到 S3
aws s3 cp /data/backup/relay-$(date +%Y%m%d).db s3://relay-backup/$(date +%Y/%m/%d)/
```

## 5.8 应急 Runbook

**当主上游挂了, 你应该**:

1. **30s 内**: HealthChecker 自动标记 unhealthy, 路由跳过
2. **1min 内**: 流量自动切到备 1
3. **5min 内**: 观察备 1 流量稳定, P99 延迟正常
4. **10min 内**: 收到告警 (邮件 + 微信), 人工确认
5. **30min 内**: 排查主上游问题, 决定是否切回
6. **2h 内**: 主上游恢复, 灰度切回 (10% → 50% → 100%)

**最坏情况**: 备 1 也挂了
- 自动切备 2 (跨厂商)
- 紧急启用 Tier 3 (免费层, 限速但可用)
- 给客户发"系统维护"通知

## 5.9 故障演练

**每月一次**:
- 主动 kill 一个上游容器
- 观察自动切换 + 告警是否触发
- 测量切换延迟 (应该 < 30s)
- 记录, 改进

**年度一次**:
- 模拟"全数据中心挂了"
- DNS 切到灾备
- 客户访问连续性

## 下一步

完结! 回到 [README](../README.md) 看其他章节。

---

> 用时:25 分钟 | 难度:⭐⭐⭐⭐
