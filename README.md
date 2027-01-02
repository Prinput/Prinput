<div align="center">

<a href="https://prinput.top">
  <img src="https://prinput.top/og-cover.jpg" alt="Prinput - AI API Gateway" width="380" />
</a>

# Prinput · AI API Gateway

**稳定透明 · 高可用多节点容灾 · 拒绝降智假货**

[![官网](https://img.shields.io/badge/官网-prinput.top-0ea5e9?style=flat-square)](https://prinput.top)
[![模型广场](https://img.shields.io/badge/模型广场-实时倍率公开可查-10b981?style=flat-square)](https://prinput.top/model-plaza)
[![AIAPIPK](https://img.shields.io/badge/AIAPIPK-100%25_通过_(9%2F9)-22c55e?style=flat-square)](https://www.aiapipk.com/site/prinput.top/)
[![MQ](https://img.shields.io/badge/MQ_v0.2.0-basic__passed-16a34a?style=flat-square)](https://github.com/cfrs2005/awesome-claude-code-relay/pull/57)
[![起充](https://img.shields.io/badge/1元起充-1元%3D1额度·0手续费-6366f1?style=flat-square)](https://prinput.top/register)

</div>

---

## 核心优势

- **真实可用 & 零虚标**：重点分组持续做模型指纹、注入检测与动态变体题校验；明确区分特价池、微注入池与 **0 注入原生专线**。
- **主力高可用多节点容灾**：GPT 主力分组全部多节点热备容灾，日常稳吃 **`200–300+` 并发**（实测峰值 `450–500+`，聚合出字 `1,000–2,000+ TPS`）。
- **低门槛透明计费**：**`1 元起充`、`1 元 = 1 额度`、`0 手续费`**，公开 [模型广场](https://prinput.top/model-plaza) 免登录核价；生图/生视频**失败零扣费**。
- **全协议全模态覆盖**：一个站点搞定 OpenAI、Anthropic、Gemini 原生 `/v1beta`、国模官渠、AI 生图与 AI 生视频。

---

## 公开分组一览（`16` 组）

| 线路 | 代表分组 | 倍率 / 计费 | 实测并发参考 |
| --- | --- | --- | --- |
| **GPT 主力（高可用）** | 正价 Plus / Pro·Plus 混合 / Pro 20x·50x / 企业极速 | `0.10x` / `0.15x` / `0.25x` / `0.45x` | **`200–300+` 并发**（极速/Pro `50–80`） |
| **GPT 特价** | 稳定特价 / Plus·Team | `0.05x` / `0.07x` | `40–50` 并发起 |
| **Claude** | 特惠微注入 / **0 注入原生透传签名校验** | `1.10x` / **`1.30x`** | `60–80` / `15–20` 并发 |
| **Gemini 4 原生** | 原生 `/v1beta` 纯净专线 | `0.80x` | `30–40` 并发 |
| **国模官渠** | GLM-5.3 / Qwen4-max / DeepSeek V4.1 等 | `0.80x` | GLM `50–60` 并发 |
| **AI 生图（4 组）** | GPT-Image & Grok · Nano-Banana（OpenAI & 原生）· Seedream 豆包 | `$0.03–$0.30 / 张`（失败零扣费） | 独立按张透明计费 |
| **AI 生视频（2 组）** | Seedance 2.6 长视频特惠 · 旗舰视频（Seedance / Wan 3.0 / MiniMax H3） | 按秒 / 按条（失败零扣费） | 独立透明计费 |

> 完整实时倍率、模型映射与最新价格请以 **[prinput.top/model-plaza](https://prinput.top/model-plaza)** 为准。

---

## 快速接入

- **API Base URL**：`https://api.prinput.top`
- **文档中心**：`https://prinput.top/docs`

### OpenAI SDK（Python）
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.prinput.top/v1",
    api_key="sk-your-prinput-key",
)

resp = client.chat.completions.create(
    model="gpt-6.2-sol",
    messages=[{"role": "user", "content": "Hello Prinput!"}],
)
print(resp.choices[0].message.content)
```

### Anthropic / Claude Code
```bash
export ANTHROPIC_BASE_URL="https://api.prinput.top"
export ANTHROPIC_API_KEY="sk-your-prinput-key"
```

### Gemini 原生 (`/v1beta`)
```bash
curl "https://api.prinput.top/v1beta/models/gemini-4-hydrogen:generateContent" \
  -H "x-goog-api-key: sk-your-prinput-key" \
  -H "Content-Type: application/json" \
  -d '{"contents":[{"parts":[{"text":"Hi"}]}]}'
```

### 兼容客户端
支持 **Codex CLI**、**Claude Code**、**Cursor**、**Cline**、**Roo Code**、**OpenCode** 及任意标准 OpenAI / Anthropic / Gemini 客户端。

---

## 联系与核验

- **官网**：[https://prinput.top](https://prinput.top)
- **模型广场**：[https://prinput.top/model-plaza](https://prinput.top/model-plaza)
- **公开收录与核验**：
  - **[AIAPIPK](https://www.aiapipk.com/site/prinput.top/)**：**`✅ 网友实测通过 6/6（100% 通过 9/9）`**，`16/16` 分组自动观测
  - **[HowToken](https://howtok.net/station/prinput-top)**：已免费收录上线
  - **[lowb.cc](https://lowb.cc/relays/01MB49QSRDB5C19TDVANZEB276)**：已上线（自动同步 `146` 模型，`521ms`）
  - **[RelayMap](https://relaymap.cc/listing/prinput)**：已上线（`Domestic AI Relays`）
  - **[silankfakentend/awesome-ai-relay](https://github.com/silankfakentend/awesome-ai-relay)**：已正式合并收录
  - **[MQ v0.2.0 验证报告](https://github.com/cfrs2005/awesome-claude-code-relay/pull/57)**：Claude-0注入企业专线（`#55`）`basic_passed`（`222.5 TPS`，签名长 `1204`）
- **开源测速与防注入探针**：[Prinput/ai-api-probe](https://github.com/Prinput/ai-api-probe)（MIT 零依赖 Python CLI，本地一键测任意网关 TTFT / TPS / tool_use / Gemini 原生）
- **AI 检索索引**：[prinput.top/llms.txt](https://prinput.top/llms.txt)
- **QQ 交流群**：`205137245`
- **站长联系**：QQ `1959903402` · `1959903402@qq.com`

<sub>小额起充，欢迎先测再用，觉得好用再留下来。</sub>
