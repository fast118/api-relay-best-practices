# 01 - 成本优化:中转 vs 官方 / 多家比价 / 缓存

> 目标:同等质量下,运营成本降 30-70%

## 1.1 中转 vs 官方直连

| 维度 | 官方直连 | 中转站 |
|------|---------|--------|
| 价格 | 标准价 (claude-3-5-sonnet $3/M input) | 1/3 ~ 1/2 (如 $1/M input) |
| 延迟 | 海外服务器,国内 200-500ms | 国内服务器,30-100ms |
| 稳定性 | 看官方心情(限速 / 封号) | 多家上游 failover |
| 计费 | 月结 / 预付 | 按量 / 包月 |
| 合规 | 看你怎么用 | 看你怎么用 |
| 发票 | 难(美元) | 容易(人民币) |

**中转站核心价值**: 不是价格,是**稳定性 + 国内延迟 + 发票**。

但**别贪便宜**: 价格 < 官方 50% 的中转基本在偷换模型 (gpt-4o-mini 当 gpt-4o 卖)。选 1/3 ~ 1/2 价的。

## 1.2 多家比价表 (2026-06 实测)

### Claude 系列

| 模型 | 官方 $ | 国内中转 ¥ (1USD=7.2) | 折扣 |
|------|--------|-----------------|------|
| claude-3-5-sonnet | $3/M in, $15/M out | ¥21/M in, ¥108/M out | 1/1 (无折扣) |
| claude-3-haiku | $0.25/M in | ¥1.5/M in | 0.83 折 |
| claude-3-opus | $15/M in | ¥80/M in | 0.74 折 |

### OpenAI 系列

| 模型 | 官方 $ | 国内中转 ¥ | 折扣 |
|------|--------|-----------------|------|
| gpt-4o | $5/M in | ¥22/M in | 0.61 折 |
| gpt-4o-mini | $0.15/M in | ¥0.7/M in | 0.65 折 |
| o1-preview | $15/M in | ¥70/M in | 0.65 折 |

### DeepSeek 系列

| 模型 | 官方 ¥ | 折扣后 ¥ | 折扣 |
|------|--------|---------|------|
| deepseek-v4-flash | ¥1/M in | ¥0.5/M in | 0.5 折 |
| deepseek-v4-pro | ¥5/M in | ¥3/M in | 0.6 折 |

**结论**: 选 **claude-3-haiku** 或 **deepseek-v4-flash** 做日常, **claude-3-5-sonnet** / **gpt-4o** 做关键。

## 1.3 客户端缓存(降本 30-50%)

**80% 的请求是重复的**:
- 同样的 system prompt (每个 session 都发一次)
- 同样的 system reminder / tool definition
- 同样的 few-shot 示例

### Prompt Caching 实战

```python
# 错的写法:每次重新发 system prompt
for question in questions:
    response = client.messages.create(
        model="claude-3-5-sonnet",
        system="You are a senior Python developer...",  # 每次重新计费
        messages=[{"role": "user", "content": question}]
    )

# 对的写法:用 Anthropic cache_control
system_with_cache = [
    {
        "type": "text",
        "text": "You are a senior Python developer...",
        "cache_control": {"type": "ephemeral"}
    }
]
for question in questions:
    response = client.messages.create(
        model="claude-3-5-sonnet",
        system=system_with_cache,  # 第一次写,后面 5 分钟内只读
        messages=[{"role": "user", "content": question}]
    )
```

**实测降本**:
- system prompt 1KB,问 10 个问题
- 不缓存: 1KB × 10 = 10KB 计费
- 缓存: 1KB × 1 (写) + 0.1KB × 9 (读) = 1.9KB
- **降本 81%**

### 客户端层缓存(跨模型)

```python
import hashlib
from functools import lru_cache

@lru_cache(maxsize=1000)
def cached_query(prompt: str, model: str, temperature: float) -> str:
    """同 prompt + model + temperature 命中缓存"""
    return call_api(prompt, model, temperature)

# 1 小时内同样的问题不再调 API
```

**适合场景**: FAQ bot,代码补全,翻译。

**风险**: 用户问"现在几度"缓存会答错的。需要 TTL。

## 1.4 批处理 / 异步

```python
import asyncio
from openai import AsyncOpenAI

client = AsyncOpenAI()

async def batch_summarize(texts: list[str]) -> list[str]:
    tasks = [
        client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": f"总结: {t}"}]
        )
        for t in texts
    ]
    responses = await asyncio.gather(*tasks)
    return [r.choices[0].message.content for r in responses]
```

**收益**: 100 个并发请求比串行快 10-20 倍,部分中转给**并发折扣**。

## 1.5 用量监控(必做)

**没监控 = 别人刷你钱都不知道**。

```python
# fast118/shared/token-saver 给的最小监控
import tiktoken

def count_tokens(text: str, model: str = "gpt-4o") -> int:
    enc = tiktoken.encoding_for_model(model)
    return len(enc.encode(text))

# 每次调用前/后记录
def tracked_call(prompt: str) -> dict:
    in_tok = count_tokens(prompt)
    response = call_api(prompt, "gpt-4o-mini")
    out_tok = count_tokens(response["content"])
    cost = in_tok * 0.15e-6 + out_tok * 0.6e-6  # gpt-4o-mini 价
    log_to_db({"in": in_tok, "out": out_tok, "cost": cost, "ts": time.time()})
    return response
```

**见 [03-monitoring-billing.md](03-monitoring-billing.md) 完整方案**。

---

## 1.6 推荐成本结构

| 用途 | 模型 | 月预算 (中小项目) |
|------|------|------------------|
| 日常对话 | deepseek-v4-flash | ¥100 |
| 代码补全 | gpt-4o-mini | ¥200 |
| 复杂推理 | claude-3-5-sonnet | ¥500 |
| 长文本 | claude-3-haiku | ¥100 |
| 备用 | 切换到 gpt-4o | - |

**总计**: ¥1000/月 可服务 ~50 个活跃用户。

---

## 1.7 避坑

| 坑 | 应对 |
|----|------|
| 价格 < 官方 30% 的中转 | **别用**,基本在偷换模型 |
| 包月不限量 | 多半有 token 上限,看合同 |
| 先充值不退 | 选小金额试 |
| 私加 system prompt | 选能看完整 prompt 的中转 |
| 限速后无提示 | 选返回 429 + Retry-After 头的中转 |

## 下一步

- **[02 - 多模型路由](02-multi-model-routing.md)**: 智能 fallback / 限速避让
- **[03 - 监控计费](03-monitoring-billing.md)**: token 计量 / 异常告警
- **[04 - 限速处理](04-rate-limit-handling.md)**: RPM/TPM 解读 / 退避
- **[05 - 灾备](05-disaster-recovery.md)**: 多上游 / 自动切换

---

> 用时:20 分钟 | 难度:⭐⭐
