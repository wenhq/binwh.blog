---
title: "Self-Hosting a laya Decision Model Service: A System One for Your Agent"
slug: self-host-laya-decision-model
date: 2026-12-03T18:00:00+08:00
author: wenhq
description: Judgment tasks do not belong on a large model. Self-host laya, an open-weight reimplementation, on a 4GB-RAM CPU-only box as a scoring service - one forward pass returns which option, what score, and how confident - then wire it into Magpie as the routing classifier. Fast and cheap.
draft: false
share: true
tags:
  - AI
  - AI_DecisionModel
  - laya
  - Jev
  - SelfHosting
---

> **LLM-assisted deployment and tuning**: The deployment, code, and tuning described here were done with LLM assistance. Sanity-check the configs and conclusions against your own environment before adopting them. You can also feed this post to an agent and have it do the whole setup for you.

> Jev-style "decision models" do not write text - they only judge. Give them a piece of content and a few predefined options, and a single forward pass returns "which option, what score, how confident".
>
> This post is the implementation: using laya, the open-source reimplementation, to build a Chinese-first judgment service on a 4GB-RAM CPU box (Ubuntu 24.04), wired into Magpie as the routing classifier. Once deployment and the Magpie configuration are covered, head straight to the appendix for the full serve.py. **For what happens inside Magpie's System One protocol when it calls a decision model, and how laya adapts to it, see the companion post** "The Magpie Decision Model Protocol: How laya Plugs into System One" (published in Chinese).

<!-- more -->

## 一、Why self-host: fast and cheap

Magpie itself supports using a general LLM as the decision model (System One) - every turn, it asks the LLM to judge the intent and score the effort, then routes and picks a reasoning level accordingly. That works, but a few problems grow more obvious over time:

- **Rate limits**: the decision model is called once per turn, so busier conversations hit the LLM's rate and concurrency caps sooner, and the judgment call becomes the bottleneck of the whole chain.
- **Token cost**: an LLM judges generatively - every call it emits a piece of judgment text (even a terse "intent: planning, effort: high"), and all of those output tokens are billed. It adds up.
- **Imprecise levels**: effort is a fine-grained ordinal classification, and LLMs are prone to "confident-sounding but wildly off" answers - when levels get cut in the wrong places, easy turns are pushed to high and hard ones get low, hurting both inference cost and quality.
- **Higher latency**: token-by-token generation puts a single judgment in the seconds range, stacked on every turn, and the accumulated delay is noticeable.

At bottom, **judgment is high-frequency, narrow-domain, and closed-ended - it should not be handed to a large model every turn**. A decision model takes this job out: one forward pass returns a judgment with confidence attached - Magpie uses it to pick a reasoning level per request (low across the board for easy turns, high only for genuinely hard ones), and escalates when confidence falls short.

| Dimension | LLM as the judge | Dedicated decision model (laya) |
| --- | --- | --- |
| Latency | token-by-token generation, seconds | one forward pass, sub-second to seconds (grows linearly with input length) |
| Cost | output tokens are billed, judgment filler included | discriminative output, local inference, output unbillable; model <=0.4B |
| Call rate | constrained by LLM rate/concurrency limits | resident locally, no rate bottleneck |
| Level judgment | ordinal classification drifts, prone to misjudgment | thresholds live in code, testable and changeable |
| Privacy | content goes to the cloud | local end to end |

Decision models generate nothing and write no reasoning chains, so a small model suffices - which is also why one can sit resident on a 4GB-RAM CPU box.

## 二、Model choice: why laya, why multilingual

