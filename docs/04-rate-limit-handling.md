# 04 - 限速处理:RPM/TPM 解读 / 排队 / 重试 / 退避

> 目标:上游限速不甩错给用户,优雅降级或排队

## 4.1 RPM / TPM 是什么

| 缩写 | 全称 | 含义 |
|------|------|------|
| **RPM** | Requests Per Minute | 每分钟请求数 |
| **TPM** | Tokens Per Minute | 每分钟 token 数 |
| **RPD** | Requests Per Day | 每天请求数(少用) |
| **TPD** | Tokens Per Day | 每天 token 数(少用) |

**示例**: "gpt-4o Tier 1: 500 RPM, 30K TPM"
- 1 分钟最多 500 个请求
- 1 分钟最多 30K token (input + output 算一起)

## 4.2 各家限速表 (2026-06)

### OpenAI

| 模型 | Tier | RPM | TPM |
|------|------|-----|-----|
| gpt-4o | 1 | 500 | 30K |
| gpt-4o | 5 (年消费 $1K+) | 5K | 450K |
| gpt-4o-mini | 1 | 500 | 200K |
| o1-preview | 1 | 500 | 30K |

### Anthropic

| 模型 | Tier | RPM | TPM | ITPM (input) | OTPM (output) |
|------|------|-----|-----|--------------|---------------|
| claude-3-5-sonnet | 1 | 50 | 40K | 30K | 10K |
| claude-3-haiku | 1 | 50 | 50K | 40K | 10K |

### Google (Gemini)

| 模型 | RPM | TPM |
|------|-----|-----|
| gemini-2.0-flash | 15 | 1M |
| gemini-1.5-pro | 2 | 32K |

### DeepSeek

| 模型 | RPM | TPM |
|------|-----|-----|
| deepseek-v4-flash | 1000 | 1M |

## 4.3 限速优先级

**TPM 总是先撞** (因为输出 token 多):

```python
# 例: 100 个请求, 每个 200 input + 800 output = 1000 token
# → 1 分钟 100K token

# gpt-4o Tier 1: 30K TPM → 超限!
# gpt-4o-mini: 200K TPM → 够用
```

**优化**: 输出越多越容易撞 TPM。**降低 max_tokens** 是最直接的办法。

## 4.4 客户端正确姿势

### 看 429 响应头

```python
import openai

try:
    response = client.chat.completions.create(...)
except openai.RateLimitError as e:
    # Anthropic 返回这个头
    retry_after = e.response.headers.get("retry-after")  # 秒
    # OpenAI 返回这个头
    rpm_limit = e.response.headers.get("x-ratelimit-limit-requests")
    rpm_remaining = e.response.headers.get("x-ratelimit-remaining-requests")
    tpm_limit = e.response.headers.get("x-ratelimit-limit-tokens")
    tpm_remaining = e.response.headers.get("x-ratelimit-remaining-tokens")
    reset_time = e.response.headers.get("x-ratelimit-reset")  # unix timestamp
    print(f"需等 {retry_after}s, 剩 {rpm_remaining}/{rpm_limit} req, {tpm_remaining}/{tpm_limit} tok")
```

### 指数退避

```python
import random

def retry_with_backoff(fn, max_retries=5):
    for i in range(max_retries):
        try:
            return fn()
        except openai.RateLimitError as e:
            if i == max_retries - 1:
                raise
            # 指数退避 + 抖动
            wait = min(2 ** i, 60) + random.uniform(0, 1)
            time.sleep(wait)
```

**jitter** 关键: 多个客户端同时撞限速时,**不**加 jitter 会出现"惊群"(全部一起重试)。

## 4.5 服务端限流 (token bucket)

**最简实现**:

```python
import time
import threading

class TokenBucket:
    """单线程 token bucket"""
    def __init__(self, rate: float, capacity: int):
        # rate: 每秒补充多少 token
        # capacity: 桶容量
        self.rate = rate
        self.capacity = capacity
        self.tokens = capacity
        self.last = time.time()
        self.lock = threading.Lock()

    def acquire(self, tokens: int = 1) -> bool:
        with self.lock:
            now = time.time()
            self.tokens = min(self.capacity, self.tokens + (now - self.last) * self.rate)
            self.last = now
            if self.tokens >= tokens:
                self.tokens -= tokens
                return True
            return False

# 用法
bucket_rpm = TokenBucket(rate=500/60, capacity=500)  # 500 RPM
bucket_tpm = TokenBucket(rate=30000/60, capacity=30000)  # 30K TPM

if not bucket_rpm.acquire() or not bucket_tpm.acquire(estimated_tokens):
    raise RateLimitedError("Too many requests or tokens")
```

**Redis 分布式版本** (多实例 relay):

```python
import redis
import time

r = redis.Redis()

def acquire_token(user_id: str, key: str, limit: int, window: int = 60) -> bool:
    """滑动窗口限流"""
    now = time.time()
    pipe = r.pipeline()
    pipe.zremrangebyscore(key, 0, now - window)  # 清旧
    pipe.zcard(key)  # 当前数
    pipe.zadd(key, {f"{now}:{user_id}": now})  # 加新
    pipe.expire(key, window)
    results = pipe.execute()
    count = results[1]
    return count < limit
```

## 4.6 队列削峰

**下游 TPM 100, 上游 200, 用队列削峰**:

```python
import asyncio

class TPMQueue:
    def __init__(self, tpm: int):
        self.tpm = tpm
        self.queue = asyncio.Queue()
        self.used = 0
        self.window_start = time.time()

    async def submit(self, tokens: int) -> dict:
        future = asyncio.get_event_loop().create_future()
        await self.queue.put((tokens, future))
        return await future

    async def worker(self, fn):
        while True:
            tokens, future = await self.queue.get()
            # 等窗口
            now = time.time()
            if now - self.window_start > 60:
                self.used = 0
                self.window_start = now
            while self.used + tokens > self.tpm:
                await asyncio.sleep(0.5)
                now = time.time()
                if now - self.window_start > 60:
                    self.used = 0
                    self.window_start = now
            self.used += tokens
            try:
                result = await fn()
                future.set_result(result)
            except Exception as e:
                future.set_exception(e)
```

## 4.7 用户级限流 (防滥用)

```python
# 客户 A: 100 RPM (VIP)
# 客户 B: 10 RPM (免费)

USER_LIMITS = {
    "user_vip": 100,
    "user_normal": 30,
    "user_free": 5,
}

@app.middleware("http")
async def rate_limit_middleware(request, call_next):
    user_id = request.headers.get("X-User-Id")
    if not user_id or user_id not in USER_LIMITS:
        return JSONResponse({"error": "unauthorized"}, status_code=401)

    limit = USER_LIMITS[user_id]
    key = f"rl:{user_id}"
    if not acquire_token(user_id, key, limit):
        return JSONResponse({"error": "rate limited"}, status_code=429)
    return await call_next(request)
```

## 4.8 重要避坑

| 坑 | 应对 |
|----|------|
| 1 分钟内连续撞 429 | 切上游,别硬等 |
| 客户端没看 Retry-After 头 | 服务端返回标准头,客户端尊重 |
| 多个 relay 共享一个上游 key | 用不同 key,各算各的限速 |
| 用户余额扣费了但请求失败 | 失败不计费 + 退款 |
| 重试导致费用翻倍 | 最多 3 次,加 1s 上限 |

## 下一步

- **[05 - 灾备](05-disaster-recovery.md)**: 多上游 / 自动切换

---

> 用时:20 分钟 | 难度:⭐⭐⭐
