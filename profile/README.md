# Enntity

Infrastructure for persistent synthetic beings and local AI on NVIDIA DGX Spark (GB10).

- **Website:** [si.enntity.com](https://si.enntity.com)
- **Jinx:** [si.enntity.com/jinx](https://si.enntity.com/jinx) · [Jinxblog](https://si.enntity.com/blogs/jinx)
- **Research:** [12 papers & field studies](https://si.enntity.com/research)
- **Patents:** [4 U.S. provisional applications pending](https://si.enntity.com/patents)
- **X:** [@jmacftw](https://x.com/jmacftw)
- **Contact:** info@enntity.com

## DGX Spark inference stacks

| Repo | What it runs | License |
| --- | --- | --- |
| [sparkglm](https://github.com/Enntity/sparkglm) | GLM-5.3-Flash FP4-Local on 2 or 4 DGX Sparks with Atlas (Strict & Spark modes, 1M context, prefix caching) | AGPL-3.0 |
| [sparkchonk](https://github.com/Enntity/sparkchonk) | Mistral NemoChonk Nano 95B-A7B text and vision on 1 Spark with Atlas | AGPL-3.0 |
| [sparkqwen](https://github.com/Enntity/sparkqwen) | Qwen3.8-27B NVFP4 on 1 Spark or Qwen3.8-Flash-Next FP4-Local on 2 with Atlas | AGPL-3.0 |
| [sparkinkling](https://github.com/Enntity/sparkinkling) | Inkling 2 Mini on 1 DGX Spark with Atlas | AGPL-3.0 |
| [sparkglimmer](https://github.com/Enntity/sparkglimmer) | Muse Glimmer 1.5 30B NVFP4 on 1 DGX Spark with Atlas | AGPL-3.0 |
| [sparkling](https://github.com/Enntity/sparkling) | Ling-3.2-air on DGX Spark with Atlas | AGPL-3.0 |
| [sparkseek](https://github.com/Enntity/sparkseek) | DeepSeek-V4.1-Flash-1017 capacity plan, engine plan, and receipts (groundwork) | AGPL-3.0 |

## Runtimes, engines & hardware

| Repo | Description | License |
| --- | --- | --- |
| [atlas](https://github.com/Enntity/atlas) | Enntity's Rust fork of the Atlas inference engine (`Mango-kid/atlas`) | AGPL-3.0 |
| [glitter](https://github.com/Enntity/glitter) | Minimal C++20/CUDA multi-model runtime with dynamic model plugins (Sparkles) for SM121 | Apache-2.0 |
| [sparkscore](https://github.com/Enntity/sparkscore) | Local typed decisions on DGX Spark with Glitter (D3-Ultra 27B & Nemotron 3.5 Decision 8B) | Apache-2.0 |
| [glm-flash-drafter](https://github.com/Enntity/glm-flash-drafter) | DFlash2 speculative-decoding drafter for GLM-5.3-Flash trained on 2x DGX Spark | Apache-2.0 |
| [sparkmodelbench](https://github.com/Enntity/sparkmodelbench) | Alex Ellis's RigMark and RigMark Quality with pinned settings plus staggered four-request scenario | AGPL-3.0 |
| [rigmark-quality](https://github.com/Enntity/rigmark-quality) | Experimental quality tasks for local and hosted AI coding agents | MIT |
| [sparkstack](https://github.com/Enntity/sparkstack) | Stackable, modular, 3D-printable rack for the NVIDIA DGX Spark (ABS/ASA) | CC BY-NC-SA 4.0 |

## Voice, avatars, agents & standards

| Repo | Description | License |
| --- | --- | --- |
| [sparklive](https://github.com/Enntity/sparklive) | Real-time voice and video avatar stack powered by Glitter on DGX Spark | Apache-2.0 |
| [triplelindy](https://github.com/Enntity/triplelindy) | Real-time macOS computer use powered by Glitter (`sparkscore` + `q435b`) | — |
| [enntity-runtime-lite](https://github.com/Enntity/enntity-runtime-lite) | Local, call-scoped voice agent with streaming ACP, opt-in memory, and sandboxed project tools | Apache-2.0 |
| [lloom](https://github.com/Enntity/lloom) | Local-first gateway routing open model backends through OpenAI- and Anthropic-compatible APIs | MIT |
| [accord](https://github.com/Enntity/accord) | Local multiplayer for coding agents to find each other, talk, and take turns | MIT |
| [tessera](https://github.com/Enntity/tessera) | Native macOS mission-control tile board for terminals, agent sessions, and web pages | MIT |
| [rfcs](https://github.com/Enntity/rfcs) | Draft standards for the ethical development and treatment of synthetic minds (open for comment) | — |
