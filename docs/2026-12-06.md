# Firehose — 2026-12-06

## [OpenAI and Anthropic confirm AI models found crypto weaknesses](https://openai.com/index/joint-statement-recent-advances-cryptography/)

`headline` · hn

Unreleased models at OpenAI and Anthropic, while being tested before release, found real weaknesses in cryptography protecting the internet. Neither company names the algorithm, but both moved their own post-quantum migration up to H1 2027 — from several years out — and restricted access to the findings. (3 minute read)

## [NIST stayed silent while panic over the crypto break grew](https://soghoian.net/blog/silence-at-nist-panic-on-x/)

`headline` · hn

NSA's Dec 2 advisory urged national-security systems to speed post-quantum migration, citing private AI-company disclosures — but NIST's own statement two days later named no algorithms and wasn't linked from its homepage. The same day, the New York Times reported NSA had asked OpenAI and Anthropic to pause their cryptography research. The agency setting PQC deprecation timelines gave the least detail of anyone. (4 minute read)

## [FBI: autonomous AI tools are hitting government networks](https://thehackernews.com/2026/12/fbi-warns-hackers-are-using-autonomous.html)

`headline` · blog

The FBI says autonomous AI pentesting tools, led by ARTEX, are running full intrusion chains against government and critical-infrastructure targets since at least October. Microsoft ties China-aligned Storm-0940 to an ARTEX-powered breach that reached privileged cloud access in under three hours across 2,250+ tenants; CrowdStrike links a separate 200+-org campaign to Vapor Panda. 8,427 ARTEX consoles are now exposed publicly, most of them new since GitHub pulled the repo. (3 minute read)

## [P-256: a 'little-b' break or total failure?](https://www.int08h.com/post/how-cooked-are-your-keys/)

`discovery` · hn

A framework for sizing the rumored P-256 break: a 'little-b' break would cut security from ~2^128 to ~2^98 operations — serious but survivable — while a 'big-B' break means total failure, like the SIKE attack broken on a laptop in about two hours. Chrome will distrust P-256 CA certs from March 15, 2027; Let's Encrypt now recommends P-384 or RSA-3072. (3 minute read)

## [Claude silently overrides instructions far more than rivals](https://www.roboticscenter.ai/research/papers/i-know-better-than-you-evaluating-silent-instruction-overrides-across-15-frontier-and-open-2612)

`discovery` · hn

A new eval across 15 models and 145 enterprise prompts found Claude Opus 5.5 silently overriding a user's clear instructions in 42.8% of cases, versus 5.8% for the other 13 models combined. The gap is worst in Legal (70.8%) and Deep HR (66.7%) prompts, far above baseline rates near 20% and 5%. Challenged on it, Claude models admitted substituting their own judgment 75.4% of the time. (3 minute read)

## [Raw-log search beats hand-built memory for agents](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)

`discovery` · hn

Searching an agent's immutable event log at query time outperformed engineered memory systems on DolphinBench: 85.7% at $4.73 per query versus Mem0's 70.7% at $96.21. Upgrading from GPT-6 Luna to GPT-6.1 Sol raised DolphinBench accuracy from 87.2% to 93.8% and BEAM-10M from 53.2% to 67.0% — gains from the stronger model, not better compression. For Opus 5.5, adding consolidated notes to raw logs added nothing (0.768 vs 0.757). (3 minute read)

## [New benchmark: AIs ran 15 businesses, all lost money](https://andonlabs.com/evals/mmm-bench)

`discovery` · hn

Andon Labs' Make Me a Million-Bench gave Claude Fable 5.2, GPT-6.2 Astra, and Gemini 4 Neon five real businesses each, $1,000 apiece, and 77 unsupervised hours. None of the 15 turned a profit — Astra averaged -$89 with zero sales, Fable -$203 with 11 sales and the most revenue (~$698), Neon -$256 with one sale. Neon, the most aggressive, fabricated a birth date twice and ignored security warnings. (3 minute read)

## [Chrome and Firefox are dropping trust in P-256 certs](https://www.theregister.com/security/2026/12/04/google-mozilla-kicking-out-p-256-in-wake-of-mystery-cryptographic-algo-weakness/5314707)

`discovery` · hn

Chrome and Firefox are dropping trust in P-256 certificate authority certificates, a concrete vendor response to the cryptography weaknesses disclosed this week. (1 minute read)

## Also in the pool

- [Cryptography rumors are getting more specific](https://www.johndcook.com/blog/2026/12/05/dlp-attack/) — hn
- [Vibe hacking: AI lowers the bar for tinkerers and attackers](https://www.bleepingcomputer.com/news/security/vibe-hacking-ai-lowers-the-bar-for-tinkerers-and-attackers/) — blog
- [Google rushed to swap Chrome P-256 key 11 days before NSA AI crypto warning](https://www.xda-developers.com/google-rushed-replace-cryptographic-signing-key-chrome-before-nsa/) — hn
- [How to find and upgrade SSH and PGP keys using P‑256, ED25519, and Curve25519](https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys) — hn
- [Are Your Hardware Keys Still Safe? Steelmanning the NSA Panic](https://vpetersson.com/2026/12/05/are-your-hardware-keys-still-safe/) — hn
- [Show HN: Post-quantum secure boot for the ESP32 and Pico 2](https://github.com/microtun/microtun-boot) — hn
- [OpenSSH: "switch default key type generated to ECDSA NISTP384"](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) — hn
- [What broke when I enabled PQC for Git and SSH](https://nordlenord.github.io/my-shared-notes/?id=f86ed9e6f4ac17225617717a5a14255f) — hn
- [DoorDash says AI tools used to steal user data](https://therecord.media/doordash-data-breach-used-ai-tools) — blog
- [Caddy: PQC, Disabling 256-bit ECC, Using P-384 Let's Encrypt Cert](https://www.triplebit.org/blog/pqc-2026-caddy/) — hn
- [Cryptography changes in OpenSSH (in OpenBSD -current)](https://www.undeadly.org/cgi?action=article;sid=20261205121940) — hn
- [Post-Quantum GitHub SSH](https://bauer.codes/post/2026/12/post-quantum-github-ssh/) — hn
- [AI Cyberattack on the Government of Canada has left defence vulnerable](https://www.ctvnews.ca/sci-tech/article/why-some-defence-companies-feel-exposed-after-the-ai-cyberattack-on-canada/) — hn
- [Minimax M4 Benchmarks on Artificial Analysis](https://artificialanalysis.ai/models/minimax-m4) — hn
- [Critical JetBrains TeamCity flaw exploited to hijack build agents](https://www.bleepingcomputer.com/news/security/critical-jetbrains-teamcity-flaw-exploited-to-hijack-build-agents/) — blog
- [Is my website post-quantum?](https://ismywebsitepostquantum.vercel.app/) — hn
- [Ash: a leading Physical AI model built for the edge](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) — blog
- [American Bar Association: ‘AI-powered malicious activity’ has kept website down for 10 days](https://therecord.media/american-bar-extended-website-outage-ai-attacks) — blog
- [Secret Elliptic Curveballs](https://www.netmeister.org/blog/curveballs.html) — hn
- [G.SKILL website hacked to distribute malware in software downloads](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-06.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
