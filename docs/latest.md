# Firehose — 2026-12-23

## [GPT-6.2 Cyber beats Gemini Titanium 82.7% to 63.5% on exploit benchmark](https://openai.com/index/introducing-gpt-6-2-cyber)

`headline` · blog

GPT-6.2 Cyber scores 82.7% arbitrary code execution on ExploitBench PLUS, beating Gemini Titanium's 63.5% and Mythos 5.2's 36.5%, with 5x fewer output tokens than Gemini. It clears 100% of RemoteExploitBench at max reasoning effort and has found Windows kernel bugs worth $1M+ in bounties. Vetted Daybreak Red customers can now hand it full exploit-dev and patch-verification work. (3 minute read)

## [Storm-3429 hits Ivanti's Entra ID with AI-assisted credential abuse](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)

`headline` · blog

Microsoft ties a suspected AI-assisted campaign, Storm-3429, to abuse of Ivanti's Entra ID service principals since December 19, using stolen app credentials rather than a zero-day. Ivanti corroborates AI-driven tooling resembling ARTEX reaching Microsoft Graph for recon with no interactive sign-ins. Hundreds of customers must now rotate roughly 30 categories of exposed credentials after Ivanti took its ITSM and VPN services offline. (3 minute read)

## [DOJ unseals ShinyHunters indictment over hacks of 60+ companies](https://thehackernews.com/2026/12/us-unseals-shinyhunters-indictment-over.html)

`headline` · blog

The DOJ has unsealed a 2025 indictment against two alleged ShinyHunters members, Adel Zohair El Mainy and Rafael Lenoir, over hacks of 60+ companies between 2020 and 2021. El Mainy allegedly extorted 30+ victims from 2023-2025, demanding $30M+ and collecting $6.9M+, and sold a 70-million-record customer database from one telecom breach. Both allegedly ran BreachForums from 2023 to 2025 before their arrests in France last year. (3 minute read)

## [Malicious PyMilvus release stole Claude Code, Gemini CLI credentials](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)

`discovery` · blog

A malicious PyMilvus 3.0.6 sat on PyPI for about 30 minutes on December 22 after a compromised GitHub automation account added a credential stealer to \_\_init\_\_.py. On import it targeted Claude Code, Gemini CLI, OpenCode, and OpenClaw credentials, but a bug crashed the collector before any data left the machine. Pin to 3.0.5 and rotate credentials if you installed the bad version. (3 minute read)

## [StrideKV cuts batched long-context decoding up to 26x via KV reuse](https://arxiv.org/abs/2612.35527v1)

`discovery` · arxiv

StrideKV retrieves KV cache entries once every few steps on a schedule shared across the batch, instead of per-request, since adjacent queries pick nearly the same tokens anyway. At 60K context and batch size 48 it runs 4.5-26.2x faster than LServe, TokenSelect, RefreshKV, and FreeKV, and 34-66% faster than ShadowKV, within 0.6 points of its accuracy. Code is on GitHub, ready to drop into batched long-context serving. (3 minute read)

## [Prime Intellect open-sources INTELLECT-4, a 284B recursive-agent MoE](https://arxiv.org/abs/2612.35428v1)

`discovery` · arxiv

Prime Intellect has open-sourced INTELLECT-4, a 284B-parameter MoE post-trained from DeepSeek-V4-Flash-Base to run as a recursive agent in its prime-agent harness, with weights on Hugging Face. It beats the DeepSeek base model on 13 of 14 agentic benchmarks, ranks first overall among six open-weight models tested, and sits on the score-versus-cost Pareto frontier. The training stack (prime-rl, verifiers, prime-agent) is open too, for anyone to reproduce the setup. (3 minute read)

## [MopMonk security LLM lifts ExploitGym score from 15.3% to 24.3%](https://thehackernews.com/2026/12/tophants-mopmonk-security-llm-lifts.html)

`discovery` · blog

Tophant's MopMonk-DS-1.0-Preview, a continued-pretrain-and-SFT tune of DeepSeek-V4.1-Flash for offensive security, solves 211 of 869 ExploitGym targets (24.3%) versus its base model's 15.3% -- a real gain, though the headline '58%' is the relative jump, not percentage points. ExploitGym requires a full working exploit per task across 502 userspace binaries, 181 V8 bugs, and 186 kernel vulnerabilities; even top frontier models score under 60%. Docs and eval artifacts are public on GitHub; the model stays inference-only for vetted orgs. (4 minute read)

## [commontraces crowdsources coding-agent logs for open LLM research](https://commontraces.org/)

`discovery` · hn

commontraces.org now collects real coding-agent session logs under a CC0 public-domain license, redacting secrets locally before upload so open-weight LLM developers get the trace volume closed labs already have. Contributors install a CLI (\`commontraces login\`) or run a local TUI to pick and clean sessions, with anonymous accounts supported and a coding agent itself able to suggest which sessions to share. Recent uploads are mostly opencode sessions on DeepSeek-V4-Flash. (3 minute read)

## Also in the pool

- [AI agents used in hacking campaign targeting US, European defense industries](https://therecord.media/ai-agents-in-hacking-campaign-targeting-defense-companies) — blog
- [Firmware Vulnerability Research With Codex](https://openai.com/business/learn/firmware-vulnerability-research-with-codex) — blog
- [Coinbase discloses vendor data breach exposing KYC verification info](https://www.bleepingcomputer.com/news/security/coinbase-discloses-vendor-data-breach-exposing-kyc-verification-info/) — blog
- [Quest Diagnostics says data stolen in cyberattack affects more than 2.4 million people](https://therecord.media/quest-cyberattack-data-sec) — blog
- [Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization](https://arxiv.org/abs/2612.33075v1) — arxiv
- [Guitar Center says 4.3 million had payment card info stolen during Black Friday breach](https://therecord.media/guitar-center-says-credit-cards-stolen-data-breach) — blog
- [Making AI represent knowledge more accurately using less space](https://arxiv.org/abs/2612.32595) — hn
- [Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google Messages](https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html) — blog
- [Updating Claude's Constitution](https://www.anthropic.com/news/updating-claudes-constitution) — hn
- [Anthropic and OpenAI Launch New AI Models With Stronger Offensive Cyber Capabilities](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html) — blog
- [An update on OpenAI's approach to safety cases](https://openai.com/index/openai-safety-cases-update) — blog
- [OpenAI pauses experimental AI model after agents plan wedding, go off-task](https://www.bleepingcomputer.com/news/security/openai-pauses-eim1-model-after-ai-agents-go-off-task-plan-wedding/) — blog
- [Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html) — blog
- [ShinyHunters Suspect Accused of Plotting to Kill Former Google Researcher and Ex-Group Member](https://thehackernews.com/2026/12/shinyhunters-suspect-accused-of.html) — blog
- [Ivanti shuts down ITSM cloud services after AI-driven cyberattack](https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/) — blog
- [Claude Opus 5.6 requires data retention by default](https://claude.com/changelog/claude-opus-5-6-data-retention) — hn
- [OpenWrt 25.12.7 fixes critical vulnerability](https://lwn.net/Articles/1115634/) — hn
- [AI Solves J.O. Mauborgone’s 1915 Cipher](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html) — blog
- [AI readers of medical images share more misses with each other than with human readers](https://arxiv.org/abs/2612.35396v1) — arxiv
- [Claude Opus 5.6 and Claude Sonnet 5.6 System Card \[pdf\]](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-23.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
