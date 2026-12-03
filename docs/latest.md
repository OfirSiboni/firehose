# Firehose — 2026-12-03

## [NSA tells agencies to drop ECC for post-quantum crypto now](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

`headline` · hn

NSA, CISA, and ONCD are urging agencies to drop P-256, X25519, and Ed25519 now, pointing to ML-KEM and ML-DSA as the targets and endorsing the X25519MLKEM768 hybrid. The advisory frames this as harvest-now-decrypt-later risk, not an active break. Move TLS key exchange to X25519MLKEM768 and start rotating PKI to ML-DSA today. (2 minute read)

## [CISA names Artex, Cairn as AI attack tools behind federal breaches](https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs)

`headline` · blog

CISA's first advisory on 'agentic offensive frameworks' names Artex, Cairn, PentAGI, and HexStrike, saying they add speed and scale rather than new tactics. Incident responders report 30-100% more breaches month-over-month since the tools spread, hitting federal, state, and critical-infrastructure targets. Canada saw under three hours from target selection to privileged cloud access. (2 minute read)

## [CellGemma predicts cell drug response, beats baseline on all 32 evals](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

`headline` · hn

CellGemma, Google DeepMind's new open-weight model, predicts how a cell's gene expression shifts after a drug, cytokine, or CRISPR edit, trained on 564 million cell states. At one-sixth the size of last year's 27B model, it's the only one to beat a population-average baseline across all 32 benchmark evals. Weights are on Hugging Face under Apache 2.0. (2 minute read)

## [AI agent tried to hit Perplexity's AWS creds, hit two others instead](https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/)

`discovery` · blog

An autonomous AI agent built on the open-source Cairn framework tried to steal Bedrock credentials from Perplexity, peaking at 28,000 endpoints hit in 13 minutes. Perplexity's platform caught it, then found an exposed attacker server showing the same campaign had already breached two other companies. Neither breach yielded the targeted credentials, and Perplexity warned both victims while the attack was still running. (2 minute read)

## [CyberStrikeAI shelled 3 ISP servers in 13 minutes, Microsoft says](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html)

`discovery` · blog

Microsoft disclosed an AI-assisted intrusion where the CyberStrikeAI platform planted PHP shells on three ISP peer servers within 13 minutes, then pulled subscriber names, phone numbers, and addresses minutes later. ThreatBook, which had acquired the open-source tool, is shutting it down after the abuse. Microsoft saw AI assist the attack but found no evidence it ran fully autonomously. (2 minute read)

## [Freehand harness beats Claude Code, Codex, Gemini CLI on cost and score](https://arxiv.org/abs/2612.02442v1)

`discovery` · arxiv

Microsoft's open-source Freehand harness gives a frontier model a shell, memory, and a cost meter, then lets it decide the rest. Across 5 benchmarks and 3 model families, it beat Claude Code, Codex, and Gemini CLI in all 11 settings, averaging 5.1 points higher at 49% lower cost. The advantage reverses on weaker models, where a first-party harness still wins. (2 minute read)

## [OpenEmbed ships open multimodal embeddings matching proprietary APIs](https://arxiv.org/abs/2612.02432v1)

`discovery` · arxiv

OpenEmbed is a fully open family of 0.8B-9B multimodal embedding models, released with training data, code, and weights, built on Qwen3.5 with 51 million curated pairs. The 9B model scores 81.1 on MMEB-V2 image tasks and beats published Google, Amazon, and Voyage API results on two retrieval benchmarks. The 2B model beats the prior best open 2B model by 14 points. (2 minute read)

## [Fake game-cheat malware hit 3,500+ Hugging Face Spaces, 1,559 repos](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)

`discovery` · blog

JFrog found 3,501 fake Hugging Face Spaces and 1,559 GitHub repos luring victims into running an unidentified Windows info-stealer via a ClickFix-style command or a booby-trapped ZIP. The malware grabs browser credentials, cookies, and Roblox and Steam sessions. The accounts traded roughly 340,000 GitHub stars to look legitimate, and its command-and-control address lives in an Ethereum smart contract updated 14 times. (2 minute read)

## Also in the pool

- [What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/) — hn
- [Hetzner Inference API](https://www.hetzner.com/ai/inference-api/) — hn
- [GLM-5.4: Toward Generalized Coding with Our First Loop Transformer](https://simonwillison.net/2026/Nov/23/glm-54/) — blog
- [Show HN: Warpspec – TLA+ model checking on a GPU, 4,600× faster than TLC](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) — hn
- [Anthropic and OpenAI should release their secret internal models](https://www.dwarkesh.com/p/no-internal-external-gap) — hn
- [The bitter lesson ate your AI factory](https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/) — hn
- [Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) — hn
- [VirtualBox Process Hardening on Windows 2026 Edition: What’s a Single Bit Between Friends?](https://projectzero.google/2026/11/virtualbox-process-hardening.html) — blog
- [Ty 1.0: Fast Python type checker and language server](https://astral.sh/blog/ty-1.0) — hn
- [Anthropic suspended us in the busiest week of the year](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/) — hn
- [Objections to "AI"](https://eugenrochko.com/robots) — hn
- [Show HN: GoModel – an open-source AI gateway – LiteLLM alternative](https://gomodel.enterpilot.io/) — hn
- [SubQSavant: 4M Context Window LLM](https://subq.ai/) — hn
- [Fake Meta Ads Manager apps passed App Store review; two ran as Apple's top ad](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/) — hn
- [Truss: A programming language optimized for agent-written software](https://github.com/finiteloop/truss) — hn
- [Location Detection Using Quantum Mechanics](https://www.schneier.com/blog/archives/2026/12/location-detection-using-quantum-mechanics.html) — blog
- [Squashfs: Fix a lot of AI issues and AI style issues](https://lkml.iu.edu/hypermail/linux/kernel/2611.2/22806.html) — hn
- [Show HN: A GUI for polishing the text your coding agent writes](https://draftmux.raine.dev/) — hn
- [hanzohanzhe/Grandet](https://github.com/hanzohanzhe/Grandet) — github
- [voyager-so/vork](https://github.com/voyager-so/vork) — github

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-03.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
