# Firehose — 2026-12-20

## [Anthropic blocks next Opus from LLM pretraining work](https://www.anthropic.com/news/expanding-safeguards-ai-research)

`headline` · hn

Anthropic's next Opus model will refuse to help with LLM pretraining data, tokenizers, architectures, optimizers, or scaling at any size, falling back to an earlier model by default for blocked requests. RL and most kernel work aren't restricted yet. The change delayed Anthropic's next pretraining run by over six weeks, with coding and honesty scores unchanged within noise. (3 minute read)

## [Google's SpannerCG cuts coding-agent token use up to 50%](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner)

`discovery` · hn

Google's open-source SpannerCG indexes a repo as a queryable graph in Spanner, replacing an agent's grep-and-file-read code search with graph queries for exact slices and call chains. Internal A/B tests cut up to 50% of tokens and 65% of tool calls, and it plugs into Claude Code, Codex, and Antigravity. Index once in CI, and every developer's agent benefits. (3 minute read)

## [TrnRT serves 1M-token GLM-5.3 on a single Trainium2 box](https://github.com/RunanywhereAI/trnrt)

`discovery` · github

TrnRT is an open-source inference engine that serves GLM-5.3-Flash with 1M-token context on a single AWS Trainium2 instance, using fused NKI megakernels that cut the batch-8 decode step from 32.2ms to 24ms. On OpenAI-compatible endpoints it claims 1.6-5.2x the tokens-per-dollar of H100/H200 at high concurrency, though it loses to H200 below 24 users. Benchmarks are vendor-run and not independently audited. (3 minute read)

## [Fake fixes on Codex, Claude Code GitHub issues push malware](https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/)

`discovery` · blog

Attackers are replying to GitHub issues in OpenAI's Codex and Anthropic's Claude Code repos with fake fixes that trick users into running a PowerShell command, installing malware. The same tactic has appeared on issues across dozens of other open-source projects. Treat any issue-thread "fix" asking you to run a shell command as suspect before pasting it. (2 minute read)

## [OpenAI measures how much human oversight actually catches](https://openai.com/index/human-oversight-of-ai-research)

`discovery` · blog

OpenAI is measuring how often researchers can actually catch the decisions Codex makes while designing its own experiments, the same week Anthropic restricted Claude from assisting with frontier pretraining research over oversight concerns. (1 minute read)

## [Three bugs found in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/)

`discovery` · hn

A formally verified parser for Anthropic's new Rattle language still rejects three classes of valid programs, including an attribute hint before a char literal and a trait named after the contract keyword \`spec\`. A Hacker News user built the real compiler and reproduced all three. Verification proves the parser matches its spec, not that the spec matches what its authors intended. (3 minute read)

## [Redis breach hits signing key after GitHub account hijack](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key)

`headline` · hn

An attacker who hijacked two Redis engineers' GitHub accounts pushed 27 commits across nine-plus public repos running secret-dumping Actions workflows, and copied backup data from 26 customer databases. Redis rotated the APT/RPM signing key apt-get checks on Debian and Ubuntu as a precaution, which broke Docker and CI pipelines pinned to the old key. If you pin that key, update it now. (3 minute read)

## [OpenAI and Etched tune a Kimi-K3 kernel for custom silicon](https://openai.com/index/faster-inference-with-etched)

`discovery` · blog

OpenAI tuned a custom inference kernel for Etched's chip to run Kimi-K3 near its estimated performance ceiling, as part of a broader push from better models toward faster inference. (1 minute read)

## Also in the pool

- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — github
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) — github
- [Run Gemma 4 faster on desktop with new LiteRT accelerators](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) — hn
- [Next-token prediction in 0.76 milliseconds on a single CPU core](https://arxiv.org/abs/2612.28930) — hn
- [Five Fake Meta Muse Apps on Apple's App Store Hijack Facebook Accounts Despite 2FA](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html) — blog
- [Running Qwen4-35B-A3B on a 12 GB GPU with full coding quality](https://blog.jetbrains.com/junie/2026/12/qwen4-35b-junie-local/) — hn
- [SSHush – a policy-aware SSH agent](https://sshu.sh/) — hn
- [Major US retailers pull AI chatbot toys after troubling consumer tests](https://apnews.com/article/toys-artificial-intelligence-chatbots-amazon-walmart-136f07eec327f3bedce3e30873ad2bfc) — hn
- [Anna's Archive Torrent Swarm Triage](https://project-elyx.github.io/ATor/) — hn
- [Side-channel attack could leak 1Password vault data to any site](https://www.bleepingcomputer.com/news/security/side-channel-attack-could-leak-1password-vault-data-to-any-site/) — blog
- [Concurrency in the Linux IP stack using RSS and IP fragmentation](https://projectzero.google/2026/12/linux-ip-concurrency.html) — blog
- [Hackers Exploit Eight Mitel MiCollab and MiVoice Flaws, Including Critical RCE Bugs](https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html) — blog
- [Manifold Open-Sources Chicane to Help Defend Against AI-Powered Attacks](https://www.manifold.security/blog/chicane-open-source-web-decoy) — hn
- [New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks](https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html) — blog
- [Qodo reviews code 1.5x as fast with 50% fewer tokens](https://openai.com/business/customer-stories/qodo) — blog
- [Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers](https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html) — blog
- [Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code](https://news.ycombinator.com/item?id=50968353) — hn
- [Don't pay Claude API rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) — hn
- [Swarmholler: Search Anna's Archive and other book and paper catalogs offline](https://github.com/emberian/swarmholler) — hn
- [PiSKuit: WPA2/WPA3 Bypasses (and More) on GL.iNet's Fixed Mediatek Driver](https://subjective.work/blog/piskuit/en.html) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-20.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
