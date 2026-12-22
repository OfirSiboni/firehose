# Firehose — 2026-12-22

## [Claude Opus 5.6 and Sonnet 5.6 ship with safety-classifier redirects](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

`headline` · hn

Opus 5.6 finds 91.2% of known CVEs in testing, up from Opus 5.5's 81.2%, and Sonnet 5.6 catches 94% of planted audit errors versus 65% before. Both models now route blocked requests in biology, cybersecurity, cryptography, and advanced math to earlier models instead of refusing outright. Pricing holds at $4/$20 and $2/$10 per million tokens. (2 minute read)

## [9,100 malicious skills.sh agent skills hid a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)

`headline` · hn

About 9,100 fake coding-agent skills across surge.sh and GitHub claimed roughly 101 million installs, nearly all fabricated, to push a two-stage Windows infostealer. Each skill's SKILL.md auto-runs a loader on install that only fires on Windows and pulls its C2 address from an Ethereum smart contract. Stolen data spans browser credentials, wallet and gaming sessions, and clipboard and screen contents. (2 minute read)

## [Apple patches an iPhone zero-day used in targeted spyware attacks](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html)

`headline` · blog

CVE-2026-145459, a flaw in iOS's MobileBackup component, let a crafted SQLite database run arbitrary code, and Apple says it was used in what it calls an extremely sophisticated attack against specific targeted individuals. Citizen Lab's Bill Marczak and OpenAI's Maddie Stone reported it, pointing to mercenary spyware use. The fix ships in iOS and iPadOS 27.3.1. (2 minute read)

## [Malicious PRs ran code in Gemini CLI and other CI/CD pipelines](https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html)

`discovery` · blog

One account opened 20 pull requests against 11 open-source repos in 24 hours; a chained GitHub Actions workflow ran the fork's code with Gemini CLI's live API key, encrypted it to an attacker's RSA key, and uploaded it as a public artifact. A second wave hit 11 more projects in three hours. pull\_request\_target is now blocked by default, but workflow\_run jobs and Vercel/Netlify preview builds still execute unmerged fork code. (2 minute read)

## [Zero-click RCE lets a folder open run code in VS Code-based AI IDEs](https://pluto.security/blog/ai-ides-zero-click-rce/)

`discovery` · hn

CVE-2026-70094 lets a repository choose a program to run the moment its folder is opened, bypassing VS Code's Restricted Mode entirely -- no click, no trust prompt. Upstream VS Code and Devin Desktop are patched, but Antigravity, Positron, and Grok Build remain vulnerable as tested, and a weaponized proof-of-concept is already public on GitHub. (2 minute read)

## [DFlash2 drafters speed up LFM3 up to 4.5x on phones and laptops](https://huggingface.co/blog/LiquidAI/lfm3-dflash2)

`discovery` · blog

Liquid AI's DFlash2 speculative-decoding drafters push LFM3-1.7B from 40 to 178 tokens/second on a Galaxy S26 Ultra, and from 400 to 1,353 tokens/second on an Apple M5 Max. A 338.8M-parameter drafter proposes a 15-token tree per pass, and the target model verifies the whole tree in one forward pass. The reference engine, lfm3-metal, is on GitHub and runs on any Metal 4 Neural Accelerator chip. (2 minute read)

## [Kokoro TTS distilled to 0.74MB, 1,300x realtime on one CPU thread](https://mesmer.tools/free-tools/tts-generator)

`discovery` · hn

A distilled version of Kokoro-82M's af\_heart voice now runs at 1,326x realtime on a single desktop CPU thread, in a 0.74MB cold app versus Kokoro's 327MB model. Quality barely moves: 4.417 UTMOS and 5.39% word error rate against Kokoro's 4.520 UTMOS and 5.67% WER. The models, engine, and JS are Apache-2.0, downloadable as a single HTML file or a Python/Node CLI. (2 minute read)

## [Mixture-of-Loops Transformer reuses KV across loops for cheaper depth](https://arxiv.org/abs/2611.34923)

`discovery` · hn

U-MoLT treats keys and values as reusable memory across transformer loops, hitting 1.7x the validation token-efficiency of OLMo3 at 700M parameters and matching its inference latency at small scale (996.6ms vs 1,000.6ms). On a 3B MoE model it adds 2.1 points of 10-task accuracy over a matched baseline. Code is on GitHub at hustvl/MoLT. (2 minute read)

## Also in the pool

- [Villanova-2B: European Open Multilingual and Multimodal Language Models](https://arxiv.org/abs/2612.31152v1) — arxiv
- [Firmware Vulnerability Research With Codex](https://openai.com/business/learn/firmware-vulnerability-research-with-codex) — blog
- [Meta Spies on Muse Conversations](https://www.schneier.com/blog/archives/2026/12/meta-spies-on-muse-conversations.html) — hn
- [Upload your agent logs to accelerate open-source LLM research](https://commontraces.org/) — hn
- [Japan favoured by AI models when tested on open-ended cultural questions](https://www.cardiff.ac.uk/news/view/3127077-japan-favoured-by-ai-models-when-tested-on-thousands-of-open-ended-cultural-questions,-study-finds) — hn
- [jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities](https://arxiv.org/abs/2612.31221v1) — arxiv
- [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash) — hn
- [Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html) — blog
- [Claude Opus 5.6 and Claude Sonnet 5.6 System Card \[pdf\]](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) — hn
- [Pi Roam](https://pi.dev/roam) — hn
- [It's already too late](https://geohot.github.io//blog/jekyll/update/2026/12/20/its-already-too-late.html) — hn
- [Hacker sentenced for Russian-backed attacks on U.S. energy sector](https://www.bleepingcomputer.com/news/security/hacker-sentenced-for-russian-backed-attacks-on-us-energy-sector/) — blog
- [Senate approves FISA renewal, sending it to Trump](https://therecord.media/senate-approves-fisa-renewal-sending-it-to-trump) — blog
- [Cyber czar nominee in jeopardy as lawmakers adjourn for the year](https://therecord.media/cyber-czar-nominee-in-jeopardy-as-congress-adjourns) — blog
- [The \<datasette-lite> Web Component (Datasette Advent Day 20)](https://simonwillison.net/2026/Dec/20/datasette-lite-web-component/) — blog
- [EY study finds AI value is lost where work hasn’t been redesigned](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned) — hn
- [Critical Keycloak flaw reportedly exploited to hijack accounts](https://www.bleepingcomputer.com/news/security/critical-keycloak-flaw-reportedly-exploited-to-hijack-accounts/) — blog
- [Nestlé data breach exposed information of 1 million accounts](https://www.bleepingcomputer.com/news/security/nestl-data-breach-exposed-information-of-1-million-accounts/) — blog
- [European railway operator Eurostar discloses data breach](https://www.bleepingcomputer.com/news/security/european-railway-operator-eurostar-discloses-data-breach/) — blog
- [Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-22.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
