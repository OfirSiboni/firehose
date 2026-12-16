# Firehose — 2026-12-16

## [Zotero's MCP server hijacked via stolen maintainer creds](https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html)

`discovery` · blog

zotero-mcp-server shipped a malicious v0.18.1 on Dec 10 after attackers stole the maintainer's credentials — real risk given 10,000+ weekly downloads and 6,400+ GitHub stars. The payload only fires once an MCP client like Claude Desktop starts the server, so tests never catch it, and the Windows build hides in a fake font to disable AMSI and ETW. Revert to 0.18.0 now. (3 minute read)

## [MacBook motion sensors can read your keystrokes](https://github.com/ds-kimi/keytremor)

`discovery` · hn

keytremor samples a MacBook's accelerometer and gyroscope at 800Hz — no permission prompt required on macOS 26/27 — and decodes the vibrations with a small PyTorch model into typed text. On held-out sessions it recovers 93% of characters, with the first guess correct 70% of the time, against a 3% random baseline. The repo ships two defenses: a sensor-access monitor and a haptic jammer. (3 minute read)

## [ChatGPT's Skydive computer-use agent is 17-26x faster](https://openai.com/index/meet-skydive/)

`headline` · hn

Skydive, OpenAI's new computer-use mode in the ChatGPT desktop app, streams a continuous video feed of the screen instead of polling screenshots. It's 17x faster than prior computer use on the Default tier and 26x on Fastest, finishing OSWorld 2.1 tasks in about 2 minutes versus 11 at similar accuracy. It's rolling out now to Pro and Business Premium users. (2 minute read)

## [Opus 5.5 tops a benchmark built to catch memorized answers](https://github.com/nagisanzenin/ReverseBench)

`discovery` · hn

ReverseBench hides benchmark problems behind opaque IDs and asks 14 frontier models to recite them from memory rather than solve them. Opus 5.5 scored highest at 47.6% (10 of 21), including reciting the answer to a hidden AIME problem it had refused to answer moments earlier. Four flagship models recalled Terminal-Bench setup details 12 for 12, but none recalled canary-guarded reference scripts. (3 minute read)

## [What's actually inside an open-weight model, by the numbers](https://ngrok.com/blog/open-weight-models)

`discovery` · hn

Hugging Face now lists more than 3 million public models, three times as many as two years ago, and over 950,000 are self-labeled derivatives of another model. GLM 5.3 shows why: 753 billion parameters split across 256 experts per layer, 8 active per token, so only about 42 billion actually run per word. Editing just 0.016% of Qwen3.5 0.8B's weights took its MATH-500 score from 7.9% to 48.1%. (3 minute read)

## [DeepSeek's Flash model gets a December refresh](https://api-docs.deepseek.com/zh-cn/updates/)

`headline` · hn

DeepSeek pushed V4.1-Flash-1214, replacing 1017 across the web, app, and API at unchanged pricing, co-trained on both Nvidia GPUs and Huawei's Ascend 950DT chips. It scores 61.1 on Terminal Bench 4.1 and 83.3 on an offline 82-question OSWorld 2.1 subset, with parallel tool calling cutting wait time on agentic tasks. Existing deepseek-flash API calls now hit the new weights automatically. (2 minute read)

## [IBM compiles LLM requests into self-checking programs](https://huggingface.co/blog/ibm-research/programmatic-inference)

`discovery` · blog

IBM Research's Programmatic Inference turns a request into a Python program that runs model calls, checks the output against the request's constraints, and retries only the failed step. A 3B model using it matches a direct 8B model on instruction-following (42.1 vs. 41.0 average score), and the 8B model with it jumps from 48.4 to 53.4 across ten benchmarks. Untrained models fail to produce a working program 68-74% of the time, so the retry logic needs training to pay off. (3 minute read)

## [OXIL squeezes a 1M-token KV cache to 6MB per 1K tokens](https://github.com/zach0028/oxil/blob/main/docs/ARCHITECTURE.md)

`discovery` · hn

OXIL, a Rust and Metal inference engine for Qwen4-35B-A3B, quantizes its KV cache to 4 bits, shrinking it to about 6.2MB per 1,000 tokens, and switches to sparse attention past 131K tokens that reads roughly 0.25% of the cache per token out to a million. Holding a 986K-token session this way takes about 6GB of KV memory, fitting in 43GB of RAM on a 64GB Mac, with cached turns hitting first tokens in about 87ms. (3 minute read)

## Also in the pool

- [Google Antigravity CLI: 287 GB written in ~3.5h for a 25 MB background task log](https://github.com/google-antigravity/antigravity-cli/issues/1641) — hn
- [Minglink/dsh-jailbreak-workflow](https://github.com/Minglink/dsh-jailbreak-workflow) — github
- [Suspected AI Agent Exploits Critical Citrix NetScaler Flaw, Steals Configs in Six-Hour Attack](https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html) — blog
- [US cybersecurity firm Kryptos Logic provided code which powered Predator spyware](https://www.lighthousereports.com/investigation/hidden-exploits/) — hn
- [Show HN: Grad – open-source post-training stack for developers](https://github.com/gradiated/grad) — hn
- [Disrupting Claude's use in a deceptive recruitment operation for Russia's war](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia) — hn
- [AI-powered attack hijacked DEUTZ SerDia updates to push infostealer](https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer/) — blog
- [Akira ransomware disrupted in global takedown of 300 servers, domains](https://www.bleepingcomputer.com/news/security/akira-ransomware-disrupted-in-global-takedown-of-300-servers-domains/) — blog
- [Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g) — hn
- [AI Recovers Typing from Audio](https://www.schneier.com/blog/archives/2026/12/ai-recovers-typing-from-audio.html) — blog
- [Unauthorized access to the information system of France's Ministry of Finance](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/) — hn
- [⚡ Recap: Microsoft IIS 0-Day, iPhone Spyware, Crypto Wallet Implants, Fake AI Tools and More](https://thehackernews.com/2026/12/recap-microsoft-iis-0-day-iphone.html) — blog
- [AI attack tools are making margin calls on tech debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) — hn
- [Healthcare imaging giant RadNet reports multiple AI-backed cyber intrusions](https://therecord.media/radnet-radiology-company-reports-cyberattacks) — blog
- [Ukraine busts call center networks that used deepfakes, dating scams to steal money](https://therecord.media/ukraine-sbu-operation-against-scam-centers) — blog
- [Evidence from Scaling Agents at Anthropic](https://www.anthropic.com/institute/scaling-agents) — hn
- [Barnes & Noble discloses data breach exposing customer info](https://www.bleepingcomputer.com/news/security/barnes-and-noble-discloses-data-breach-exposing-customer-info/) — blog
- [Hackers poison Popup Maker plugin feed to backdoor WordPress websites](https://www.bleepingcomputer.com/news/security/hackers-poison-popup-maker-plugin-feed-to-backdoor-wordpress-websites/) — blog
- [Official Windows Mailbird installer compromised to push malware](https://www.bleepingcomputer.com/news/security/official-windows-mailbird-installer-compromised-to-push-malware/) — blog
- [Deloitte discloses data breach affecting employee payroll info](https://www.bleepingcomputer.com/news/security/deloitte-discloses-data-breach-affecting-employee-payroll-info/) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-16.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
