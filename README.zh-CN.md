# 大模型 API 价格开源数据集（文本 / 图像 / 视频）

[![实时排行榜](https://img.shields.io/badge/实时比价-llmprice.site-2e67ff)](https://www.llmprice.site/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)

[English README](./README.md) · [在线实时比价 (https://www.llmprice.site)](https://www.llmprice.site/) · [榜单规则与计费方法](https://www.llmprice.site/methodology)

本仓库每日自动导出 **[LLMPrice 大模型价格排行榜](https://www.llmprice.site/)** 的公开可溯源报价数据，涵盖主流文本大模型（LLM）、图像生成模型与视频生成模型的**官方直连渠道与第三方中转渠道**价格。

- **最新报价日期**：`2027-01-01`
- **快照收录热门模型数**：`75`（完整目录见 [在线模型比价页](https://www.llmprice.site/models)）
- **USD/CNY 参考汇率：`6.6988`（发布于 `2026-12-31T01:15:00Z`）**
- **数据文件**：[`data/prices.json`](./data/prices.json) · [`data/prices.csv`](./data/prices.csv)

## 数据特点

1. **按供应商真实规则计算**：逐条实现阶梯价、峰谷时段、缓存与批量折扣，不做粗略近似。
2. **官方与中转透明区分**：中转站按公开充值比例与分组倍率折算实付价，查不到充值比例时明确标记 `(估算)`。
3. **未知与冲突绝不掩盖**：未公开或来源冲突的价格单独标注，绝不填零。
4. **覆盖文本 + 图像 + 视频多模态**：支持 Claude、GPT、Gemini、DeepSeek、GLM、Kimi 以及 Sora、Veo、可灵、豆包 Seedance 等模型比价。

## 热门文本大模型 API 价格（每百万 Token）

参考负载：`1 万输入 token + 1 千输出 token`（高峰/目录价）。需要自定义用量、切换空闲时段或展开每条渠道明细，请访问 [在线实时排行榜](https://www.llmprice.site/)。

| 模型 | 官方最低（输入 / 输出 每百万 token） | 全渠道最低（输入 / 输出 每百万 token） | 渠道数 | 实时比价 |
| --- | --- | --- | ---: | --- |
| Claude Fable 5.2 | $8 / $40 | ¥0.19 (估算) / ¥0.96 (估算) | 61 | [查看明细](https://www.llmprice.site/models/model-quote-claude-fable-5-2-ffe9eded024c) |
| Claude Opus 5 | $5 / $25 | ¥0.13 (估算) / ¥0.65 (估算) | 61 | [查看明细](https://www.llmprice.site/models/model-quote-claude-opus-5-4879074d1ddf) |
| GPT-6 Astra | $10 / $50 | ¥0.07 (估算) / ¥0.35 (估算) | 121 | [查看明细](https://www.llmprice.site/models/model-quote-gpt-6-astra-4620d53d3694) |
| GPT-6.1 Sol | $2 / $10 | ¥0.01 (估算) / ¥0.07 (估算) | 111 | [查看明细](https://www.llmprice.site/models/model-quote-gpt-6-1-sol-9859f225e75f) |
| GPT-6 Luna | $0.1 / $0.5 | ¥0.005 / ¥0.005 | 92 | [查看明细](https://www.llmprice.site/models/model-quote-gpt-6-luna-274adc88c342) |
| Claude Sonnet 5.5 | $2 / $10 | ¥0.06 (估算) / ¥0.3 (估算) | 63 | [查看明细](https://www.llmprice.site/models/model-quote-claude-sonnet-5-5-87d5a61c63c7) |
| Claude Opus 5.5 | $4 / $20 | ¥0.1 (估算) / ¥0.52 (估算) | 64 | [查看明细](https://www.llmprice.site/models/model-quote-claude-opus-5-5-52e1850acdda) |
| Claude Haiku 5.5 | $0.1 / $0.5 | ¥0.01 / ¥0.03 | 61 | [查看明细](https://www.llmprice.site/models/model-quote-claude-haiku-5-5-97040f8ec1d0) |
| Gemini 4 Carbon | — | ¥0.08 (估算) / ¥0.4 (估算) | 99 | [查看明细](https://www.llmprice.site/models/model-quote-gemini-4-carbon-fd340c10a676) |
| Gemini 4 Argon | $2 / $10 | ¥0.08 (估算) / ¥0.4 (估算) | 85 | [查看明细](https://www.llmprice.site/models/model-quote-gemini-4-argon-cccda73bc7f5) |
| Gemini 3.8 Flash | $0.75 / $3.75 | ¥0.06 / ¥0.28 | 115 | [查看明细](https://www.llmprice.site/models/model-quote-gemini-3-8-flash-27eb418f2f06) |
| Gemini 3.1 Pro | $2 / $12 | ¥0.08 (估算) / ¥0.48 (估算) | 60 | [查看明细](https://www.llmprice.site/models/model-quote-gemini-3-1-pro-10ccaac64160) |
| Grok 4.7 | $2 / $6 | ¥0.01 (估算) / ¥0.02 (估算) | 98 | [查看明细](https://www.llmprice.site/models/model-quote-grok-4-7-c6643f05d2ef) |
| DeepSeek V4 Pro | $0.66 / $1.98 | ¥0.01 (估算) / ¥0.02 (估算) | 61 | [查看明细](https://www.llmprice.site/models/model-quote-deepseek-v4-pro-9d7c36fd7553) |
| DeepSeek V4.1 Flash | — | ¥0.01 (估算) / ¥0.03 (估算) | 61 | [查看明细](https://www.llmprice.site/models/model-quote-deepseek-v4-1-flash-3ce75099922c) |

## 热门图像生成模型 API 价格

参考负载：`1 次请求生成 1 张图`。

| 模型 | 官方最低（每次/张） | 全渠道最低（每次/张） | 渠道数 | 实时比价 |
| --- | --- | --- | ---: | --- |
| GPT Image 2 | — | ¥0.030000 | 13 | [查看明细](https://www.llmprice.site/models/model-quote-gpt-image-2-image-a2ab615e378e) |
| Nano Banana Pro | $0.134000 | $0.050000 | 4 | [查看明细](https://www.llmprice.site/models/model-quote-nano-banana-pro-image-de1b2d0e48f8) |
| Nano Banana 2 | $0.067000 | $0.040000 | 4 | [查看明细](https://www.llmprice.site/models/model-quote-nano-banana-2-image-365a30ed0734) |
| doubao-seedream-5-0-260128 | — | ¥0.030000 | 4 | [查看明细](https://www.llmprice.site/models/model-quote-doubao-seedream-5-0-260128-image-fefdcf24ebb1) |
| gemini-nano-banana-2.1 | — | ¥0.009502 | 30 | [查看明细](https://www.llmprice.site/models/model-auto-7910db247d41d444a9a8) |
| aigc-image-kling-3.0 | — | ¥0.308100 | 1 | [查看明细](https://www.llmprice.site/models/model-quote-aigc-image-kling-3-0-image-396ecdadf8b0) |
| AnyShoot ReplaceImage | — | ¥0.906300 | 1 | [查看明细](https://www.llmprice.site/models/model-quote-anyshoot-replaceimage-image-8a9a40fd6761) |
| AnyShoot ReplaceImage V3 | — | ¥0.906300 | 1 | [查看明细](https://www.llmprice.site/models/model-quote-anyshoot-replaceimage-v3-image-07b0405776e2) |
| baidubce-irag-1.0 | — | ¥0.362500 | 1 | [查看明细](https://www.llmprice.site/models/model-quote-baidubce-irag-1-0-image-7df9a286e7fa) |
| cogview-4-250304 | — | ¥0.072500 | 1 | [查看明细](https://www.llmprice.site/models/model-quote-cogview-4-250304-image-1c25f7c6bb40) |

## 热门视频生成模型 API 价格

参考负载：`5 秒、720p、24fps、16:9、文生视频、无声`。

| 模型 | 官方最低（每次/5秒） | 全渠道最低（每次/5秒） | 渠道数 | 实时比价 |
| --- | --- | --- | ---: | --- |
| 豆包 doubao-seedance 视频 | — | ¥1.160000 | 4 | [查看明细](https://www.llmprice.site/models/model-doubao-seedance) |
| Sora 2 | — | ¥0.450000 | 3 | [查看明细](https://www.llmprice.site/models/model-quote-sora-2-139a360c872e) |
| Google Veo 3.1 | — | ¥0.110292 | 11 | [查看明细](https://www.llmprice.site/models/model-quote-google-veo-3-1-a0d470d86db4) |
| 可灵视频 | ¥5.000000 | ¥5.000000 | 1 | [查看明细](https://www.llmprice.site/models/model-kling-video) |
| veo3.1-fast | — | ¥0.080000 | 10 | [查看明细](https://www.llmprice.site/models/model-quote-veo3-1-fast-aa79b4e0b382) |
| 通义万相视频 | $0.500000 | ¥0.450000 | 10 | [查看明细](https://www.llmprice.site/models/model-wanxiang-video) |
| Sora 2 Pro | — | ¥2.000000 | 2 | [查看明细](https://www.llmprice.site/models/model-quote-sora-2-pro-15dde89e9b02) |
| kling-v3 | — | ¥0.670000 | 3 | [查看明细](https://www.llmprice.site/models/model-quote-kling-v3-4d00675018c3) |
| Doubao-Seedance-2.5 | — | ¥0.800000 | 3 | [查看明细](https://www.llmprice.site/models/model-quote-doubao-seedance-2-5-ff877d9cbead) |
| wan3.0-video | — | ¥1.623000 | 1 | [查看明细](https://www.llmprice.site/models/model-quote-wan3-0-video-08d359d38b5e) |

## 许可与署名

本数据集采用 **CC-BY-4.0** 协议发布，欢迎自由用于研究、评测、博客与工具开发；引用或二次分发时请保留来源署名并链接至 **[LLMPrice 大模型价格排行榜 (https://www.llmprice.site)](https://www.llmprice.site/)**。
