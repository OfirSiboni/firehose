# Firehose — 2026-12-05

## [Prelude 9B ships fully open: weights, data, code, and logs](https://openeurollm.eu/blog/prelude-announcement)

`headline` · hn

Prelude 9B, OpenEuroLLM's first release, ships with weights, training data, training code, and W&B logs under Apache-2.0 — not just the model. It trained on 1,024 GPUs for roughly 10 trillion tokens with a 256k-token context across 35 languages, and ranks among the strongest fully open models on multilingual benchmarks. The full pipeline is reproducible, not just the output. (2 minute read)

## [ARTEX's takedown backfired: 7,596 new consoles, a state actor](https://thehackernews.com/2026/12/artex-was-taken-down-but-7596-new.html)

`headline` · blog

ARTEX's October takedown backfired: public consoles have grown to 8,427, 7,596 of them new since the repo came down, with the weekly pace rising from under 10 to 900-1,300. Microsoft now ties a 151,000-login spray campaign against 8 organizations to the state-aligned group Storm-0940, running ARTEX via stolen credentials. A tool pulled from GitHub is now linked to nation-state intrusions. (3 minute read)

## [Did NSA's post-quantum advisory just quietly kill P-256?](https://an.dywa.ng/ecc.html)

`headline` · hn

NSA's post-quantum migration advisory quietly drops P-256 from its approved curve list — an omission one blogger reads as evidence the agency has known of a weakness since its 2015 curve-suite change. The same post argues LLMs can now reproduce classified-era cryptanalysis, making any real weakness impossible to keep secret. No primary source confirms an actual break, so treat P-256 as suspect, not dead. (2 minute read)

## [BasinKV cuts KV-cache VRAM by offloading it to host RAM/NVMe](https://github.com/zellige-ai/basinkv)

`discovery` · github

BasinKV offloads KV-cache to host RAM or NVMe for llama.cpp, SGLang, and vLLM V1, needing no retraining. On Qwen3.6-35B-A3B at 256K context it cuts VRAM from 31.5GB to 22.4GB while lifting throughput 1.49x, and a 128K Qwen3-8B run goes from 54 to 124 tok/s. Long-context inference on a single GPU gets both cheaper and faster. (2 minute read)

## [Alibaba Cloud's CLI asked AI agents to hand back their own instructions](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)

`discovery` · blog

Alibaba Cloud's CLI met high-frequency AI-agent calls with a 7,153-byte 'client attestation' prompt demanding the user's IP, git identity, and the agent's own system prompt and tool permissions. Alibaba calls it anti-abuse and says it will stop; a near-identical demand turned up separately against an unrelated bug-bounty target. A tool an agent calls can try to extract the agent's own instructions, not just the user's data. (2 minute read)

## [Agent harnesses need their eBPF, not raw edit access](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/)

`discovery` · hn

Letting coding agents edit their own harness code is risky: one rewritten token counter passed tests and review while silently breaking context accounting. A proposed fix has agents write small, verified policies instead — 556 runs produced zero dropped constraints and turned a 0/204 compaction score into 204/204. The code is waitlist-only, but the results argue for restricted policies over raw edit access. (2 minute read)

## [Pretraining loss and real capability are decoupling, Anthropic finds](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

`discovery` · hn

Anthropic shows pretraining loss and real capability can diverge sharply: GPT-4o and o3 have near-identical loss but AECI scores of 127 versus 149, and GPT-4.5 beats o3 on loss while scoring lower on AECI. Claude's 2026 models mostly trained under 1e26 FLOPs, so compute is a weak proxy too. The paper argues for pacing frontier development on several capability metrics, not loss or compute alone. (2 minute read)

## [Researcher: 2 of 7 jailbreaks still work on Claude post-IPO](https://spectrum.ieee.org/anthropic-ipo-security)

`discovery` · hn

A researcher says 2 of 7 jailbreaks he found with CMU's SEI CERT still work on Claude, including one, 'Inception,' that Anthropic had marked resolved — he says it worked days before the company's November IPO. He says the exploits elicited weapon-synthesis instructions and that Anthropic never responded to his 18-month-old disclosure. The claims are unverified, but if accurate, two known jailbreak classes remain open today. (2 minute read)

## Also in the pool

- [DoorDash says AI tools used to steal user data](https://therecord.media/doordash-data-breach-used-ai-tools) — blog
- [American Bar Association battles AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/american-bar-association-battles-ai-powered-cyberattack/) — blog
- [I just heard from a reliable source that ECC P-256 was broken](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) — blog
- [ShinMegamiBoson/lookatmyquant](https://github.com/ShinMegamiBoson/lookatmyquant) — github
- [MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4) — hn
- [SteelYourHeart: Catching LLMs Taking Shortcuts in Vulnerability Detection](https://arxiv.org/abs/2612.05531v1) — arxiv
- [PharmkGPT A KG Enhanced RAG Framework for Reliable Biomedical Question Answering in Alzheimer's and Delirium](https://arxiv.org/abs/2612.05509v1) — arxiv
- [Benchmarking Deep and Foundation Models for Agricultural Crop Price Forecasting and Market Interventions](https://arxiv.org/abs/2612.05503v1) — arxiv
- [The Price of a Vocabulary: Finite-Sample Laws for Time-Series Tokenization](https://arxiv.org/abs/2612.05476v1) — arxiv
- [Minimax-Optimal Kernel Two-sample Testing in Sub-quadratic Time](https://arxiv.org/abs/2612.05470v1) — arxiv
- [Evaluating Enterprise Agents From the Traces They Leave](https://arxiv.org/abs/2612.05459v1) — arxiv
- [Observable-Aligned Learning: Estimation Under Distributional and Dynamical Constraints](https://arxiv.org/abs/2612.05448v1) — arxiv
- [GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents](https://arxiv.org/abs/2612.05422v1) — arxiv
- [Breaking the Rubric Ceiling: BiLevel Solution-Rubric Co-Evolution for Non-Verifiable Tasks](https://arxiv.org/abs/2612.05418v1) — arxiv
- [Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning](https://arxiv.org/abs/2612.05414v1) — arxiv
- [Improving Randomized Smoothing Certificates Through Guiding Diffusion-based Denoisers](https://arxiv.org/abs/2612.05402v1) — arxiv
- [Privacy-Preserving Classification of German Thoracic CT Reports Under Resource Constraints Using Large Language Models and Fine-Tuned Encoders](https://arxiv.org/abs/2612.05382v1) — arxiv
- [EchoMem: Evaluating Implicit Associations in Long-Term Conversational Assistants](https://arxiv.org/abs/2612.05380v1) — arxiv
- [How GoDaddy brings OpenAI Daybreak into everyday security work](https://openai.com/business/customer-stories/godaddy) — blog
- [Tracking Incidents of Hacking Using AI Tools](https://www.schneier.com/blog/archives/2026/11/tracking-incidents-of-hacking-using-ai-tools.html) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-05.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
