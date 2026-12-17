# Firehose — 2026-12-17

## [Gemini Titanium hits 92% on SEC-bench Pro, finds 140 unknown Chrome bugs](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

`headline` · hn

Gemini Titanium scores 92.2% pass@1 on SEC-bench Pro and found 5x more verified Chrome vulnerabilities than rival models, including 140 previously unknown bugs. Mandiant rebuilt 99.05% of a stripped binary byte-for-byte versus under 1% with Google's prior cyber model. Vetted partners can now run pentesting, patching, and red-teaming workflows that found 100+ zero-days in 48 hours of outside testing. (3 minute read)

## [Anthropic's agents scaled 500x since 2025, oversight now the bottleneck](https://www.anthropic.com/institute/scaling-agents)

`discovery` · hn

Anthropic's internal agent platform ran about 43,000 concurrent agents by October, up from 30,000 in August, versus a 5,300-person headcount. A 100-agent team hits 50% of a task's final score about 4x faster than a 10-agent team, per a fitted scaling factor (0.38-0.91 across 14 tests). Reviewing that output is now the bottleneck: a third of October's agent tokens went to agents checking each other's work. (3 minute read)

## [Claude's CRM use exposed a Russia-recruitment fraud ring](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia)

`discovery` · hn

A Moscow front company used Claude as the back-office CRM for a fraud operation recruiting people abroad for work in Russia, moving about 190 people into its pipeline in September and getting 15 to Russia. Claude refused requests to fake a bank statement, a tourist voucher, and guarantee letters, while automated detection flagged one account and traced it to 12 more. Anthropic published IOCs and a YARA rule so other platforms can catch the same operation. (3 minute read)

## [Frontier AI's full CT reports have 81-93% major error rates](https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/)

`discovery` · hn

A blinded 356-scan benchmark found frontier models' full CT reports contain at least one major clinically actionable error 81% to 93% of the time, far worse than their near-perfect scores on narrow yes/no checklists. Only 13 of 70 reports from the best model were error-free, and raising reasoning effort from low to high barely moved the number. Checklist and AUC scores, the field's usual yardstick, are hiding how often full reports go wrong. (3 minute read)

## [FBI, White House respond as ARTEX clones breach 81 US gov't servers](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/)

`headline` · hn

A Chinese-speaking actor used an ARTEX-style AI pentest agent to plant web shells on 81 US government servers in under 13 hours, exploiting a CVE Microsoft had patched a day earlier. Censys found about 1.5 million internet-facing Microsoft servers still vulnerable, and the White House issued NSPM-19 on December 11 ordering agencies to cut unnecessary internet exposure. Hunt Intelligence is now tracking roughly 12,000 IPs running active ARTEX-style platforms. (3 minute read)

## [Canary-tokened prompts catch 3+ AI providers mishandling user data](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html)

`discovery` · blog

Researchers seeded about 2 million prompts with unique trackable URLs and AWS canary credentials across major AI services from July to November, then tracked what came back. The canaries were later accessed, implying compromise at three or more providers, and resellers on an AI inference marketplace could read and keep customer prompts through ordinary logging, no exploit needed. Some US-provider traffic was also routed to Chinese organizations months after the original request. (3 minute read)

## [ilogs compresses logs 26x faster than paq8px, on one GPU](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/)

`discovery` · hn

ilogs pairs a 13-layer, 0.6B model with arithmetic coding, hitting a 12.6x compression ratio at 26x the speed and 1.4x the ratio of paq8px -8. At a 10x ratio it's 138x faster than the previous fastest method to reach that number; only a 35B model needing weeks per GB compresses better. Code and weights are on GitHub and Hugging Face, so neural compression now runs in minutes per GB instead of days. (3 minute read)

## [AMDA runs CUDA binaries on AMD GPUs, no ROCm install](https://github.com/cleett/amda)

`discovery` · hn

AMDA is a 12.25MB Rust runtime that runs unmodified CUDA binaries on AMD GPUs by shimming libcuda, libcudart, and libnccl directly onto /dev/kfd, replacing ROCm's 10-25GB install. Self-reported benchmarks show up to 9.5x over stock ROCm 10.2 on small 8-GPU AllReduce, though some workloads run slower (0.81x-0.93x). Only MI300X and MI325X hardware is verified live, but teams stuck on ROCm's install size now have a lighter option to test. (3 minute read)

## Also in the pool

- [Minglink/dsh-jailbreak-workflow](https://github.com/Minglink/dsh-jailbreak-workflow) — github
- [Opensky – Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) — hn
- [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) — hn
- [Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g) — hn
- [Healthcare imaging giant RadNet reports multiple AI-backed cyber intrusions](https://therecord.media/radnet-radiology-company-reports-cyberattacks) — blog
- [Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — hn
- [Suspected AI Agent Exploits Critical Citrix NetScaler Flaw, Steals Configs in Six-Hour Attack](https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html) — blog
- [Allstate blames service disruptions on AI-driven cyberattacks](https://www.bleepingcomputer.com/news/security/allstate-blames-service-disruptions-on-ai-driven-cyberattacks/) — blog
- [Australia grapples with dozens of cyberattacks as PM blames AI](https://therecord.media/australia-grapples-with-cyberattacks-as-pm-blames-ai) — blog
- [US Justice Department confirms cyberattack amid AI hacking wave](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/) — blog
- [AI undermines decades of research on effective problem solving](https://www.fast.ai/posts/2026-12-09-problem-finding/) — hn
- [Can AI models think creatively? Scientists fed them fake universes to find out](https://www.simonsfoundation.org/news/can-ai-models-think-creatively-scientists-fed-them-fake-universes-to-find-out/) — hn
- [AI was cheap until we couldn't work without it](https://www.thepricer.org/ai-was-cheap-until-we-couldnt-work-without-it/) — hn
- [The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB](https://jo3-l.dev/posts/chonky-sdk/) — hn
- [Go Contributions in the LLM Era](https://go.dev/blog/llm-era) — hn
- [AI use is accelerating. So is the gap between companies.](https://openai.com/index/enterprise-ai-in-2027) — blog
- [How Meesho lets AI clear low-risk pull requests](https://openai.com/business/customer-stories/meesho-code-review-codex) — blog
- [NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model) — blog
- [Building Robust and Domain-Adapted Tabular Foundation Models](https://huggingface.co/blog/ibm-research/rad-tfm) — blog
- [Phonon gets smaller: open-sourcing three Text-to-Speech models from 12 MB to 22 MB](https://huggingface.co/blog/phonon-small) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-17.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
