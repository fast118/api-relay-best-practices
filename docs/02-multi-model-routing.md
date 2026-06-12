# 02 - 多模型路由:智能 fallback / 限速避让 / 优先级队列

> 目标:上游任何一个挂了 / 限速,自动切到备选,**用户无感**

## 2.1 路由策略

```
请求进来
  ↓
按 (模型, 优先级) 选上游
  ↓
试 主上游 (500ms 内)
  ↓
失败 / 限速 / 超时
  ↓
切 备选 1 (300ms 内)
  ↓
失败 → 备选 2 → 备选 3 → 用户报错
```

**核心代码** (基于 [free-ai-router](https://github.com/fast118/free-ai-router) 简化版):

```python
class RelayRouter:
    def __init__(self, providers: list[dict]):
        # providers = [
        #   {"name": "anthropic", "priority": 1, "base_url": "...", "key": "..."},
        #   {"name": "skillai", "priority": 2, "base_url": "...", "key": "..."},
        #   {"name": "groq", "priority": 3, "base_url": "...", "key": "..."},
        # ]
        self.providers = sorted(providers, key=lambda p: p["priority"])

    async def route(self, model: str, messages: list, **kwargs) -> dict:
        last_error = None
        for p in self.providers:
            try:
                client = openai.AsyncOpenAI(
                    base_url=p["base_url"],
                    api_key=p["key"],
                    timeout=5,
                )
                response = await client.chat.completions.create(
                    model=model,
                    messages=messages,
                    **kwargs,
                )
                return {
                    "provider": p["name"],
                    "content": response.choices[0].message.content,
                    "usage": response.usage,
                }
            except (openai.RateLimitError, openai.APITimeoutError, openai.APIError) as e:
                last_error = e
                continue  # 切下一个
        raise RuntimeError(f"All providers failed: {last_error}")
```

## 2.2 限速避让

**不同模型的限速不同**:

| 模型 | RPM (请求/分) | TPM (token/分) |
|------|---------------|----------------|
| gpt-4o (Tier 1) | 500 | 30K |
| gpt-4o-mini | 500 | 200K |
| claude-3-5-sonnet | 50 | 40K |
| deepseek-v4-flash | 1000 | 1M |

**策略**:
- 同一模型在 A 中转用完 → 切 B 中转
- 同一中转不同模型,小模型优先(配额大)

```python
class RateLimitTracker:
    def __init__(self):
        self.usage = {}  # {(provider, model): (window_start_ts, used_rpm, used_tpm)}

    def can_route(self, provider: str, model: str, est_tokens: int) -> bool:
        key = (provider, model)
        now = time.time()
        if key not in self.usage or now - self.usage[key][0] > 60:
            self.usage[key] = (now, 0, 0)
        _, used_rpm, used_tpm = self.usage[key]
        limit_rpm, limit_tpm = get_limits(provider, model)
        return used_rpm < limit_rpm and used_tpm + est_tokens < limit_tpm

    def consume(self, provider: str, model: str, used_rpm: int = 1, used_tpm: int = 0):
        key = (provider, model)
        _, r, t = self.usage[key]
        self.usage[key] = (self.usage[key][0], r + used_rpm, t + used_tpm)
```

## 2.3 优先级队列

**重要请求(付费用户)优先**:

```python
import asyncio

class PriorityRouter:
    def __init__(self):
        self.queues = {
            "vip": asyncio.Queue(),
            "normal": asyncio.Queue(),
        }

    async def submit(self, request: dict, tier: str = "normal"):
        await self.queues[tier].put(request)

    async def worker(self, router: RelayRouter):
        while True:
            # VIP 优先
            request = await self.queues["vip"].get() if not self.queues["vip"].empty() \
                else await self.queues["normal"].get()
            try:
                result = await router.route(**request)
                request["future"].set_result(result)
            except Exception as e:
                request["future"].set_exception(e)
```

**降级**:
- 优先用 deepseek-v4-flash (便宜快) 给 normal
- vip 用 claude-3-5-sonnet (强但慢)

## 2.4 模型映射

**同一个 OpenAI 兼容接口,跑不同模型**:

```python
# 用户请求 gpt-4o-mini
# 但内部按客户 tier 路由到不同上游

TIER_MODEL_MAP = {
    "vip": {
        "gpt-4o-mini": "claude-3-5-sonnet",  # VIP 升配
        "gpt-4o": "claude-3-opus",
    },
    "normal": {
        "gpt-4o-mini": "deepseek-v4-flash",  # 降配
        "gpt-4o": "gpt-4o-mini",
    },
    "free": {
        "gpt-4o-mini": "deepseek-v4-flash",  # 强制降配
    },
}
```

**好处**: 用户只看到一个 gpt-4o-mini,但不同 tier 体验不同。

## 2.5 健康检查

**后台定时 ping 上游**:

```python
import aiohttp

async def health_check(url: str, key: str) -> bool:
    try:
        async with aiohttp.ClientSession() as session:
            async with session.get(
                f"{url}/v1/models",
                headers={"Authorization": f"Bearer {key}"},
                timeout=aiohttp.ClientTimeout(total=5),
            ) as r:
                return r.status == 200
    except Exception:
        return False

# 每 30 秒跑一次
async def monitor(providers: list):
    while True:
        for p in providers:
            p["healthy"] = await health_check(p["base_url"], p["key"])
        await asyncio.sleep(30)
```

**故障时**:
- 标记 unhealthy
- 路由自动跳过
- 恢复后自动加回

## 2.6 限速响应处理

```python
async def route_with_retry(router, request, max_retries=3):
    for i in range(max_retries):
        try:
            return await router.route(**request)
        except openai.RateLimitError as e:
            # 429: 看 Retry-After 头
            retry_after = float(e.response.headers.get("Retry-After", 1))
            await asyncio.sleep(retry_after * (i + 1))  # 指数退避
        except openai.APITimeoutError:
            await asyncio.sleep(0.5 * (i + 1))
    raise RuntimeError("All retries exhausted")
```

## 2.7 完整代码

参考 [free-ai-router](https://github.com/fast118/free-ai-router) 完整实现:
- 多 provider 配置 (YAML / JSON)
- 健康检查后台任务
- 限速追踪
- 失败重试 + 指数退避
- 用量统计

## 下一步

- **[03 - 监控计费](03-monitoring-billing.md)**: token 计量 / 异常告警
- **[04 - 限速处理](04-rate-limit-handling.md)**: RPM/TPM 解读
- **[05 - 灾备](05-disaster-recovery.md)**: 多上游 / 自动切换

---

> 用时:25 分钟 | 难度:⭐⭐⭐
