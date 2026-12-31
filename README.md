# LLM & Multimodal API Pricing Dataset

[![Source](https://img.shields.io/badge/Live%20Leaderboard-llmprice.site%2Fen-2e67ff)](https://www.llmprice.site/en)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)

[简体中文说明](./README.zh-CN.md) · [Interactive Comparison (https://www.llmprice.site/en)](https://www.llmprice.site/en) · [Methodology](https://www.llmprice.site/en/methodology)

Daily open dataset of **LLM (text), image, and video API pricing** across official vendors, cloud hosts, and third-party relay providers, exported from **[LLMPrice — AI Inference Market](https://www.llmprice.site/en)**.

- **Latest quote date**: `2027-01-01`
- **Models in snapshot**: `75`
- **USD/CNY reference rate: `6.6988` (published `2026-12-31T01:15:00Z`).**
- **Machine-readable files**: [`data/prices.json`](./data/prices.json) · [`data/prices.csv`](./data/prices.csv)

## Why this dataset is different

1. **Exact provider rules**: Tiered pricing, peak/off-peak windows, caching, and batch discounts are evaluated per provider instead of flattened into a single average.
2. **Official vs. relay transparency**: Official vendor/cloud channels are separated from third-party relays. Relay top-up conversion estimates are explicitly tagged `(est.)`.
3. **No hidden unknowns**: Missing or conflicting prices are never silently coerced to `$0`.
4. **Multimodal coverage**: Tracks text LLMs plus image and video generation APIs (Sora, Veo, Kling, Seedance, GPT Image, etc.).

## Top Text LLM API Pricing (per 1M Tokens)

Reference workload: `10,000 input + 1,000 output tokens` (peak/list price). For custom workloads, cache hit rates, and full channel breakdowns, use the [interactive comparison tool](https://www.llmprice.site/en).

| Model | Best Official (In / Out per 1M) | Lowest Comparable (In / Out per 1M) | Channels | Live Quotes |
| --- | --- | --- | ---: | --- |
| Claude Fable 5.2 | $8 / $40 | ¥0.19 (est.) / ¥0.96 (est.) | 61 | [Compare](https://www.llmprice.site/en/models/model-quote-claude-fable-5-2-ffe9eded024c) |
| Claude Opus 5 | $5 / $25 | ¥0.13 (est.) / ¥0.65 (est.) | 61 | [Compare](https://www.llmprice.site/en/models/model-quote-claude-opus-5-4879074d1ddf) |
| GPT-6 Astra | $10 / $50 | ¥0.07 (est.) / ¥0.35 (est.) | 121 | [Compare](https://www.llmprice.site/en/models/model-quote-gpt-6-astra-4620d53d3694) |
| GPT-6.1 Sol | $2 / $10 | ¥0.01 (est.) / ¥0.07 (est.) | 111 | [Compare](https://www.llmprice.site/en/models/model-quote-gpt-6-1-sol-9859f225e75f) |
| GPT-6 Luna | $0.1 / $0.5 | ¥0.005 / ¥0.005 | 92 | [Compare](https://www.llmprice.site/en/models/model-quote-gpt-6-luna-274adc88c342) |
| Claude Sonnet 5.5 | $2 / $10 | ¥0.06 (est.) / ¥0.3 (est.) | 63 | [Compare](https://www.llmprice.site/en/models/model-quote-claude-sonnet-5-5-87d5a61c63c7) |
| Claude Opus 5.5 | $4 / $20 | ¥0.1 (est.) / ¥0.52 (est.) | 64 | [Compare](https://www.llmprice.site/en/models/model-quote-claude-opus-5-5-52e1850acdda) |
| Claude Haiku 5.5 | $0.1 / $0.5 | ¥0.01 / ¥0.03 | 61 | [Compare](https://www.llmprice.site/en/models/model-quote-claude-haiku-5-5-97040f8ec1d0) |
| Gemini 4 Carbon | — | ¥0.08 (est.) / ¥0.4 (est.) | 99 | [Compare](https://www.llmprice.site/en/models/model-quote-gemini-4-carbon-fd340c10a676) |
| Gemini 4 Argon | $2 / $10 | ¥0.08 (est.) / ¥0.4 (est.) | 85 | [Compare](https://www.llmprice.site/en/models/model-quote-gemini-4-argon-cccda73bc7f5) |
| Gemini 3.8 Flash | $0.75 / $3.75 | ¥0.06 / ¥0.28 | 115 | [Compare](https://www.llmprice.site/en/models/model-quote-gemini-3-8-flash-27eb418f2f06) |
| Gemini 3.1 Pro | $2 / $12 | ¥0.08 (est.) / ¥0.48 (est.) | 60 | [Compare](https://www.llmprice.site/en/models/model-quote-gemini-3-1-pro-10ccaac64160) |
| Grok 4.7 | $2 / $6 | ¥0.01 (est.) / ¥0.02 (est.) | 98 | [Compare](https://www.llmprice.site/en/models/model-quote-grok-4-7-c6643f05d2ef) |
| DeepSeek V4 Pro | $0.66 / $1.98 | ¥0.01 (est.) / ¥0.02 (est.) | 61 | [Compare](https://www.llmprice.site/en/models/model-quote-deepseek-v4-pro-9d7c36fd7553) |
| DeepSeek V4.1 Flash | — | ¥0.01 (est.) / ¥0.03 (est.) | 61 | [Compare](https://www.llmprice.site/en/models/model-quote-deepseek-v4-1-flash-3ce75099922c) |

## Top Image Generation API Pricing

Reference workload: `1 generated image`.

| Model | Best Official (per image) | Lowest Comparable (per image) | Channels | Live Quotes |
| --- | --- | --- | ---: | --- |
| GPT Image 2 | — | ¥0.030000 | 13 | [Compare](https://www.llmprice.site/en/models/model-quote-gpt-image-2-image-a2ab615e378e) |
| Nano Banana Pro | $0.134000 | $0.050000 | 4 | [Compare](https://www.llmprice.site/en/models/model-quote-nano-banana-pro-image-de1b2d0e48f8) |
| Nano Banana 2 | $0.067000 | $0.040000 | 4 | [Compare](https://www.llmprice.site/en/models/model-quote-nano-banana-2-image-365a30ed0734) |
| doubao-seedream-5-0-260128 | — | ¥0.030000 | 4 | [Compare](https://www.llmprice.site/en/models/model-quote-doubao-seedream-5-0-260128-image-fefdcf24ebb1) |
| gemini-nano-banana-2.1 | — | ¥0.009502 | 30 | [Compare](https://www.llmprice.site/en/models/model-auto-7910db247d41d444a9a8) |
| aigc-image-kling-3.0 | — | ¥0.308100 | 1 | [Compare](https://www.llmprice.site/en/models/model-quote-aigc-image-kling-3-0-image-396ecdadf8b0) |
| AnyShoot ReplaceImage | — | ¥0.906300 | 1 | [Compare](https://www.llmprice.site/en/models/model-quote-anyshoot-replaceimage-image-8a9a40fd6761) |
| AnyShoot ReplaceImage V3 | — | ¥0.906300 | 1 | [Compare](https://www.llmprice.site/en/models/model-quote-anyshoot-replaceimage-v3-image-07b0405776e2) |
| baidubce-irag-1.0 | — | ¥0.362500 | 1 | [Compare](https://www.llmprice.site/en/models/model-quote-baidubce-irag-1-0-image-7df9a286e7fa) |
| cogview-4-250304 | — | ¥0.072500 | 1 | [Compare](https://www.llmprice.site/en/models/model-quote-cogview-4-250304-image-1c25f7c6bb40) |

## Top Video Generation API Pricing

Reference workload: `5s, 720p, 24fps, 16:9, text-to-video, silent`.

| Model | Best Official (per 5s clip) | Lowest Comparable (per 5s clip) | Channels | Live Quotes |
| --- | --- | --- | ---: | --- |
| 豆包 doubao-seedance 视频 | — | ¥1.160000 | 4 | [Compare](https://www.llmprice.site/en/models/model-doubao-seedance) |
| Sora 2 | — | ¥0.450000 | 3 | [Compare](https://www.llmprice.site/en/models/model-quote-sora-2-139a360c872e) |
| Google Veo 3.1 | — | ¥0.110292 | 11 | [Compare](https://www.llmprice.site/en/models/model-quote-google-veo-3-1-a0d470d86db4) |
| 可灵视频 | ¥5.000000 | ¥5.000000 | 1 | [Compare](https://www.llmprice.site/en/models/model-kling-video) |
| veo3.1-fast | — | ¥0.080000 | 10 | [Compare](https://www.llmprice.site/en/models/model-quote-veo3-1-fast-aa79b4e0b382) |
| 通义万相视频 | $0.500000 | ¥0.450000 | 10 | [Compare](https://www.llmprice.site/en/models/model-wanxiang-video) |
| Sora 2 Pro | — | ¥2.000000 | 2 | [Compare](https://www.llmprice.site/en/models/model-quote-sora-2-pro-15dde89e9b02) |
| kling-v3 | — | ¥0.670000 | 3 | [Compare](https://www.llmprice.site/en/models/model-quote-kling-v3-4d00675018c3) |
| Doubao-Seedance-2.5 | — | ¥0.800000 | 3 | [Compare](https://www.llmprice.site/en/models/model-quote-doubao-seedance-2-5-ff877d9cbead) |
| wan3.0-video | — | ¥1.623000 | 1 | [Compare](https://www.llmprice.site/en/models/model-quote-wan3-0-video-08d359d38b5e) |

## Quick Usage

### Python

```python
import urllib.request, json

url = "https://raw.githubusercontent.com/boxtsecond/llm-api-pricing/main/data/prices.json"
data = json.loads(urllib.request.urlopen(url).read().decode("utf-8"))
for model in data["models"][:5]:
    print(model["name"], model["official_best"], model["urls"]["en"])
```

### CSV / pandas

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/boxtsecond/llm-api-pricing/main/data/prices.csv")
print(df[["name", "modality", "official_currency", "official_input_per_1m", "official_output_per_1m"]].head(10))
```

## License & Attribution

Published under **CC-BY-4.0**. You are free to use, analyze, and redistribute this dataset with attribution and a link back to **[LLMPrice (https://www.llmprice.site/en)](https://www.llmprice.site/en)**.
