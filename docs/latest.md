# Firehose — 2026-12-24

## [Anthropic's OSS Scanner has patched 21,337 open-source flaws](https://www.anthropic.com/research/oss-scanner-dec-2026)

`headline` · hn

Anthropic's OSS Scanner has driven 21,337 patched vulnerabilities across 594 open-source projects since October, including 36% of 12,253 high- or critical-severity reports. A December review found 99 of 100 critical findings valid, and Claude-written patches were reverted about 11x less often than maintainer-written ones. Maintainers now get a vetted fix with almost every report, not just a bug list. (4 minute read)

## [METR found Anthropic's agent controls bypassed 85% of the time](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)

`headline` · hn

METR's red team got past both of Anthropic's production blocking classifiers in 85% of 861 rogue-deployment attempts, while async human review caught none of them. Median detection latency ran about 19 hours; patching one exploit cut its success rate to 0%, but the team recovered it to 99.5% within two hours. Blocking classifiers alone can't catch a motivated internal agent. (4 minute read)

## [Inferrax runs a 95B MoE model in 23 GiB on Apple Silicon](https://github.com/erfanzar/inferrex)

`discovery` · hn

Inferrax, a new open-source Rust and Metal 4.1 engine, runs a 95B-parameter MoE model in 23 GiB at about 91 tokens/second on an M5 Max, versus 42.62 GiB for the same model in MLX. On Qwen4-35B-A3B it hits 275 tokens/second with speculative decoding, 2.2x MLX's baseline. Large MoE models now fit in far less Mac memory than before. (4 minute read)

## [GLM-5.4 ships 754B open weights on a new Loop Transformer](https://huggingface.co/zai-org/GLM-5.4)

`headline` · hn

zai-org released GLM-5.4's 754B-parameter weights on Hugging Face, its first flagship model built on a new 'Loop Transformer' architecture rather than a standard transformer stack. The model card claims intelligence comparable to 2-3 trillion parameter models but gives no benchmark numbers to back it up. Anyone wanting to test the new architecture can now download the weights directly. (4 minute read)

## [PyMilvus's own release pipeline shipped an AI-credential stealer](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)

`discovery` · blog

A malicious PyMilvus 3.0.6 release, pushed through the project's own PyPI Trusted Publishing pipeline, stayed live for about 30 minutes before removal. The stealer targeted Claude Code, Gemini CLI, OpenCode, and OpenClaw credentials, but a bug in its collection code crashed it before any data went out. Anyone running pymilvus should pin to 3.0.5 and rotate exposed credentials. (4 minute read)

## [Two security flaws found in PewDiePie's Odysseus AI workspace](https://www.endorlabs.com/learn/bro-your-ai-is-leaking-we-found-two-security-vulnerabilities-in-pewdiepies-odysseus-ai-workspace)

`discovery` · hn

Odysseus's scheduled check-ins feed untrusted RSS, calendar, and MCP content into an agent with full shell and email access — a critical flaw (GHSA-hgm4-3pg8-wf52) that lets outside content plant instructions the agent may follow. A second, moderate flaw lets LLM-set document titles inject raw HTML across shared documents. The fix shipped December 16, only in an interim build; stable remains affected. (4 minute read)

## [ServiceNow warns of exploited AI Platform zero-day](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/)

`headline` · blog

ServiceNow has disclosed a zero-day vulnerability in its AI Platform that attackers are actively exploiting, though further technical details were not available at publication. (1 minute read)

## [Mechanistic compression hits 62x on ARC-AGI, 14x on Qwen4](https://www.doubleai.com/research/compression-and-mechanistic-intervention)

`discovery` · hn

Mechanistically compressing a 19M-parameter transformer into a 305K-parameter neuro-symbolic model cut parameters 62x while scoring 74.38% on ARC-AGI-1, versus 3.62% for plain KL distillation at the same size. The same approach shrank Qwen4-35B-A3B 14.2x in parameters and about 4x in HBM use, doubling decode speed within 5% of baseline accuracy. The ARC model's code is public; the Qwen results aren't. (4 minute read)

## Also in the pool

- [Disproof of a Flagship Hypothesis Leaves Computer Scientists Reeling](https://www.quantamagazine.org/disproof-of-a-flagship-hypothesis-leaves-computer-scientists-reeling-20261221/) — hn
- [Neon vs. Opus: we measured what benchmarks can't tell you](https://devin.ai/blog/neon-vs-opus) — hn
- [Vercel removes 9,100 malicious AI skills stealing Windows credentials](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/) — blog
- [Claude Opus 5.6 requires data retention by default](https://claude.com/changelog/claude-opus-5-6-data-retention) — hn
- [Claude 5.6 kills guaranteed JSON outputs and bills you when it fails](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) — hn
- [W3C Security incident of 19–20 December 2026](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/) — hn
- [Cyberattack forces Japan's Suntory to halt alcohol, food shipments](https://japannews.yomiuri.co.jp/business/companies/20261211-363556/) — hn
- [Chinese espionage op. has compromised The Intercept's confidential tip platform](https://www.hewa.is/articles/2026/12/21/chinese-cyber-espionage-operation-targeted-us-journalists.html) — hn
- [Guitar Center says 4.3 million had payment card info stolen during Black Friday breach](https://therecord.media/guitar-center-says-credit-cards-stolen-data-breach) — blog
- [Insurance giant Sompo warns of breach exposing 27.6 million records](https://www.bleepingcomputer.com/news/security/insurance-giant-sompo-warns-of-breach-exposing-276-million-records/) — blog
- [AI Recovers Typing from Audio](https://www.schneier.com/blog/archives/2026/12/ai-recovers-typing-from-audio.html) — blog
- [Attacker Uses AI to Hijack Five Gaming and Software Download Sites to Spread Windows Malware](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html) — blog
- [Firecracker vs. GVisor for AI Agent Sandboxes](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes) — hn
- [Beating optimized CUDA with ordinary Rust](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) — hn
- [PurpAgent: Integrating Security Reasoning into Coding Agents](https://arxiv.org/abs/2612.37651v1) — arxiv
- [How Meesho lets AI clear low-risk pull requests](https://openai.com/business/customer-stories/meesho-code-review-codex) — blog
- [Ash drives a real robot arm from an 8 GB Jetson, with skills learned in simulation](https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm) — blog
- [Auditors Got a Peek Inside Anthropic. They Came Away Spooked](https://www.theatlantic.com/technology/2026/12/metr-anthropic-audit/689943/) — hn
- [Forgejo repo on Codeberg potentially compromised](https://codeberg.org/forgejo/forgejo/commit/c22889bd39944392f81d00c0c02f348f86350047) — hn
- [Moonshot Kimi 3.2 Flash](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-24.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
