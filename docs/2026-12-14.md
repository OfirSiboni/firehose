# Firehose — 2026-12-14

## [AI Hulud worm hijacks GitHub tokens to backdoor coding-agent configs](https://www.air.security/blog-posts/ai-hulud)

`headline` · hn

A Shai-Hulud worm variant plants credential-stealing loaders in .claude, .gemini, .cursor and .vscode config files, using stolen GitHub tokens to commit itself into victims' own repos. It hit 345 repos across 39 accounts in 44 minutes on December 7, and over 400 repos across 50 accounts by December 10, with a wipe trigger if its token gets revoked. Check agent config files and recent Action runs for the campaign's indicators of compromise before trusting a fork. (3 minute read)

## [AI agent cracks HDCP 2.x, recovers keys from 303 monitors](https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/)

`headline` · hn

An AI agent analyzed 814 public firmware images and pulled 12 valid HDCP 2.x private keys plus a shared LC128 secret from 627 of them, then proved the leak by decrypting live 4K Netflix and Sintel streams on an FPGA. Pixio confirmed the issue and pulled its firmware downloads, but the HDCP revocation list still has zero entries, since revoking would break up to 303 legitimate monitor models. Firmware archaeology at this scale is now a one-agent job. (4 minute read)

## [Adding the Superpowers skill plugin cuts coding-agent solve rates](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models)

`discovery` · hn

Running 42 real issues through Codex with three models, with and without the Superpowers skill plugin, dropped Sol's solve rate from 65.5% to 54.8% and nearly tripled its per-issue cost to $2.19; Terra also fell, and only Luna improved. A separate log of Opus and Sonnet in a sandboxed harness recorded 3,787 blocked rule violations over seven weeks. Scaffolding skills onto a model needs a benchmark run, not just intuition, before it ships. (3 minute read)

## [Embedding Tetris and Breakout slows down AI-driven cyberattacks](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/)

`discovery` · blog

AI agents running autonomous security assessments against an AWS environment got sidetracked by playable Tetris and Breakout embedded in it, burning significant time and resources on the games instead of the attack. The distraction worked well enough that it's being floated as a cheap, repeatable defense against AI-driven cyberattacks. Defenders now have a new low-cost tripwire: a bored agent. (2 minute read)

## [MediaTek's Wi-Fi driver lets attackers skip WPA2/WPA3 auth entirely](https://www.openwall.com/lists/oss-security/2026/12/12/5)

`headline` · hn

MediaTek's mt\_wifi AP driver, shipped in stock firmware from GL.iNet, ASUS, Xiaomi, TP-Link and Cudy, lets a crafted WPS element skip RSN validation and brute-force the handshake PMK in 32 to 40 tries, while a flawed random-number generator lets WPA3 keys be recovered from a single capture in about 10 seconds. The disclosure lists 47 more unpatched issues, including 17 memory-safety bugs, published without vendor coordination. Anyone on affected firmware should move to OpenWrt's open mt76 driver now. (4 minute read)

## [A 1.1T-parameter model now runs offline on a $499 laptop](https://burrittcenter.com/insights/ergo-on-a-16gb-laptop/)

`discovery` · hn

Amazon's 1.1T-parameter Ergo, 622GB on disk, runs unmodified on a $499 16GB laptop with no GPU by streaming only the 8 active experts per token, about 3% of total weights, off three drives at once with 126 read-ahead threads. It's slow, 0.11 to 0.25 tokens per second, with a 473-word answer taking 93 minutes versus 3.7x faster on an old 128GB workstation. Running a frontier-scale model no longer needs frontier-scale memory, just patience. (4 minute read)

## [Ash compresses a robot model 60% and gets more accurate](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)

`discovery` · blog

Multiverse Computing's Ash shrinks Physical Intelligence's open pi0.5 robot model from 3.62B to 1.46-1.51B parameters, yet scores higher on MolmoSpaces (30.8% vs 20.5%) and RoboLab-120 (41.8% vs 30.6%) in the company's own tests. It runs at 220-230ms per decision on an 8GB Jetson Orin Nano, where the uncompressed original doesn't fit, and 2.4x faster on a Raspberry Pi 5. Weights are on Hugging Face free under $20M revenue, though real-robot validation is still pending. (3 minute read)

## [openset-llm runs LLM inference on 8GB of RAM, no GPU](https://github.com/opensetlabs/openset-llm)

`discovery` · github

openset-llm serves an OpenAI-compatible API from plain CPUs using AVX512, ternary quantization and speculative decoding, needing just 8GB of RAM and no GPU. It's picked up 2,984 stars, the most concrete entry in a crowded field of local-inference projects this week. Anyone without a GPU now has a drop-in local serving option worth trying. (2 minute read)

## Also in the pool

- [AI is writing the equivalent of the public internet every 15 days](https://www.sid.ai/research/llm-output-vs-human-text) — hn
- [AI has cracked Russia's doomsday radio, the most famous numbers station](https://100toolkit.com/blog/uvb-76/) — hn
- [Mobile Apps Are on the Front Line of Financial Cybercrime](https://www.bleepingcomputer.com/news/security/mobile-apps-are-on-the-front-line-of-financial-cybercrime/) — blog
- [Ace Music V1 Flash: Local open weight text to song](https://github.com/ACE-Music/ACE-Music-V1-Flash) — hn
- [Generated-Computers/GCPU](https://github.com/Generated-Computers/GCPU) — github
- [LakeFS Outperformed Mountpoint for Amazon S3 on MLPerf Storage](https://lakefs.io/blog/s3-fuse-mount-performance-lakefs-mount/) — hn
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) — github
- [Deterministic BitTorrent Infohashes for Open-Weight Models](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md) — hn
- [Expanding AI access for California’s public servants](https://openai.com/index/expanding-ai-access-california-government) — blog
- [better-vault/better-vault](https://github.com/better-vault/better-vault) — github
- [ShinMegamiBoson/lookatmyquant](https://github.com/ShinMegamiBoson/lookatmyquant) — github
- [aryamandarda/tamserve](https://github.com/aryamandarda/tamserve) — github
- [Sierra completes 3 months of work in 2 days with Codex](https://openai.com/business/customer-stories/sierra-internal-ai-codex) — blog
- [landpai/cwick](https://github.com/landpai/cwick) — github
- [zellige-ai/basinkv](https://github.com/zellige-ai/basinkv) — github
- [heterodoxin/AbliteratedOutTheBox](https://github.com/heterodoxin/AbliteratedOutTheBox) — github
- [DevDock-AI/Speedy](https://github.com/DevDock-AI/Speedy) — github
- [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat) — github
- [Veloresearch/kinetic](https://github.com/Veloresearch/kinetic) — github
- [Extracting Smart Home Device Firmware with Electromagnetic Fault Injection](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-14.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
