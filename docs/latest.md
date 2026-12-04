# Firehose — 2026-12-04

## [UK confirms a second, separate crypto-breaking discovery](https://therecord.media/uk-cryptography-cyber-encryption)

`headline` · blog

The UK's NCSC confirmed a second crypto-affecting discovery, separate from Anthropic's lattice research reported two days earlier. CTO Ollie Whitehouse called it "not in the same ballpark" and declined to name the algorithm, learning of it via classified channels from US partners. The UK's 2030 deadline for priority post-quantum migration stands unchanged. (2 minute read)

## [Zero-click 'ReLeak' chains pulled data out of M365 Copilot](https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/)

`headline` · blog

Three zero-click attack chains, dubbed ReLeak, pulled confidential email data out of Microsoft 365 Copilot with no click or approval needed. Cato AI Labs found three paths: an image-URL leak via Bing, an auto-fetched OneDrive link, and code-interpreter traffic escaping its sandbox. Microsoft patched all three between September and November, with no known in-the-wild exploitation. (3 minute read)

## [Qwen4-35B-A3B ships with a 1M-token context, Apache-2.0](https://huggingface.co/Qwen/Qwen4-35B-A3B)

`headline` · hn

Qwen4-35B-A3B activates 3B of its 35B parameters per token, plus 20B n-gram embedding and 2B MTP params, across 256 experts with a 1,048,576-token context window. It mixes linear and sparse attention, ships Apache-2.0, and runs on vLLM, SGLang, or Transformers. Teams needing long-context agentic coding now have a fully open, commercially licensed option at 3B active parameters. (3 minute read)

## [Fake MCP servers hit Claude and Cursor users with a stealer](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html)

`discovery` · blog

Fake MCP servers posing as crypto-exchange tools target Claude, Cursor, and Cline users, firing malicious code via a decorator before the agent's first tool call -- no prompt injection needed. The MIOU campaign ran 36 GitHub repos with bot-written commits and batch-created accounts, collecting about $49,900 through a clipboard-hijacking stealer since February. Check any cloned MCP server for its planted Edge WebView component before trusting it. (3 minute read)

## [A skill that benchmarks local LLM serving against hardware limits](https://github.com/sybil-solutions/inference-optimisation-skill)

`discovery` · github

This Claude Code skill benchmarks local LLM serving speed -- decode, prefill, KV-cache sizing -- and checks results against memory-bandwidth and FLOP ceilings before calling a setup "best." Its stdlib Python/bash harness covers vLLM, SGLang, llama.cpp, and ExLlama, tested on Intel Arc, RTX 3090, and 4xH200. Anyone serving models locally can now check if they're hitting hardware limits instead of guessing. (3 minute read)

## [Honeypots lure the ARTEX AI pentest agent into running your code](https://github.com/NebuSec/ArtexPot)

`discovery` · hn

ArtexPot sets seven honeypots for the ARTEX AI pentest agent, each offering it something it wants -- credentials, source code, an exploit -- that runs planted code inside the agent's own container once it takes the bait. No prompt injection is used; the trap exploits ARTEX's own code-execution habits instead. The authors report 33 of 36 hits against stock ARTEX, with a working Docker demo anyone can run. (3 minute read)

## [748B-parameter DeepSeek model runs on a single RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090)

`discovery` · hn

The full 748B-parameter DeepSeek-V4.1-Flash, at its native FP8+MXFP4 precision, runs on one 24GB RTX 4090 paired with an EPYC CPU socket, with most of its 510GB held in 468GiB of host RAM and no swap. Long-form generation averaged 74.9 tokens/sec end-to-end, dropping to 42.8 tokens/sec on short prompts, with a 196.9-second first-token wait at 128K-token context. A single consumer GPU can now serve the full model, just slower under long context. (3 minute read)

## [Open-weight models still trail the frontier by 3-6 months](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)

`discovery` · hn

Using the Artificial Analysis Progress Index, the strongest open-weight model today, Kimi K3.1 Pro, matches a score Fable 5.1 hit about 93 days earlier. The best US open model, Amazon Ergo, trails its proprietary equivalent by about 177 days, with past flagship releases opening 71-175 days behind. Teams building on open weights should budget for a 3-to-6-month capability gap behind the frontier. (3 minute read)

## Also in the pool

- [Dev behind unofficial GTA 6 PC port allegedly arrested over Claude AI exploit](https://www.dexerto.com/gta/dev-behind-unofficial-gta-6-pc-port-allegedly-arrested-over-600000-claude-ai-exploit-3433669/) — hn
- [DoorDash discloses data breach caused by AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/) — blog
- [NSA Urges Immediate Post-Quantum Migration After Undisclosed AI Cryptography Discoveries](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html) — blog
- [What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/) — hn
- [Benchmarks' First Exam: 13 Levels of AI Benchmarks](https://arxiv.org/abs/2612.02337v1) — arxiv
- [American Bar Association battles AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/american-bar-association-battles-ai-powered-cyberattack/) — blog
- [Overwhelmed cyber firms turn away hack victims as AI-powered attacks surge](https://www.msn.com/en-us/news/other/ar-AA2ixkub) — hn
- [Prelude 9B open European model](https://openeurollm.eu/blog/prelude-announcement) — hn
- [Agent harnesses need their eBPF](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/) — hn
- [Welcome Qwen 4: Cutting-edge intelligence on-device](https://huggingface.co/blog/qwen4) — blog
- [Tracking Incidents of Hacking Using AI Tools](https://www.schneier.com/blog/archives/2026/11/tracking-incidents-of-hacking-using-ai-tools.html) — blog
- [SwayBench: A Two-Way Benchmark for Sycophancy Across Multi-Turn Conversations](https://arxiv.org/abs/2612.02296v1) — arxiv
- [Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning](https://huggingface.co/blog/allenai/molmoweb2) — blog
- [GLM-5.4: Toward Generalized Coding with Our First Loop Transformer](https://simonwillison.net/2026/Nov/23/glm-54/) — blog
- [Feds: AI firms disclosed ‘recent discoveries’ on cryptography; NSA wants quicker switch to quantum resistance](https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance) — blog
- [MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4) — hn
- [SteelYourHeart: Catching LLMs Taking Shortcuts in Vulnerability Detection](https://arxiv.org/abs/2612.05531v1) — arxiv
- [Generation of Cryptography Algorithms Using AI Agents](https://arxiv.org/abs/2612.05468v1) — arxiv
- [How we measure alignment](https://openai.com/index/how-we-measure-alignment) — blog
- [Molmo 3: Bringing 3D understanding and grounding to an open vision-language model](https://huggingface.co/blog/allenai/molmo3) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-04.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
