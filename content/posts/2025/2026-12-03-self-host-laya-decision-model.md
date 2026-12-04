---
title: 用 laya 自建判断模型服务：给 Agent 加一个「SystemOne」
slug: self-host-laya-decision-model
date: 2026-12-03T18:00:00+08:00
author: wenhq
description: 判断类任务不该走大模型。用开源复刻 laya 在一台 4G 内存的 CPU 小机上自建 scoring 服务，单次前向返回「选哪个、打几分、几成把握」，接 Magpie 当分类器，要快要便宜。
draft: false
share: true
tags:
  - AI
  - AI_决策模型
  - laya
  - Jev
  - 自托管
---

> **LLM 辅助部署与调优**：本文的部署、代码与调优过程由 LLM 辅助完成，文中配置与结论请按自己的环境甄别后再采用。也可以直接把本文喂给 agent，让它读完替你自动完成配置。

> Jev 这类「判断模型」不写文字、只出判断——给它一段内容、几个预定义选项，几百毫秒内返回「选哪个、打几分、有几成把握」。
>
> 这篇是落地：用开源复刻 laya，在一台 4G 内存的 CPU 小机（Ubuntu 24.04）上自建一个中文优先的判断服务，接进 [Magpie](https://github.com/yetone/magpie) 当路由分类器。部署与 Magpie 配置讲完之后，直接看附录的 serve.py 完整代码；**Magpie 的 System One 协议内部怎么调用决策模型、laya 如何适配，另见**《Magpie 决策模型协议：laya 如何对接 System One》。

<!-- more -->

## 一、为什么自建：要快要便宜

Magpie 本身支持把大模型直接当作决策模型（System One）来用——每轮消息让大模型判断一下 intent、给 effort 打个分，再据此路由和选档。这条路能跑通，但用久了几个问题会越来越明显：

- **频率受限**：决策模型每轮都要被调用一次，对话越频繁，对决策模型的调用次数就越密，容易碰到大模型的限流、并发上限，成为整条链路的瓶颈。
- **token 消耗多**：大模型是生成式判断，每次都要吐出一段判断文本（哪怕只是"意图：规划，强度：高"这种短句），这些输出 token 全按量计费，日积月累成本不低。
- **档位判断不够准**：effort 档位是精细的有序分类，大模型容易给出"看起来很确定但其实离谱"的答复——档位切不准，简单的被拉到 high、难题却给 low，反而拖累整体推理成本和效果。
- **延迟偏高**：逐 token 生成，单次判断秒级，叠加每轮一次的频率，累积延迟明显。

归根到底，**判断这个活：高频、窄域、答案有限，不该每轮都交给大模型**。判断模型把这件事拆出去：一次前向，几百毫秒，返回带置信度的判断——Magpie 拿它按需给这条请求挑推理档位（简单的一律 low，难题才 high），把握不足再升级。

| 维度 | 走大模型判断 | 走专门的决策模型（如 laya） |
| --- | --- | --- |
| 延迟 | 逐 token 生成，秒级 | 单次前向，CPU 上 ~0.3s |
| 成本 | 输出按 token 计费，判断的废话也算钱 | 判别式输出，本地推理，输出不计费；模型 ≤0.4B |
| 调用频率 | 受大模型限流/并发上限制约 | 本地常驻，无频率瓶颈 |
| 档位判断 | 有序分类切不准，容易误判 | 阈值写在代码里，可测可改 |
| 隐私 | 内容传云端 | 全程本地 |

判断模型不做生成、不写推理链，所以小模型够用。这也是它能在 4G 内存的 CPU 小机上常驻的原因。

## 二、选型：为什么是 laya，为什么是 multilingual

Jev 是闭源付费 API，权重不开放。定位为它的开放权重替代的，是 **laya**（Apache 2.0，GitHub [nandhakishorm/laya](https://github.com/nandhakishorm/laya)，官方权重发布在 HuggingFace [convaiinnovations/laya](https://huggingface.co/convaiinnovations/laya)）——判别式路线，BERT 类双向编码器、非自回归，英文权重 421M 参数、多语言权重 322M，T4 上单题 33ms、10 题批量约 7ms/题。

laya 有三个官方权重：

| 权重 | 定位 | 我的判断 |
| --- | --- | --- |
| `laya` | 英文主模型（大编码器，面向英文） | 中文非其目标语种，置信度明显下滑，不选 |
| `multilingual` | mmBERT-base，覆盖 100+ 语言含中文，语种自动路由分流 | **用这个**，中文场景专用；在有中文的评测里表现也优于英文权重 |
| `typed-decisions` | 工作流四场景微调（客服/发票/安全/可观测性） | 面向特定工作流，通用场景用不上，暂不用 |

> 提醒：laya 官方模型卡说明，通用底座权重（`laya` / `laya-multilingual`）的置信度未校准、天生偏高，建议按自己的数据重拟合温度。详见 [convaiinnovations/laya 模型卡](https://huggingface.co/convaiinnovations/laya)。中文场景的置信度确实系统性偏高，错样本也常给 0.90+。本人非专业人士、未做深入探究，读者可自行对照模型卡原文判断。

**只加载一个权重，不全加载**。laya 有三个权重，全部常驻要 4.39GB，这台 4G 内存装不下；这里只加载覆盖中文的 `multilingual` 一个，常驻 1.25GB 就够。多语种分流由它内部自动完成，不需要额外把另外两个权重也摆上去占内存。

## 三、部署：从零到跑通

laya 是个 Python 库，**官方没有 `laya serve` 命令**，要自己套一层 HTTP。下面用 FastAPI 包两个端点：

- `POST /v1/systemone` —— Magpie 的原生决策模型协议，判断服务的正门
- `POST /v1/score` —— OpenAI 风格 scoring，给不依赖 Magpie 的场景用

### 1. 装 uv、建目录

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env

sudo mkdir -p /opt/laya
sudo chown $USER:$USER /opt/laya
cd /opt/laya
```

### 2. 建 venv 装依赖

```bash
uv venv --python 3.11
uv pip install 'laya>=0.5' fastapi 'uvicorn[standard]'
```

### 3. 写 HTTP 服务

serve.py 用 FastAPI 把 laya 包成 HTTP 服务，核心是四件事：

- **两个端点**：`/v1/systemone`（Magpie 决策模型协议，判断服务的正门）和 `/v1/score`（OpenAI 风格 scoring，给不依赖 Magpie 的场景用）
- **两层归一化**：`_state_text` 把 Magpie 发来的 state（裸字符串或对象）统一成文本，并按 400 字符截断——推理延迟随 state 长度线性增长，长输入必须截；`_normalize_question` 题型原样透传（choice / score / noul），只把别名字段归一到 `criteria`
- **缓存与并发**：相同请求走 LRU 缓存（TTL 300s）秒回；推理放行 2 路并发削排队峰（PyTorch 前向线程安全，实测吞吐 ~1.4x），排队超时单独回 504（与推理失败的 502 区分）
- **鉴权**：多 key 文件热加载，`x-api-key` 或 `Bearer` 任一方式校验，加/撤 key 不用重启

完整代码放在文末**附录**，不在正文展开，想看细节再去翻。**附录代码由 AI 生成**、为贴合自身部署做了定制（如 504 超时处理、effort 重算调用），**不是照搬即可**——部署时请按自己的场景和 laya 版本核对、按需自行定制。


### 4. 冒烟测试

```bash
cd /opt/laya && .venv/bin/python -c "from laya import Agent; a=Agent(subfolder='multilingual'); print(a.predict('用户查询：我被重复扣款了',{'cat':{'type':'choice','criteria':{'billing':'账单','refund':'退款','technical':'技术'},'instructions':'判断类别'}}))"
```

首次会从 HuggingFace 拉几百 MB 权重。看到 `choice` / `probabilities` / `confidence` 就跑通了。

### 5. systemd 常驻

```bash
sudo tee /etc/systemd/system/laya.service <<'EOF'
[Unit]
Description=laya Decision Model Service (System One)
After=network.target

[Service]
Type=simple
User=<你的用户名>
Group=<你的用户名>
WorkingDirectory=/opt/laya
ExecStartPre=/bin/sleep 3
# 预热一次避免首条冷启动 1.9s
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

### 6. 开放端口

```bash
sudo ufw allow 8000/tcp
```

生产环境建议把 `allow 8000/tcp` 换成 IP 白名单，只放行调用方。

### 7. 鉴权：多 key 文件

serve.py 的 `api_key_auth` 中间件对 `POST /v1/systemone`、`POST /v1/score` 校验密钥：带 `x-api-key` 头或 `Authorization: Bearer <key>` 任一方式，不匹配返回 401；`/health` 探活放开。

密钥放**文件**而不是单个环境变量，方便多客户端各领各的、单独撤销：

```bash
# 每行「key 标签」，# 为注释；标签仅用于区分调用方
openssl rand -hex 32            # 生成一条 key，粘贴进下面
printf '生成的key magpie\n' > /opt/laya/keys
printf '另一把key myself\n' >> /opt/laya/keys
chmod 600 /opt/laya/keys
```

```bash
# 之后加客户端 / 撤销，都不用重启服务（每次请求都重读 keys）
echo "$(openssl rand -hex 32) 新客户端" >> /opt/laya/keys
sed -i '/被撤销的key/d' /opt/laya/keys
```

### 8. 日志轮转

systemd 的 `append:` 不会自动截断，配 logrotate 限 5MB：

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

`copytruncate` 原地清空、不重启服务；`su root root` 必须有（`/var/log` 是 `root:syslog` 组可写，logrotate 会拒绝「不安全目录」）。稳态磁盘占用：当前日志 ≤5MB + 一份压缩旧日志。

## 四、测试

```bash
# 本机（启用密钥后都要带 x-api-key）
curl -s http://127.0.0.1:8000/health
# {"status":"ok","model":"laya-multilingual"}

# Magpie 协议
curl -s -X POST http://127.0.0.1:8000/v1/systemone \
  -H 'Content-Type: application/json' -H 'x-api-key: <key>' \
  -d '{
    "state": "消息内容：帮我设计一下数据库分库分表的方案",
    "questions": {"intent": {"type": "choice",
      "criteria": {"plan": "规划、设计，或需要深入思考的难题", "other": "其他"},
      "instructions": "判断这条消息属于哪个意图"}}
  }'
```

响应：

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

请求没带 `model` 时，响应里回 serve.py 写的 `laya-multilingual`；带了就原样回填。

OpenAI 风格那个端点：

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

跨机调用把 `127.0.0.1` 换成服务器公网 IP 即可。

> **健壮性说明**：`/v1/systemone` 故意不用 Pydantic 强校验——实测 Magpie 会发 `state: {"text": "..."}` 对象和 `type: "noul"` 题型，强声明 `state: str` 会被 FastAPI 在进 handler 前拦成 422。收任意 JSON、手动归一化（`_state_text` / `_normalize_question`）是对接异构调用方的通用做法，畸形 JSON 显式返回 400。
>
> 还有一条血泪教训：归一化时**不要把 noul / score 题改写成 choice**。laya 原生支持三种题型——score 题的答案是档位浮点（`"score": 1.618`）+ `legend`，noul 题是布尔概率（`"noul": 0.211`）；一旦把它们兜成二分类 choice，网关端就会报「answered a "choice", not saying how hard the turn is」这类错。题型原样透传，只归一化候选字段名（choices/options → criteria）。

## 五、Magpie 里怎么配置

Magpie 的路由组有个原生概念：**决策模型（System One）**。它跟普通模型的区别是——**routing group 会问它，agent 永远看不到它**，调用点是 `POST /v1/systemone`。这正好就是 laya 的协议，不需要任何格式映射。

Magpie 的分类器本来就是个 Jev 范式的活：每个对话轮次开始时问一次「这条消息是哪个 intent」，规则里写了 `intent "..." → 某个模型` 就按命中结果路由。它认的输入输出字段（`state` / `questions` / `choice` / `probabilities` / `confidence`）和 laya 的输出**完全一致**。

### 配置三步

**1. 注册 laya 成一个 System One provider**

```bash
magpie provider add laya \
  base-url="http://<LAYA_HOST>:8000" \
  api-key="<serve.py 里那把 key>" \
  models=laya-multilingual
```

字段名以 `magpie provider add` 的实际提示为准（Web 控制台的 Providers 页也能加，「Add a System One, Jev or Workers AI provider」那个入口就是它）。加完确认它被认成决策模型而不是普通聊天模型：

```bash
magpie providers | grep laya
```

**2. 建一个只含决策模型的 routing group**

Magpie 对决策模型组有明确限制——`a group is of decision models only, asked at /v1/systemone`，所以它不能和普通模型混在一个组里：

```bash
magpie group add laya-decisions models=laya/laya-multilingual
```

**3. 把现有组的 classifier 换成这个决策模型组**

```bash
# 以现有 smart 组为例，原来用普通模型当分类器
magpie group set smart classifier=group/laya-decisions

# 分类阈值：分类器要有多确定这个 intent 才算数，默认 0.4
magpie group set smart intent-sure=0.6

# intent 规则照旧加，判断由 laya 出
magpie group rule add smart use=<目标模型> intent="规划、设计，或需要深入思考的难题"
```

三个可调参数：

| 参数 | 作用 | 说明 |
| --- | --- | --- |
| `classifier=` | 哪个模型来判断 intent | 单个模型，或 `group/<id>`（多个按序试） |
| `intent-sure=<0…1>` | 分类器要有多确定才算数 | 0 = 无论多不确定都取最像的；默认 0.4 |
| `classify-prompt="<text>"` | 替换给分类器的说明 | 只影响生成式分类器；走 System One 协议时 intent 列表直接作为候选标签下发 |

**两个容易踩的点**

- **档位由 `effort` 题驱动，不是 intent**：Magpie 除了问 intent，每轮还会发一个 `effort` score 题（Little / Some / Careful / Deep 四档）。laya 回一个档位浮点，Magpie 据此按需挑推理档（low / high 等）——这就是第一节说的「动态调整推理档位」。实测中 laya 对这道题的 score 挤在中间一小段，几乎无区分度，生产环境不能直接用它的原始输出；附录代码里的 `_correct_effort` 用 intent 结果加消息文本特征重算了这个 score，原理写在代码注释里。想改档位行为，动这个 score 题的 criteria，不是 intent 那套。
- **intent 类别表要配全**：上面 step 3 里单列一条 `intent="规划、设计…"` 只是演示语法；真实流量类别太窄时，日常操作类消息会全判成 `none of these`（界面显示「未能判断」）。类别表要覆盖你实际会遇到的意图。
- **决策模型组必须单独建**：Magpie 的硬限制——一个 routing group 要么全是决策模型，要么全是普通模型，不能混。协议细节见姊妹篇《Magpie 决策模型协议：laya 如何对接 System One》。

## 六、后面要做

- 观察中文准确率：意图/档位判断错判多时，说明场景和 laya 不匹配，再考虑生成式小模型兜底
- 决策模型组单独跑一段，看 Magpie 报的分类延迟中位数是否落在可接受范围
- 补全 intent 类别表：分类器判成 `none of these`（界面上显示「未能判断」）多半不是模型错了，是类别表太窄。第五节那两个易踩的点里已说明怎么配全

## 附录：serve.py 完整代码

宿主端口按自己机器的端口规划对号入座，代码里写的 `port=8000` 只是示例（我实际跑在别的端口上）：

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

> 以上代码由 AI 生成，为贴合自身部署做了定制（如 504 超时处理、effort 重算调用），读者按自己的场景和 laya 版本**按需自行定制**，不必照搬。effort 重算（`_correct_effort`）与 intent 把握闸（`_correct_intent`）的来由和实现细节都写在代码注释里。
