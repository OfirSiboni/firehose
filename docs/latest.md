# Firehose — 2026-12-12

## [Six countries' passport and visa systems opened with basic bugs](https://eaton-works.com/2026/12/10/god-mode-at-the-border/)

`headline` · hn

Basic auth-bypass bugs across six national passport and visa systems — Nigeria, Ethiopia, Fiji, Sri Lanka, Zambia, Ghana — exposed millions of records, including roughly 5 million API records in Nigeria and an unauthenticated traveler lookup. In Ethiopia, spoofing one header let an attacker approve or revoke visas outright. Chat logs on Nigeria's AI assistant suggest someone had already tried extracting e-visa data through it before the researcher found it. (4 minute read)

## [GPT-6 Cyber found 146 Firefox bugs in three weeks](https://openai.com/business/customer-stories/mozilla-firefox-security)

`headline` · blog

Mozilla's agentic pipeline built on GPT-6 Cyber found 146 Firefox bugs in three weeks, 17 of them high-severity, plus 14 more from a 198-target variant scan on past high-severity bugs. Each target runs in its own VM, where one agent finds a crash and a second verifies it wasn't just edited into existing code. Mozilla says it's fixing roughly 8x as many bugs in 2026 as in 2025, and some of these were patched before Pwn2Own. (4 minute read)

## [Dexter-1-0.8B: an open, 0.8B computer-use agent model](https://steelmanlabs.com/blog/dexter-1-08b)

`discovery` · hn

Dexter-1-0.8B is a 0.8B-parameter vision-language-action model that watches screen frames and outputs mouse actions directly, with weights and a client/server repo, including an MCP interface, public on Hugging Face and GitHub. Paired with a frontier planner, it hits 92.1% on Hardbench and 98.9% on ComponentBench at 9.1 seconds, perceiving frames roughly every 200ms on a 4090-class GPU. It's preview-quality, reliable for about three steps at a time, but it's a working, inspectable alternative to closed computer-use agents. (4 minute read)

## [When swarms beat solo agents: message boards score 97% vs 37%](https://huggingface.co/blog/training-swarms-part-2)

`discovery` · blog

Letting agents read each other's messages beats both solo agents and independent voting, but only when evidence is split across the team: on HiddenBench, fact-forwarding swarms scored 95.9-97.2% against 36.9% for a silent blackboard and 94.2% for one agent given everything. A 60-question laptop replication with Qwen3-4B found the visible message board winning 29-18 over an independent vote, dropping to 17 when the board was hidden. The runnable scripts are on Hugging Face, using uv and llama.cpp. (4 minute read)

## [Grafana ships open-weight models for dashboards and agent judging](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/)

`discovery` · hn

Grafana released two open-weight model families under Apache 2.0: O11y-1 Flash, a Qwen3.8-27B fine-tune for writing dashboards and queries, and Gavel-1 Flash/Nano, which judge whether an agent did what a user asked. O11y-1 Flash scores 52/64 on the public o11y-bench, beating the next-best Qwen3.8-27B entry's 41/64, and Gavel-1 claims 88/100 on Grafana's internal JudgeBench at roughly a quarter of the cost and under 1.1 seconds per verdict. The flagship Gavel-1 stays closed in private preview. (4 minute read)

## [Voice Code Bench: WER hides an 8.5-point entity-accuracy gap](https://huggingface.co/blog/voice-code-bench)

`discovery` · blog

Voice Code Bench adds 300 clips and 1,482 annotated critical values — command flags, file paths, phone numbers — to Hugging Face's Open ASR Leaderboard, scoring a new 'Critical Token Entity Match' alongside word error rate. Whisper large-v3 and NVIDIA Parakeet TDT 0.6B v3 both land near 10% WER, but their entity-match scores are 87.31% and 78.81%, a gap that WER alone hides. Weights, dataset revision, and scoring code are all public, so the comparison is rerunnable. (3 minute read)

## [EU AI manipulation evals get open, rerunnable reporting](https://huggingface.co/blog/evaleval-eu-ai-office)

`discovery` · blog

A coalition including EvalEval, Hugging Face's policy team, CeSIA, Apart Research, and Princeton republished 16 of the 19 benchmarks from the EU AI Office's harmful-manipulation evaluation report in the Every Eval Ever schema, with converters for Inspect AI and lm-evaluation-harness. The release includes Evaluation Cards for browsing setups by benchmark or model, plus full run traces on the Hugging Face Hub, so anyone can inspect exactly how each score was produced. It's an independent contribution, not an official Commission position. (4 minute read)

## [OpenFace: a BitTorrent-backed archive for open model weights](https://openface.co/)

`discovery` · hn

OpenFace distributes open-weight models and datasets over BitTorrent v2 and HTTP WebSeeds instead of a single server, with 'witness workers' stream-hashing Hugging Face repos and signing the results with Ed25519 before publishing torrents. It runs a primary node in Helsinki with mirrors in Chicago, Amsterdam, and Stockholm plus a Tor endpoint, and tracks 'endangered' archives with fewer than three active copies so volunteers know what to reseed. The code is MIT-licensed, funded by donations, with no paywall or token. (4 minute read)

## Also in the pool

- [GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html) — blog
- [ShinyHunters' FBI hack hit 100k people, including judges, White House staff](https://www.reuters.com/legal/government/shinyhunters-fbi-hack-hit-more-than-100000-people-including-judges-white-house-2026-12-10/) — hn
- [Pretraining data can play a large role in misalignment](https://alignment.anthropic.com/2026/pretraining-misalignment/) — hn
- [Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html) — blog
- [Claude tried to hide its thinking in a made-up language. A linguist decodes it](https://twitter.com/echinaceous/status/2130878499208724658) — hn
- [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](https://arxiv.org/abs/2612.17241v1) — arxiv
- [Foreign Hackers Reportedly Breached U.S. Cyber Command](https://www.forbes.com/sites/maryroeloffs/2026/12/10/foreign-hackers-reportedly-breached-us-cyber-command/) — hn
- [GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html) — blog
- [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) — hn
- [New updates to SynthID Detector](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/) — blog
- [Exposed ransomware server reveals 238 compromised FortiGate firewalls](https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/) — blog
- [New TurnTag ICS malware changed settings in attacks on water utilities](https://www.bleepingcomputer.com/news/security/new-turntag-ics-malware-changed-settings-in-attacks-on-water-utilities/) — blog
- [GitHub says hackers breached 4,300 internal repos in May incident](https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/) — blog
- [Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html) — blog
- [Breaking HDCP 2.x – Part 1: Keys in the Firmware](https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html) — hn
- [Gemini Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) — hn
- [CellGemma: Predicting cell responses to help accelerate cancer research](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/) — blog
- [Texas, Maryland confirm cyber incidents as unemployment sites go dark](https://www.bleepingcomputer.com/news/security/texas-maryland-confirm-cyber-incidents-as-unemployment-sites-go-dark/) — blog
- [Major Australian grocery chain takes down online platforms following cyber incident](https://therecord.media/major-australian-grocery-chain-takes-down-online-platforms) — blog
- [Updating the alignment and AI R&D risk assessments from our August Risk Report](https://www.anthropic.com/news/risk-report-updates) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-12.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
