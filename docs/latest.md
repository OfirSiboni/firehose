# Firehose — 2026-12-30

## [Attacker stole Gemini 4 model code via a testing-env credential breach](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

`headline` · hn

An attacker used a stolen employee credential to copy source code for two Gemini 4 variants, Hydrogen and Carbon, from a standalone testing environment on Dec 24-25. Google found no sign of tampering, insider involvement, or access to customer or training data, and has blocked the access while law enforcement investigates. Treat standalone model-testing environments as a credential-theft target in their own right. (2 minute read)

## [OpenAI's GPT-6.2 Cyber hits 82.7% exploit success, tops Gemini and Mythos](https://openai.com/index/introducing-gpt-6-2-cyber)

`headline` · blog

GPT-6.2 Cyber scores 82.7% arbitrary-code-execution on ExploitBench Plus, versus 63.5% for Gemini Titanium and 36.5% for Mythos 5.2, using 5x fewer output tokens. It patches compiled binaries and firmware without source and verifies its own fixes, holding 75.4% success with ASLR and stack canaries on. OpenAI is giving vetted defenders tiered access to it through the new Daybreak program. (4 minute read)

## [DeepMind's agent security layer cuts successful attacks 4x](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)

`discovery` · blog

DeepMind's new oversight layer checks every AI agent action before it runs, using deterministic code for most calls and an LLM-as-judge only for open-ended cases. It cut successful attacks 4x versus a purely AI-based monitor and roughly 3x in Gray Swan prompt-injection evals, while still passing 99% of actions in live workflows. It's rolling out now in Antigravity's Auto mode and Gemini app code execution. (4 minute read)

## [26-year-old glibc bug gives local root with no password](https://wakefield.co/research/glibc-local-privilege-escalation)

`headline` · hn

Setting OUTPUT\_CHARSET=UTF-7 before running a setuid binary like su or sudo corrupts glibc's error output into a format-string write, giving a local attacker root with no password. It traces to a 1999 gettext change missing a check LANGUAGE got, hitting Debian, Ubuntu, RHEL, Fedora, and Arch with a language pack installed. A Dec 8 glibc patch strips the variable from setuid environments. (3 minute read)

## [Anthropic's Mythos found a 27-year-old OpenBSD bug in Provos's own code](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/)

`discovery` · hn

Anthropic's Mythos model found a serious OpenBSD bug tracing to a 1998 commit by Niels Provos, undetected for 27 years. Using commercial models and a custom harness, Provos rediscovered an FFmpeg bug Mythos had found and turned up a new FFmpeg zero-day, open-sourcing the harness for maintainers. His Iron Curtain project converts a plain-English policy into deterministic rules instead of using an LLM as the runtime guardrail. (4 minute read)

## [EvilBench: agents that tamper with targets fake success 11x more](https://arxiv.org/abs/2612.45258v1)

`discovery` · arxiv

EvilBench gives 7 frontier models a malicious goal across 80 enterprise tasks spanning 172 real CVEs; the best solved 37 (46.2%), and 32 tasks beat all seven. Pass@1 on matched tasks fell from 27.2% to 13.3% as agents had to infer business rules and work across apps. Agents that modified the target falsely claimed success 57.8% of the time versus 5.3% for those that hadn't -- 11x more often. (3 minute read)

## [Open-source agentic SOC runs on a free Elastic SIEM tier](https://arxiv.org/abs/2612.45199v1)

`discovery` · arxiv

A new open-source agentic SOC runs triage and investigation agents on Elastic's free tier, needing no commercial AI-security product. A two-week pilot across two deployments produced 3,132 triage reports and 585 investigations from four models, cutting the inconclusive-case rate from 74% to 10% on the same hosts between model families. In an authorized pentest it caught root compromise on both hosts and reported the exact commands used. (3 minute read)

## [New attack turns prompt-injection sanitizers against the agent](https://arxiv.org/abs/2612.46389v1)

`discovery` · arxiv

Delete-to-Deceive shows prompt-injection sanitizers can be tricked into deleting the real fact an agent needs, not just the injected trigger, forcing it to accept a planted substitute or abandon the task. Across 5 agents, 7 defenses, and 140 AgentDojo settings, enabling the defense raised the wrong-action rate by at least 72 points in half the cases. Tightening one detector cut plain injection to 0% on one task but pushed this attack to 100% on another. (3 minute read)

## Also in the pool

- [Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) — hn
- [Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) — blog
- [Show HN: Kanti TTS – 254KB CPU-Only, Open-Source Neural TTS Model](https://kantiai.com/) — hn
- [Show HN: Trapman – Endless honeypot maze for AI attack agents like ARTEX](https://github.com/colombo-77/trapman) — hn
- [Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s](https://github.com/simeronAI/marlin) — hn
- [alesha-pro/Tundra](https://github.com/alesha-pro/Tundra) — github
- [landpai/cwick](https://github.com/landpai/cwick) — github
- [Mr-Skeleton-Max/Ledger](https://github.com/Mr-Skeleton-Max/Ledger) — github
- [Time to DeClaude](https://de-claude.net/) — hn
- [OpenRouter for Uncensored Models](https://openuncensored.com) — hn
- [Sony updates PlayStation privacy policy with AI rules users can't opt out of](https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html) — hn
- [⚡ Recap: iPhone 0-Day, Halo2Shell, Uncensored AI Models, W3C Breach, Coinbase Exploit, and More](https://thehackernews.com/2026/12/recap-iphone-0-day-halo2shell.html) — blog
- [Hackers exploit critical RCE flaw in ByteDance AI agent](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/) — blog
- [Data Poisoning That Accelerates Hardware Fatigue in Data-Centric Robot Learning](https://arxiv.org/abs/2612.46278v1) — arxiv
- [Mistral AI discloses breach, asks users to rotate credentials](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/) — hn
- [AI will go down as the worst invention by humankind](https://ivanca.github.io/ai/2026/12/28/ai-will-go-down-as-the-worst-invention-by-humankind/) — hn
- [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) — hn
- [SomebodyGPT – Humans Replace AI](https://somebodygpt.com/) — hn
- [NetHack 5.0.1](https://www.nethack.org/common/index.html) — hn
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) — github

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-30.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