Jev is a closed-source paid API; the weights are not public. Positioned as its open-weight alternative is **laya** (Apache 2.0, GitHub [nandhakishorm/laya](https://github.com/nandhakishorm/laya), official weights on HuggingFace [convaiinnovations/laya](https://huggingface.co/convaiinnovations/laya)) - discriminative, a BERT-style bidirectional encoder, non-autoregressive; the English weights are 421M parameters, the multilingual ones 322M, with 33ms per question on a T4 and about 7ms per question in a 10-question batch.

laya ships three official weights:

| Weight | Positioning | My call |
| --- | --- | --- |
| `laya` | English flagship (larger encoder, English-focused) | Chinese is not its target language and confidence drops visibly - not chosen |
| `multilingual` | mmBERT-base, 100+ languages incl. Chinese, automatic per-language routing | **the one I use** for Chinese scenarios; it also beats the English weights on benchmarks that include Chinese |
| `typed-decisions` | four workflow-specific fine-tunes (support/invoices/security/observability) | built for specific workflows, not useful for general scenarios - skipped for now |

> Heads-up: the official model card notes that the general-purpose weights (`laya` / `laya-multilingual`) ship uncalibrated confidence that runs high by default, and recommends refitting temperature on your own data. See the [convaiinnovations/laya model card](https://huggingface.co/convaiinnovations/laya). Chinese confidence is indeed systematically high - even misclassified samples often come back 0.90+. I am not an ML professional and did not dig deep; check the model card yourself.

**Load one weight, not all three.** All three resident would take 4.39GB, which this 4GB box cannot fit; loading only `multilingual`, the one that covers Chinese, takes 1.25GB resident. Multi-language routing happens inside the model automatically - no need to keep the other two weights in memory.

## 三、Deployment: from zero to working

laya is a Python library - **there is no official `laya serve` command** - so you wrap the HTTP layer yourself. Below, FastAPI exposes two endpoints:

- `POST /v1/systemone` - Magpie's native decision-model protocol, the front door of the judgment service
- `POST /v1/score` - OpenAI-style scoring, for setups that do not depend on Magpie

### 1. Install uv, create the directory

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env

sudo mkdir -p /opt/laya
sudo chown $USER:$USER /opt/laya
cd /opt/laya
```

### 2. Create a venv and install dependencies

```bash
uv venv --python 3.11
uv pip install 'laya>=0.5' fastapi 'uvicorn[standard]'
```

### 3. Write the HTTP service

serve.py wraps laya into an HTTP service with FastAPI; four things matter:

- **Two endpoints**: `/v1/systemone` (the Magpie decision-model protocol, the front door) and `/v1/score` (OpenAI-style scoring, for setups without Magpie)
- **Two layers of normalization**: `_state_text` flattens the state Magpie sends (bare string or object) into text and truncates at 400 characters - inference latency grows linearly with state length, so long inputs must be cut; `_normalize_question` passes question types through untouched (choice / score / noul) and only normalizes alias field names onto `criteria`
- **Cache and concurrency**: identical requests are served instantly from an LRU cache (TTL 300s); inference admits 2 concurrent runs to flatten queueing peaks (PyTorch forward inference is thread-safe, measured ~1.4x throughput), and queue timeouts get a dedicated 504 (distinct from 502 for inference failure)
- **Auth**: multi-key file with hot reload, checked via either `x-api-key` or `Bearer`; adding/revoking keys needs no restart

The full code lives in the **appendix** at the end and is not walked through in the body - refer to it for details. **The appendix code was generated by AI** and customized for my own deployment (e.g. 504 timeout handling, effort re-scoring calls); **it is not copy-paste ready** - cross-check it against your own scenario and laya version, and adapt as needed.


### 4. Smoke test

```bash
cd /opt/laya && .venv/bin/python -c "from laya import Agent; a=Agent(subfolder='multilingual'); print(a.predict('用户查询：我被重复扣款了',{'cat':{'type':'choice','criteria':{'billing':'账单','refund':'退款','technical':'技术'},'instructions':'判断类别'}}))"
```

(The sample message and criteria are Chinese - that is the deployment's primary language; the model handles English too.) The first run pulls a few hundred MB of weights from HuggingFace. Seeing `choice` / `probabilities` / `confidence` means it works.

### 5. Keep it running with systemd

```bash
sudo tee /etc/systemd/system/laya.service <<'EOF'
[Unit]
Description=laya Decision Model Service (System One)
After=network.target

[Service]
Type=simple
User=<your username>
Group=<your username>
WorkingDirectory=/opt/laya
ExecStartPre=/bin/sleep 3
# one warm-up inference so the first real request does not pay the 1.9s cold start
ExecStartPre=/opt/laya/.venv/bin/python -c "from laya import Agent; a=Agent(subfolder='multilingual'); a.predict('warmup',{'q':{'type':'choice','criteria':{'a':'a','b':'b'},'instructions':'pick one'}})"
ExecStart=/opt/laya/.venv/bin/python /opt/laya/serve.py
Restart=on-failure
RestartSec=10
MemoryMax=3G
StandardOutput=append:/var/log/laya.log
StandardError=append:/var/log/laya.log

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now laya
```

### 6. Open the port

```bash
sudo ufw allow 8000/tcp
```

In production, replace `allow 8000/tcp` with an IP allowlist that only admits your callers.

### 7. Auth: a multi-key file

The `api_key_auth` middleware in serve.py checks keys on `POST /v1/systemone` and `POST /v1/score`: either an `x-api-key` header or `Authorization: Bearer <key>`; mismatches get 401. `/health` stays open for probes.

Keep keys in a **file** rather than a single environment variable, so each client holds its own key and can be revoked independently:

```bash
# one "key label" per line; # starts a comment; labels only identify callers
openssl rand -hex 32            # generate a key, paste it below
printf 'generated-key magpie\n' > /opt/laya/keys
printf 'another-key myself\n' >> /opt/laya/keys
chmod 600 /opt/laya/keys
```

```bash
# adding or revoking clients never needs a restart (keys are re-read on every request)
echo "$(openssl rand -hex 32) new-client" >> /opt/laya/keys
sed -i '/revoked-key/d' /opt/laya/keys
```

### 8. Log rotation

systemd's `append:` never truncates on its own, so cap the log at 5MB with logrotate:

```bash
sudo tee /etc/logrotate.d/laya <<'EOF'
/var/log/laya.log {
    su root root
    size 5M
    rotate 1
    copytruncate
    daily
    compress
    missingok
    notifempty
}
EOF
```

`copytruncate` clears the file in place without restarting the service; `su root root` is required (`/var/log` is writable by the `root:syslog` group, and logrotate refuses "unsafe directories" otherwise). Steady-state disk use: one log <=5MB plus one compressed archive.

## 四、Testing

```bash
# on the box (include x-api-key once keys are enabled)
curl -s http://127.0.0.1:8000/health
# {"status":"ok","model":"laya-multilingual"}

# Magpie protocol (payloads kept in Chinese - the deployment is Chinese-first)
curl -s -X POST http://127.0.0.1:8000/v1/systemone \
  -H 'Content-Type: application/json' -H 'x-api-key: <key>' \
  -d '{
    "state": "消息内容：帮我设计一下数据库分库分表的方案",
    "questions": {"intent": {"type": "choice",
      "criteria": {"plan": "规划、设计，或需要深入思考的难题", "other": "其他"},
      "instructions": "判断这条消息属于哪个意图"}}
  }'
```

Response:

```json
{
  "model": "laya-multilingual",
  "answers": {"intent": {
    "type": "choice",
    "choice": "plan",
    "probabilities": {"plan": 0.9912, "other": 0.0088},
    "confidence": 0.9272,
    "answer_confidence": 0.9912,
    "action": {"act_probability": 1.0}
  }},
  "usage": {"input_tokens": 44, "output_tokens": 0, "state_tokens": 12, "state_tokens_dropped": 0}
}
```

When the request carries no `model`, the response echoes the `laya-multilingual` written by serve.py; when it does, the value is echoed back verbatim.

The OpenAI-style endpoint:

```bash
curl -s -X POST http://127.0.0.1:8000/v1/score \
  -H 'Content-Type: application/json' -H 'x-api-key: <key>' \
  -d '{
    "model": "laya-multilingual",
    "input": [{"query": "用户查询：为什么我的退款还没到账",
               "labels": ["billing", "refund", "shipping", "other"]}]
  }'
# {"object":"score.list","data":[{"scores":{"billing":0.0,"refund":1.0,"shipping":0.0,"other":0.0},"confidence":1.0,"top_label":"refund"}]}
```

For cross-machine calls, just replace `127.0.0.1` with the server's public IP.

> **Robustness note**: `/v1/systemone` deliberately skips strict Pydantic validation - in practice Magpie sends `state: {"text": "..."}` objects and `type: "noul"` questions, and a declared `state: str` would get intercepted by FastAPI with a 422 before the handler runs. Accepting any JSON and normalizing manually (`_state_text` / `_normalize_question`) is the general pattern for heterogeneous callers; malformed JSON gets an explicit 400.
>
> One more lesson learned the hard way: during normalization, **never rewrite noul / score questions into choice**. laya natively supports three question types - a score question answers with an ordinal float (`"score": 1.618`) plus `legend`, a noul question with a boolean probability (`"noul": 0.211`); once they are collapsed into a binary choice, the gateway throws errors like "answered a choice, not saying how hard the turn is". Pass question types through untouched; only normalize the candidate field names (choices/options -> criteria).

## 五、Configuring it in Magpie

Magpie's routing groups have a native concept for this: **decision models (System One)**. The difference from ordinary models - **the routing group asks it; the agent never sees it** - and the call point is `POST /v1/systemone`. That is exactly laya's protocol here; no format mapping needed.

Magpie's classifier was already a Jev-shaped job: at the start of every conversation turn it asks "which intent is this message", and rules written as `intent "..." -> some model` route on the hit. The input/output fields it reads (`state` / `questions` / `choice` / `probabilities` / `confidence`) match laya's output **exactly**.

### Three configuration steps

**1. Register laya as a System One provider**

```bash
magpie provider add laya \
  base-url="http://<LAYA_HOST>:8000" \
  api-key="<the key from serve.py>" \
  models=laya-multilingual
```

Field names follow whatever `magpie provider add` actually prompts (the Providers page in the web console works too - the "Add a System One, Jev or Workers AI provider" entry is it). After adding, confirm it is recognized as a decision model rather than an ordinary chat model:

```bash
magpie providers | grep laya
```

**2. Create a routing group containing decision models only**

Magpie has a hard restriction here - `a group is of decision models only, asked at /v1/systemone` - so it cannot share a group with ordinary models:

```bash
magpie group add laya-decisions models=laya/laya-multilingual
```

**3. Point the existing group's classifier at the decision-model group**

```bash
# using the existing smart group as an example; it previously used an ordinary model as classifier
magpie group set smart classifier=group/laya-decisions

# confidence threshold: how certain the classifier must be before the intent counts; default 0.4
magpie group set smart intent-sure=0.6

# intent rules are added as before; the judgment now comes from laya
magpie group rule add smart use=<target model> intent="规划、设计，或需要深入思考的难题"
```

Three tunables:

| Parameter | What it does | Notes |
| --- | --- | --- |
| `classifier=` | which model judges the intent | a single model, or `group/<id>` (tried in order) |
| `intent-sure=<0…1>` | how certain the classifier must be for it to count | 0 = take the closest match no matter how unsure; default 0.4 |
| `classify-prompt="<text>"` | replace the instructions sent to the classifier | only affects generative classifiers; over the System One protocol, the intent list is delivered directly as candidate labels |

**Two easy traps**

- **The reasoning level is driven by the `effort` question, not intent**: besides intent, Magpie sends an `effort` score question every turn (four levels: Little / Some / Careful / Deep). laya answers with an ordinal float, and Magpie picks a reasoning level (low / high etc.) accordingly - the "dynamic reasoning levels" from section 一. In practice, laya's score for this question clusters in a narrow middle band with almost no spread, so production cannot use the raw output; `_correct_effort` in the appendix re-scores it from the intent result plus message-text features, with the rationale in the code comments. To change level behavior, touch that score question's criteria - not the intent set.
- **The intent category table must be filled out**: the single `intent="规划、设计…"` rule above only demonstrates syntax; when the real traffic's categories are too narrow, everyday operational messages all come back `none of these` (shown as "could not judge" in the UI). The category table should cover the intents you actually see.
- **Decision-model groups must be built separately**: Magpie's hard rule - a routing group is either all decision models or all ordinary models, no mixing. For the protocol details see the companion post "The Magpie Decision Model Protocol: How laya Plugs into System One".

## 六、What's next

- Watch Chinese accuracy: if intent/effort misjudgments pile up, the scenario does not fit laya - then consider a small generative model as fallback
- Let the decision-model group run for a while and check whether the median classifier latency Magpie reports stays acceptable
- Fill out the intent category table: a `none of these` ("could not judge" in the UI) usually does not mean the model failed - it means the table is too narrow. The two traps in section 五 explain how to fill it out

## Appendix: the full serve.py

Map the host port to your own port plan; the `port=8000` in the code is just an example (mine runs on a different port):

```python
# /opt/laya/serve.py
from laya import Agent
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import JSONResponse
from starlette.concurrency import run_in_threadpool
from pydantic import BaseModel
from typing import List, Optional
import logging, os, json, time, hmac, hashlib, threading, uvicorn
from collections import OrderedDict

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("laya")

app = FastAPI(title="laya decision model service")

KEYS_PATH = os.path.join(os.path.dirname(os.path.abspath(__file__)), "keys")


def _load_keys() -> List[str]:
    """读 keys 文件，每行 'key 标签' 或 'key'，# 为注释。

    每次校验前重新读取，支持热加载（加 key / 撤销不用重启）。
    只收集 ASCII key——非 ASCII 行（如中文说明）跳过，避免 hmac.compare_digest
    比较 ASCII 与非 ASCII 字符串时抛 TypeError 导致所有请求 500。
    """
    try:
        with open(KEYS_PATH) as f:
            keys = []
            for line in f:
                line = line.strip()
                if not line or line.startswith("#"):
                    continue
                token = line.split()[0]
                if token and token.isascii():
                    keys.append(token)
            return keys
    except FileNotFoundError:
        log.warning("未找到 %s，API 密钥校验关闭", KEYS_PATH)
        return []


# ---- 结果缓存：相同 (state, questions) 重复请求直接秒回 ----
# Magpie 每轮都会重发一模一样的 kinds/levels 探测，不缓存就每次都白跑推理
_cache_lock = threading.Lock()
_cache: "OrderedDict[str, tuple]" = OrderedDict()
_CACHE_TTL = 300.0
_CACHE_MAX = 256

# 推理并发闸：PyTorch 前向推理线程安全（实测 2 线程并行 predict 无错、吞吐 ~1.4x），
# 放行 2 路并发削排队峰——magpie 侧实测 48.7% 轮次并发到达、峰值 9 路，串行锁导致
# p90 从隔离态 ~4.5s 涨到 ~9.8s 且 9.7% 轮次 15s 超时。2 路 ≈ 4 核 CPU 的承载上限，
# 再高会因核争抢让单次推理变慢，得不偿失。
_INFERENCE_PARALLEL = 2
_inference_lock = threading.BoundedSemaphore(_INFERENCE_PARALLEL)


# 排队上限，须短于 Magpie classifyTimeout(15s)：超时回 504 让网关走 fallback，不陪跑卡住的请求
_QUEUE_TIMEOUT = 12.0


def _predict_cached(state: str, questions: dict) -> dict:
    key = hashlib.sha256(
        json.dumps([state, questions], sort_keys=True).encode()
    ).hexdigest()
    now = time.time()
    with _cache_lock:
        hit = _cache.get(key)
        if hit and now - hit[0] < _CACHE_TTL:
            _cache.move_to_end(key)
            log.info("predict cache hit %s", key[:12])
            return hit[1]
    # 并发闸：2 路放行，排队 12s 拿不到就放弃
    if not _inference_lock.acquire(timeout=_QUEUE_TIMEOUT):
        raise TimeoutError("inference queue wait > %.0fs" % _QUEUE_TIMEOUT)
    try:
        t0 = time.time()
        result = agent.predict(state=state, questions=questions)
        dur = time.time() - t0
        if dur > 5.0:
            log.warning("predict slow %.1fs state_chars=%d questions=%d",
                        dur, len(state), len(questions))
        with _cache_lock:
            _cache[key] = (time.time(), result)
            _cache.move_to_end(key)
            while len(_cache) > _CACHE_MAX:
                _cache.popitem(last=False)
        return result
    finally:
        _inference_lock.release()


# 调试期打印 Magpie 发来的原始请求体，确认协议格式
@app.middleware("http")
async def log_requests(request: Request, call_next):
    body = await request.body()
    if request.method == "POST":
        log.info("%s %s body=%s", request.method, request.url.path,
                 body.decode("utf-8", "replace")[:1500])
    return await call_next(request)


# API 密钥校验：POST 业务端点必须带 key，/health 探活放开
@app.middleware("http")
async def api_key_auth(request: Request, call_next):
    if request.method == "POST" and request.url.path != "/health":
        keys = _load_keys()
        if keys:
            supplied = request.headers.get("x-api-key", "")
            if not supplied:
                authz = request.headers.get("authorization", "")
                if authz.startswith("Bearer "):
                    supplied = authz[7:]
            if not any(hmac.compare_digest(supplied, k) for k in keys):
                return JSONResponse(status_code=401,
                                    content={"detail": "invalid or missing API key"})
    return await call_next(request)


# compile=False：实测 CPU 上每条请求输入形状几乎都不同，torch.compile 反复重编译的
# 开销大于收益（中位 6.8s vs 3.1s）。保留 eager 直跑，加载也从 140s 降到 1.9s。
agent = Agent(subfolder="multilingual", compile=False)


class ScoreItem(BaseModel):
    query: str
    labels: List[str]
    instructions: Optional[str] = "判断这条内容属于哪个类别，只回答类别。"


class ScoreRequest(BaseModel):
    model: str = "laya-multilingual"
    input: List[ScoreItem]


@app.get("/health")
def health():
    return {"status": "ok", "model": "laya-multilingual"}


# state 截断上限：推理延迟随 state 长度线性增长（实测 ~7ms/字符，两题时），
# 400 字符 = 两题时 ~2.5s 上限（实测延迟随 state 线性，约 6ms/字符/题）。Magpie 的 state 把当前 message
# 放在最前，从尾部截断丢的是消息后段；意图判断主要看消息开头。
_STATE_MAX_CHARS = 400


def _state_text(state) -> str:
    """Magpie 的 state 可能是裸字符串，也可能是 {"text": "..."} / {"kinds": [...]} 等对象"""
    t = ""
    if isinstance(state, str):
        t = state
    elif isinstance(state, dict):
        for k in ("text", "content", "state", "message", "kinds"):
            v = state.get(k)
            if isinstance(v, list):
                t = chr(10).join(str(x) for x in v)
                break
            if isinstance(v, str):
                t = v
                break
        else:
            t = json.dumps(state, ensure_ascii=False, sort_keys=True)
    if len(t) > _STATE_MAX_CHARS:
        log.info("state 截断 %d -> %d 字符", len(t), _STATE_MAX_CHARS)
        t = t[:_STATE_MAX_CHARS] + "..."
    return t



def _normalize_question(q: dict) -> dict:
    """把分类器发来的题型翻译成 laya 0.5.x 认的形状。

    laya 原生支持三种题型，尽量透传、不做二次改写：
      choice -> criteria 为 dict(label->desc) 或 list(label)
      score  -> criteria 为档位描述列表，index 0 在前，不需要 scale
      noul   -> criteria 只认 true/false 两个键，且可省略

    分类器常见但 laya 不认的字段（choices/labels/options）归一到 criteria。
    """
    qtype = str(q.get("type", "choice")).lower()
    if qtype not in ("choice", "score", "noul"):
        qtype = "choice"

    # 收集候选来源，兼容分类器不同的字段命名
    raw = None
    for key in ("criteria", "choices", "labels", "options"):
        if q.get(key) is not None:
            raw = q[key]
            break

    if qtype == "score":
        # score 的 criteria 必须是档位列表；dict 形态取其值保序
        if isinstance(raw, dict) and raw:
            raw = [d if isinstance(d, str) else ("" if d is None else str(d))
                   for d in raw.values()]
        if not isinstance(raw, list) or not raw:
            raise ValueError("score 题需要 criteria 档位列表")
        out = {"type": "score",
               "criteria": [d if isinstance(d, str) else ("" if d is None else str(d))
                            for d in raw]}
    elif qtype == "noul":
        # noul 只认 true/false 两个键，其余键会让 laya 直接报错，故丢弃
        if isinstance(raw, dict) and raw:
            kept = {k: v for k, v in raw.items()
                    if str(k).lower() in ("true", "false")}
            out = {"type": "noul"}
            if kept:
                out["criteria"] = {("true" if str(k).lower() == "true" else "false"):
                                   (v if isinstance(v, str) else "")
                                   for k, v in kept.items()}
        else:
            out = {"type": "noul"}
    else:  # choice
        if isinstance(raw, dict) and raw:
            criteria = {str(k): (d if isinstance(d, str) else ("" if d is None else str(d)))
                        for k, d in raw.items()}
        elif isinstance(raw, list) and raw:
            criteria = {str(x): str(x) for x in raw}
        else:
            criteria = {"yes": "符合", "no": "不符合"}
        out = {"type": "choice", "criteria": criteria}

    out["instructions"] = q.get("instructions") or "根据上面的说明判断，只给出结论。"
    return out



# ---- effort score 纠正 ----
# laya 的 effort 模型判断失效：4 档时 P2（中间偏高档）在所有样本里恒为最高，
# 导致 raw score 挤在 1.0~2.2，round() 后几乎全落在同一档，无区分度。
# intent 分类则准确：设计/规划类能正确命中，greeting/查询类诚实返回 none of these。
# 故用 intent 结果 + 用户消息文本特征重算 effort score。
# 设计原则：档位数 N 从 Magpie 传入的 criteria 动态读取（不硬编码区间），
# 关键词针对用户消息文本（不依赖 criteria 描述），Magpie 改 criteria 不会崩。

# 强深度关键词：命中即倾向 xhigh（死锁/分布式/亿级等本身代表深度思考）
# 注意：「高并发」不在此列——单提"高并发"多为架构设计（high），需配合分布式/死锁等才到 xhigh
_EFFORT_DEEP_KW = ("分布式", "百万并发", "亿级", "千万级", "死锁",
                   "锁方案", "共识")
# 弱深度关键词：需多个命中或配合 intent 才倾向 xhigh
_EFFORT_DEEP_SOFT = ("算法", "协议", "微服务", "一致性", "高并发")
# 纯常识查询：一查即答（天气/时间/算术等），倾向 low
_EFFORT_QUERY_KW = ("天气", "几点", "等于", "几号", "几月", "星期", "查一下", "多少")
# 批量信号（边界项）：批量+操作信号时提升到 high，单独出现不提升，避免误伤机械批量操作
_EFFORT_BATCH_KW = ("批量",)
_EFFORT_HIGH_KW = ("设计", "架构", "优化", "部署", "对比", "分析", "方案",
                   "重构", "性能", "排查")
_EFFORT_MED_KW = ("修复", "bug", "改", "写", "查询", "翻译", "解释",
                  "脚本", "代码", "邮件", "sql")
_EFFORT_GREETING = ("你好", "谢谢", "在吗", "在么", "hi", "hello", "早上好", "晚上好")


def _correct_effort(state_text, raw_state, intent_answer: dict, effort_answer: dict) -> dict:
    """重算 effort score。其余字段原样保留。返回新 dict，不改原对象。"""
    if not isinstance(effort_answer, dict) or "score" not in effort_answer:
        return effort_answer

    # 承接逻辑：消息是上一轮的简短跟进（go on / 继续 / do it 等），且 state 带了
    # previous_message_reasoning，则直接沿用上一轮档位（Magpie instructions 明确要求）。
    if isinstance(raw_state, dict):
        prev_reasoning = raw_state.get("previous_message_reasoning", "")
        if prev_reasoning:
            msg = state_text or ""
            is_followup = (
                len(msg) <= 12
                or any(w in msg for w in ("继续", "go on", "do it", "yes", "好"))
            )
            if is_followup:
                # 把上一轮档位名映射回 score（low=0, medium=1, high=2, xhigh=3）
                level_idx = {"low": 0, "medium": 1, "high": 2, "xhigh": 3}.get(prev_reasoning.lower())
                if level_idx is not None:
                    probs = effort_answer.get("probabilities") or {}
                    n = len(probs) if isinstance(probs, dict) else 0
                    top = (n - 1) if n >= 2 else 3
                    out = dict(effort_answer)
                    out["score"] = round(top * level_idx / 3.0, 4)
                    return out

    # 档位数 N：优先从 probabilities 键数推断（laya 只回 legend 不回 criteria）
    probs = effort_answer.get("probabilities") or {}
    n = len(probs) if isinstance(probs, dict) else 0
    if n < 2:
        crit = effort_answer.get("criteria")
        if isinstance(crit, list):
            n = len(crit)
    if n < 2:
        return effort_answer

    top = n - 1
    int_choice = (intent_answer or {}).get("choice", "") if isinstance(intent_answer, dict) else ""
    int_clear = bool(int_choice) and int_choice != "none of these"
    msg = state_text or ""
    msg_len = len(msg)

    deep_hits = sum(1 for k in _EFFORT_DEEP_KW if k in msg)
    deep_soft_hits = sum(1 for k in _EFFORT_DEEP_SOFT if k in msg)
    high_hits = sum(1 for k in _EFFORT_HIGH_KW if k in msg)
    med_hits = sum(1 for k in _EFFORT_MED_KW if k in msg.lower())
    query_hits = sum(1 for k in _EFFORT_QUERY_KW if k in msg)
    batch_hits = sum(1 for k in _EFFORT_BATCH_KW if k in msg)
    greeting = any(g in msg for g in _EFFORT_GREETING)

    if greeting or (msg_len <= 6 and not int_clear and deep_hits == 0):
        score = top * 0.12
    elif (query_hits >= 1 and not deep_hits and not int_clear
          and not any(w in msg for w in ("排查", "诊断", "调优", "调试"))):
        # 纯常识查询（天气/时间/算术等）：一查即答，倾向 low
        # 排除深度词与明确意图，避免误压低档设计/排查类消息
        score = top * 0.15
    elif deep_hits >= 1:
        # 强深度关键词命中即倾向 xhigh（死锁/分布式/亿级等本身代表深度思考）
        score = top * 0.88
    elif deep_soft_hits >= 2 or (deep_soft_hits >= 1 and int_clear and msg_len > 18):
        score = top * 0.88
    elif deep_soft_hits >= 1:
        score = top * 0.70
    elif int_clear:
        score = top * 0.68
    elif high_hits >= 1:
        score = top * 0.55
    elif batch_hits >= 1 and (med_hits >= 1 or high_hits >= 1):
        # 批量信号（边界项）：批量+操作信号提升到 high；单独"批量"不提升
        score = top * 0.55
    elif med_hits >= 1:
        score = top * 0.38
    else:
        score = top * 0.30

    out = dict(effort_answer)
    out["score"] = round(score, 4)
    return out


# Magpie 侧 jevSure=0.4 的意图把握闸（decide.go sureOf）：把握 = top 概率相对
# 均匀分布的归一化余量，取值 0（全均匀=瞎猜）到 1（铁定一个）。低于 0.4 的意图
# 会被 Magpie 的 intentOf 作废（效果等同 none of these）。这里把"把握不足的具体
# 类别"改写为 none of these，改写集合严格等于 Magpie 本就作废的集合，路由不变，
# 日志语义更诚实。阈值用与 Magpie sureOf 一致的标度，不误杀本该有效的意图。
def _correct_intent(intent_answer) -> dict:
    """把握不足的具体意图改写为 none of these。返回新 dict，不改原对象。"""
    if not isinstance(intent_answer, dict):
        return intent_answer
    choice = intent_answer.get("choice", "")
    if choice == "none of these" or not choice:
        return intent_answer

    probs = {k: v for k, v in (intent_answer.get("probabilities") or {}).items()
             if isinstance(v, (int, float))}
    n = len(probs)
    if n >= 2:
        top = max(probs.values())
        even = 1.0 / n
        # 与 Magpie sureOf 完全一致：top 相对均匀分布的归一化余量
        sure = (top - even) / (1.0 - even)
    else:
        # 概率不齐时 Magpie 退回读 confidence 字段判把握
        sure = intent_answer.get("confidence", 0) or 0

    if sure < 0.4:
        out = dict(intent_answer)
        out["choice"] = "none of these"
        return out
    return intent_answer


# async 端点：事件循环不阻塞；推理丢线程池，缓存命中直接秒回不占线程
@app.post("/v1/systemone")
async def systemone(request: Request):
    """接收任意 JSON，手动归一化。

    Magpie 实测会发 state 对象（text/kinds 等形状）和 type="noul" 题型，
    这两个都是 laya 0.5.x 不认的形状，所以不声明 Pydantic 模型强校验。
    """
    try:
        raw = await request.json()
    except Exception:
        raise HTTPException(status_code=400, detail="invalid JSON body")
    state = _state_text(raw.get("state", ""))
    questions_raw = raw.get("questions") or {}

    questions = {
        qid: _normalize_question(q or {})
        for qid, q in questions_raw.items()
    }

    try:
        result = await run_in_threadpool(_predict_cached, state, questions)
    except TimeoutError:
        log.warning("inference 排队超时，回 504")
        raise HTTPException(status_code=504, detail="laya inference queue timeout")
    except Exception as e:
        log.exception("predict 失败")
        raise HTTPException(status_code=502, detail=f"laya predict failed: {e}")

    # 回填 Magpie 期望的形状，保留 laya 的 answers 结构
    answers = result.get("answers", {})
    intent_ans = answers.get("intent")
    # LAYA_DISABLE_CORRECT=1 时跳过规则纠正，用于对比纯微调模型与规则方案
    # 顺序：先 effort 纠正（读原始 intent 判 int_clear），再 intent 纠正（只改
    # 返回给 Magpie 的 intent 引用），两者互不干扰
    if os.environ.get("LAYA_DISABLE_CORRECT") != "1":
        if "effort" in answers:
            answers["effort"] = _correct_effort(state, raw.get("state", ""), intent_ans, answers.get("effort", {}))
        if "intent" in answers:
            answers["intent"] = _correct_intent(intent_ans)
    return {
        "model": raw.get("model") or "laya-multilingual",
        "answers": answers,
        "usage": result.get("usage", {}),
    }


@app.post("/v1/score")
async def score(req: ScoreRequest):
    """OpenAI 风格 scoring（独立用途，不依赖 Magpie）"""
    results = []
    for item in req.input:
        questions = {"score": {
            "type": "choice",
            "criteria": {lab: lab for lab in item.labels},
            "instructions": item.instructions,
        }}
        try:
            r = await run_in_threadpool(_predict_cached, item.query, questions)
        except TimeoutError:
            log.warning("inference 排队超时，回 504")
            raise HTTPException(status_code=504, detail="laya inference queue timeout")
        except Exception as e:
            log.exception("predict 失败")
            raise HTTPException(status_code=502, detail=f"laya predict failed: {e}")
        ans = r.get("answers", {}).get("score", {})
        results.append({
            "scores": ans.get("probabilities", {}),
            "confidence": ans.get("confidence"),
            "top_label": ans.get("choice"),
        })
    return {"object": "score.list", "data": results}


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

> The code above was generated by AI and customized for my own deployment (e.g. 504 timeout handling, effort re-scoring calls). Adapt it to your own scenario and laya version **as needed** - no need to copy it blindly. The rationale and implementation details of the effort re-scoring (`_correct_effort`) and the intent confidence gate (`_correct_intent`) live in the code comments.
