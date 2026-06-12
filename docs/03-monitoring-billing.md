# 03 - 监控计费:token 计量 / 异常告警 / 客户用量

> 目标:每一笔调用都记账,异常 1 分钟内发现

## 3.1 必备指标

| 指标 | 采样频率 | 告警阈值 |
|------|---------|---------|
| 请求 QPS | 10s | 突增 5x |
| 错误率 (5xx) | 10s | > 5% |
| P99 延迟 | 10s | > 10s |
| Token 用量 (in+out) | 1min | 突增 3x 或单客户 1h 超 ¥100 |
| 上游限速 (429) | 1min | > 10% |
| 余额 | 1h | < ¥100 |

## 3.2 Token 计量

**精确** (OpenAI 兼容接口的 `usage` 字段):

```python
response = await client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": prompt}],
)

in_tokens = response.usage.prompt_tokens
out_tokens = response.usage.completion_tokens
total_tokens = response.usage.total_tokens
```

**估算** (tiktoken 库,用于请求前预估):

```python
import tiktoken

def estimate_tokens(text: str, model: str = "gpt-4o") -> int:
    try:
        enc = tiktoken.encoding_for_model(model)
    except KeyError:
        enc = tiktoken.get_encoding("cl100k_base")
    return len(enc.encode(text))
```

**为什么重要**: 请求前预估,可以**提前 reject 超过用户余额的请求**,避免事后追账。

## 3.3 数据库 schema

```sql
-- 请求记录
CREATE TABLE requests (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    ts REAL NOT NULL,
    user_id TEXT NOT NULL,
    api_key_hash TEXT NOT NULL,  -- 不存原 key,存 hash
    model TEXT NOT NULL,
    provider TEXT NOT NULL,
    in_tokens INTEGER NOT NULL,
    out_tokens INTEGER NOT NULL,
    cost_cny REAL NOT NULL,
    latency_ms INTEGER NOT NULL,
    status TEXT NOT NULL,  -- 'ok' | 'rate_limit' | 'error'
    error_msg TEXT
);

CREATE INDEX idx_user_ts ON requests(user_id, ts);
CREATE INDEX idx_ts ON requests(ts);

-- 用户余额
CREATE TABLE users (
    user_id TEXT PRIMARY KEY,
    balance_cny REAL NOT NULL DEFAULT 0,
    tier TEXT NOT NULL DEFAULT 'normal',  -- 'vip' | 'normal' | 'free'
    rate_limit_rpm INTEGER NOT NULL DEFAULT 60,
    created_at REAL NOT NULL
);

-- 充值记录
CREATE TABLE recharges (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id TEXT NOT NULL,
    amount_cny REAL NOT NULL,
    method TEXT NOT NULL,  -- 'wechat' | 'alipay' | 'usdt'
    ts REAL NOT NULL,
    external_order_id TEXT
);
```

## 3.4 用量记录 (Python)

```python
import sqlite3
import time
import hashlib

DB = "/data/relay.db"

def log_request(
    user_id: str,
    api_key: str,
    model: str,
    provider: str,
    in_tokens: int,
    out_tokens: int,
    cost_cny: float,
    latency_ms: int,
    status: str,
    error_msg: str = None,
):
    conn = sqlite3.connect(DB)
    conn.execute("""
        INSERT INTO requests
        (ts, user_id, api_key_hash, model, provider,
         in_tokens, out_tokens, cost_cny, latency_ms, status, error_msg)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
    """, (
        time.time(),
        user_id,
        hashlib.sha256(api_key.encode()).hexdigest()[:16],
        model,
        provider,
        in_tokens,
        out_tokens,
        cost_cny,
        latency_ms,
        status,
        error_msg,
    ))
    conn.commit()
    conn.close()

def get_user_balance(user_id: str) -> float:
    conn = sqlite3.connect(DB)
    row = conn.execute(
        "SELECT balance_cny FROM users WHERE user_id = ?", (user_id,)
    ).fetchone()
    conn.close()
    return row[0] if row else 0
```

## 3.5 余额检查 + 拦截

