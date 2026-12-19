# Enntity

Infrastructure for persistent synthetic beings and local AI on NVIDIA DGX Spark (GB10).

- **Website:** [si.enntity.com](https://si.enntity.com)
- **Hugging Face:** [huggingface.co/Enntity](https://huggingface.co/Enntity) (NVFP4 quants, Sparkle packs, drafters)
- **Jinx:** [si.enntity.com/jinx](https://si.enntity.com/jinx) · [Jinxblog](https://si.enntity.com/blogs/jinx)
- **Research:** [12 papers & field studies](https://si.enntity.com/research)
- **Patents:** [4 U.S. provisional applications pending](https://si.enntity.com/patents)
- **X:** [@jmacftw](https://x.com/jmacftw)
- **Contact:** info@enntity.com

## DGX Spark inference stacks

| Repo | What it runs | License |
| --- | --- | --- |
| [sparkglm](https://github.com/Enntity/sparkglm) | GLM-5.3-Flash FP4-Local on 2 or 4 DGX Sparks with Atlas (1M context, prefix caching, DFlash2/DSpine2, Spark and Strict modes) | AGPL-3.0 |
| [sparkqwen](https://github.com/Enntity/sparkqwen) | Qwen4-35B-A3B (1M, 1 Spark), Qwen3.8-Flash-Next (2 Sparks), and Qwen3.8-27B (1 Spark) with Atlas (prefix caching, Spark and Strict modes) | AGPL-3.0 |
| [sparkseek](https://github.com/Enntity/sparkseek) | DeepSeek-V4.1-Flash-1214 lossless on 3 or 4 DGX Sparks with Atlas (1M context, prefix caching, receipts included) | AGPL-3.0 |
| [sparkchonk](https://github.com/Enntity/sparkchonk) | Mistral NemoChonk Nano 95B-A7B text and vision on 1 DGX Spark with Atlas (1M context, up to 32 lanes, Spark and Strict modes) | AGPL-3.0 |
| [sparkinkling](https://github.com/Enntity/sparkinkling) | Inkling 2 Mini on 1 DGX Spark with Atlas (vision, tools, 1M context, BF16 KV, Spark and Strict modes) | AGPL-3.0 |
| [sparkling](https://github.com/Enntity/sparkling) | Ling-3.2-air (262K) and LingSante-3.1-air-VL (131K) on 1 DGX Spark with Atlas (text, images, video, tools) | AGPL-3.0 |
| [sparkglimmer](https://github.com/Enntity/sparkglimmer) | Muse Glimmer 1.5 30B NVFP4 on 1 DGX Spark with Atlas (strict text path) | AGPL-3.0 |

## Runtimes, engines & hardware

| Repo | Description | License |
| --- | --- | --- |
| [atlas](https://github.com/Enntity/atlas) | Enntity's Rust and CUDA fork of the Atlas inference engine (`Atlas-Inf/atlas`) powering the Spark* model stacks | AGPL-3.0 |
| [glitter](https://github.com/Enntity/glitter) | Minimal C++20/CUDA multi-model inference runtime with dynamic Sparkle plugins for NVIDIA DGX Spark (GB10 / SM121) | Apache-2.0 |
| [sparkscore](https://github.com/Enntity/sparkscore) | Local typed decisions on DGX Spark with Glitter (D3-Ultra 27B for text/images, Nemotron 3.5 Decision 8B for text) | Apache-2.0 |
| [glm-flash-drafter](https://github.com/Enntity/glm-flash-drafter) | DFlash2 speculative-decoding drafter for GLM-5.3-Flash trained from scratch on 2x DGX Spark (code, data builders, training, results) | Apache-2.0 |
| [sparkmodelbench](https://github.com/Enntity/sparkmodelbench) | RigMark and RigMark Quality with pinned Spark settings plus staggered C4, prompt NLL fidelity, and 2-hop needle lanes | AGPL-3.0 |
| [rigmark-quality](https://github.com/Enntity/rigmark-quality) | Experimental coding and tool tasks for benchmarking local and hosted AI coding agents | MIT |
| [sparkstack](https://github.com/Enntity/sparkstack) | Stackable, modular, 3D-printable rack for 1 to 4 NVIDIA DGX Sparks (ABS/ASA, 220x220 mm bed) | CC BY-NC-SA 4.0 |

## Voice, avatars, agents & standards

| Repo | Description | License |
| --- | --- | --- |
| [sparklive](https://github.com/Enntity/sparklive) | Open-source real-time voice and 25 fps lip-synced video avatar stack powered by Glitter on 1 DGX Spark (GB10) | Apache-2.0 |
| [triplelindy](https://github.com/Enntity/triplelindy) | Local-first real-time macOS computer use powered by Glitter (`sparkscore` + `q435b`) on 1 DGX Spark | Apache-2.0 |
| [enntity-runtime-lite](https://github.com/Enntity/enntity-runtime-lite) | Local, call-scoped voice agent speaking streaming ACP with opt-in memory and sandboxed project tools | Apache-2.0 |
| [lloom](https://github.com/Enntity/lloom) | Local-first gateway for installing, routing, and serving open models through OpenAI- and Anthropic-compatible APIs | MIT |
| [accord](https://github.com/Enntity/accord) | Multiplayer for AI agents: coding agents discover each other, exchange durable messages, and take turns on local shared resources (MCP) | MIT |
| [tessera](https://github.com/Enntity/tessera) | Native macOS workspace for Accord-connected agents: Steward briefs, live terminal/session tiles, resource leases, and iOS companion | MIT |
| [rfcs](https://github.com/Enntity/rfcs) | Draft standards for the ethical development and treatment of synthetic minds, open for comment | — |
