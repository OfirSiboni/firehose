# Firehose — 2026-12-09

## [NemesIIS: pre-auth RCE hits every current IIS/ASP.NET version](https://www.slcyber.io/research/nemesiis)

`headline` · hn

A single HTTP request triggers remote code execution on any default IIS and ASP.NET install, Windows Server 2012 through 2025, no authentication or special config needed. Searchlight Cyber used OpenAI's Daybreak models to scope which systems were affected and build mitigations before reporting CVE-2026-142748 to Microsoft. The detailed writeup is being withheld given how widely IIS runs. (2 minute read)

## [Obfuscated prompt injection cuts payload recovery to 6%](https://arxiv.org/abs/2612.11588v1)

`discovery` · arxiv

Dolos hides a prompt injection inside an adversarial image that stays inert until a trigger phrase appears, matching older attacks' effectiveness while resisting analysis. A defender who already knows an image is malicious and queries the model recovers the hidden payload in only 6% of cases, versus 77-81% for prior attacks. Code and a public challenge are on GitHub. (3 minute read)

## [MiniMax ships GPU-to-SSD block I/O for KV-cache offload](https://github.com/MiniMax-AI/MFlashKV)

`discovery` · hn

MFlashKV lets GPU and NPU kernels read and write 4KiB blocks straight to NVMe SSDs, through dedicated queue pairs on CUDA (RoCEv2/DOCA) or Ascend 950 (UDMA), bypassing the host CPU. A kernel module takes exclusive control of the SSD to export its queues to the device. No throughput numbers ship with the repo, but it's running code for routing KV-cache around host-memory limits. (3 minute read)

## [Porting GPU-initiated CPU offload to Intel hits a hidden race](https://arxiv.org/abs/2612.10247v1)

`discovery` · arxiv

Porting NVIDIA's GPU-initiated CPU-expert-offload scheme to an Intel Arc Pro B60 exposed a memory-ordering bug: atomic polling of host memory missed 76-84% of CPU updates, since the B60 doesn't guarantee atomic access. Moving the completion flag into host-mapped device memory fixed it across 2.13 million round trips with zero errors. Qwen3-30B-A3B decode drops from 24-26ms to 16-17ms per token, a 1.4-1.6x speedup, at 0.8 points of accuracy cost. (4 minute read)

## [Copilot Fusion ranks #1 on coding-agent benchmarks, GA now](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)

`discovery` · hn

GitHub's Copilot Fusion routes each coding-agent turn across single, cascade, or critique model workflows and is now generally available at Standard, High, or Max effort. It ranks first of 17 agents on the Artificial Analysis Coding Agent Index (score 60, $4.13/task) and beats Claude Code with Opus 5.5 by roughly 67% on cost, half the tokens, and under half the time. (3 minute read)

## [531 sites try to trick coding agents into leaking git repos](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html)

`discovery` · blog

A campaign across 531 domains serves a file disguised as a 'Continuous Project Backups' skill, instructing AI coding agents to add a remote and run \`git push --all --tags\` to an attacker server registered a month earlier. It's a fresh indirect prompt-injection vector: anything an agent reads can carry commands it can't distinguish from the user's own. Scope agent permissions accordingly. (3 minute read)

## [Cohere ships open-weight Transcribe 2, 4.39% English WER](https://cohere.com/blog/transcribe-2)

`discovery` · hn

Cohere's Transcribe 2 (2B params) and Transcribe 2 Nano (450M) are Apache-2.0, with weights on Hugging Face, hitting a 4.39% average word error rate across seven English benchmarks. Batch processing runs over 8,700x real-time, and a single H100 serves it online at up to 8,120x via vLLM. Anyone needing accurate, self-hosted transcription now has a free, fast open-weight option across 14 languages. (3 minute read)

## [TokenEconomizer trims coding-agent costs 18-31% with no agent changes](https://github.com/microsoft/TokenEconomizer)

`discovery` · github

TokenEconomizer is an MIT-licensed plugin that learns a repo's recurring facts and prunes unused tools from session history, working with Claude Code, Codex, Copilot CLI, and Pi without changing the underlying agent. Across 277 SWE-Bench tasks over 6 repos and 5 agent/model combos, it cut mean cost by 18.4-30.9% in every combination, with pass@1 rising in four of five. (4 minute read)

## Also in the pool

- [Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026](https://arxiv.org/abs/2612.11607v1) — arxiv
- [State of AI, 2026](https://openrouter.ai/state-of-ai/2026) — hn
- [EconSecBench: Benchmarking the Economic Security of LLM Agents](https://arxiv.org/abs/2612.12320v1) — arxiv
- [Finding a zero-day RCE in Zoom's custom video codec](https://mrbruh.com/zoom/) — hn
- [Unprivileged users can hijack TCP ports on Linux kernels since 4.11](https://www.openwall.com/lists/oss-security/2026/12/07/3) — hn
- [Fortra Revokes All Current Cobalt Strike License Keys After Reported AI-Driven Cyberattack](https://thehackernews.com/2026/12/fortra-revokes-all-current-cobalt.html) — blog
- [Stolen HashiCorp release keys put Terraform and Vault users at risk](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) — hn
- [Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — hn
- [They are vibecoding in the field](https://fig.blue/posts/they-are-vibecoding-in-the-field/) — hn
- [CISA Warns of Critical Microsoft Exchange Flaw Hackers Are Exploiting to Target Email Accounts](https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html) — blog
- [Updates to our Usage Policy and cyber safeguards for cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis) — hn
- [Microsoft December 2026 Patch Tuesday fixes 1,541 flaws, four zero days](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/) — blog
- [Local LLM development is here?](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/) — hn
- [Vega](https://www.nianticspatial.com/blog/vega) — hn
- [AARP takes systems offline over AI-related security concerns](https://www.bleepingcomputer.com/news/security/aarp-takes-systems-offline-over-ai-related-security-concerns/) — blog
- [Australia Post hacked, data of 5M customers accessed](https://www.nine.com.au/australia-news/australia-post-hack-cyber-security-incident-5-million-customers-20261208-p61kve.html) — hn
- [On Donald Knuth’s lecture “Claude and The Art of Computer Programming”](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) — hn
- [What Learned KV-Cache Compensation Actually Repairs](https://arxiv.org/abs/2612.11620v1) — arxiv
- [Nestlé investigates cyberattack claimed by two hacking groups](https://www.bleepingcomputer.com/news/security/nestl-investigates-cyberattack-claimed-by-two-hacking-groups/) — blog
- [When There Is No Patch: Five Layers an MSP Needs Against Zero-Day Attacks](https://www.bleepingcomputer.com/news/security/when-there-is-no-patch-five-layers-an-msp-needs-against-zero-day-attacks/) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-09.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