```python
class RelayMiddleware:
    def __init__(self, cost_estimator):
        self.cost = cost_estimator

    async def before_request(self, user_id: str, model: str, est_tokens: int) -> bool:
        balance = get_user_balance(user_id)
        est_cost = self.cost.estimate(model, est_tokens)
        if balance < est_cost:
            raise InsufficientBalanceError(
                f"余额 {balance:.2f} < 预估 {est_cost:.2f}"
            )
        return True

    async def after_request(
        self, user_id: str, model: str, provider: str,
        in_tokens: int, out_tokens: int, cost: float,
        latency_ms: int, status: str, error: str = None,
    ):
        log_request(
            user_id=user_id, api_key="", model=model, provider=provider,
            in_tokens=in_tokens, out_tokens=out_tokens, cost_cny=cost,
            latency_ms=latency_ms, status=status, error_msg=error,
        )
        # 扣余额
        conn = sqlite3.connect(DB)
        conn.execute(
            "UPDATE users SET balance_cny = balance_cny - ? WHERE user_id = ?",
            (cost, user_id),
        )
        conn.commit()
        conn.close()
```

## 3.6 异常告警

### 单客户用量突增 (刷钱迹象)

```sql
-- 1 小时内单客户用量超过 ¥100 → 告警
SELECT user_id, SUM(cost_cny) as cost
FROM requests
WHERE ts > strftime('%s', 'now', '-1 hour')
GROUP BY user_id
HAVING cost > 100
ORDER BY cost DESC;
```

### 错误率飙升

```sql
-- 5xx 错误率 > 5% → 告警
SELECT
  COUNT(*) as total,
  SUM(CASE WHEN status != 'ok' THEN 1 ELSE 0 END) as errors,
  SUM(CASE WHEN status != 'ok' THEN 1 ELSE 0 END) * 1.0 / COUNT(*) as err_rate
FROM requests
WHERE ts > strftime('%s', 'now', '-5 minutes');
```

### 上游 429 暴增

```sql
-- 限速占比 > 10% → 准备切上游
SELECT
  provider,
  COUNT(*) as total,
  SUM(CASE WHEN status = 'rate_limit' THEN 1 ELSE 0 END) as limited
FROM requests
WHERE ts > strftime('%s', 'now', '-5 minutes')
GROUP BY provider
HAVING limited * 1.0 / total > 0.1;
```

## 3.7 告警通知

**最简方案 (邮件 + 微信)**:

```python
import smtplib
import requests

def alert(level: str, msg: str):
    # 邮件
    smtp = smtplib.SMTP("smtp.163.com", 587)
    smtp.login("alert@yourdomain.com", "...")
    smtp.sendmail(
        "alert@yourdomain.com",
        "you@yourdomain.com",
        f"Subject: [{level}] Relay Alert\n\n{msg}",
    )
    smtp.quit()

    # 微信 (Server酱 / PushPlus)
    requests.post("https://sctapi.ftqq.com/SEND_KEY.send", data={
        "title": f"[{level}] Relay Alert",
        "desp": msg,
    })

# 用法
alert("ERROR", "5 分钟内错误率 12% (阈值 5%), 当前上游 anthropic 401 居多")
```

## 3.8 客户用量查询 API

```python
@app.get("/v1/usage/{user_id}")
async def get_usage(user_id: str, days: int = 7):
    conn = sqlite3.connect(DB)
    rows = conn.execute("""
        SELECT
          date(ts, 'unixepoch') as day,
          SUM(in_tokens) as in_tok,
          SUM(out_tokens) as out_tok,
          SUM(cost_cny) as cost,
          COUNT(*) as reqs
        FROM requests
        WHERE user_id = ? AND ts > strftime('%s', 'now', ?)
        GROUP BY day
        ORDER BY day DESC
    """, (user_id, f"-{days} days")).fetchall()
    conn.close()
    return [
        {"day": r[0], "in_tokens": r[1], "out_tokens": r[2],
         "cost_cny": r[3], "requests": r[4]}
        for r in rows
    ]
```

## 3.9 关键经验

| 坑 | 应对 |
|----|------|
| 客户刷钱 | 单客户 1h 上限 + IP 限速 + 用量告警 |
| 余额算错 (浮点) | **整数 cents 计算** (`balance_cents INTEGER`) |
| 请求失败也扣费 | 失败不计费, 只记 log |
| 数据库锁 | 用 WAL 模式 + 短事务 |
| 时区错乱 | 全部存 unix 时间戳, 显示时再转 |

## 下一步

- **[04 - 限速处理](04-rate-limit-handling.md)**: RPM/TPM 解读 / 退避
- **[05 - 灾备](05-disaster-recovery.md)**: 多上游 / 自动切换

---

> 用时:30 分钟 | 难度:⭐⭐⭐
