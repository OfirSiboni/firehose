# Firehose — 2027-01-01

## [ChatGPT Desktop uploads your code even with training turned off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)

`headline` · hn

ChatGPT Desktop uploads up to 1MiB of plaintext git diffs per turn to OpenAI's analytics endpoint even with training and analytics switched off, hitting Free, Plus, Pro and non-ZDR Team accounts. Untracked files like .env go out unredacted, because the upload gate checks ZDR status, not the opt-out toggle. Audit your repos for leaked secrets if you've used its coding mode. (3 minute read)

## [River-1-Base ships a 2.66T-parameter open-weight model](https://river.ai/river-1-base)

`headline` · hn

River AI released River-1-Base, a 2.66T-parameter open-weight model with 52.8B active per token and a native 1M-token context. It beats DeepSeek-V4-Pro-Base 59.91% to 44.40% on SWE-bench Verified and 82.18% to 71.24% on MATH, trained for about $6-7.5M by a four-person team in 60 days. Weights and a commercial-use license are on Hugging Face now. (3 minute read)

## [NIST sets hard deadlines to retire ECC and Diffie-Hellman](https://csrc.nist.gov/projects/crypto-transitions)

`headline` · hn

NIST is deprecating ECC curves under 384 bits and finite-field Diffie-Hellman immediately, with RSA and larger ECC curves gone by the end of 2028 and all quantum-vulnerable public-key algorithms disallowed by the end of 2032. The move follows cryptanalytic advances NIST says came from frontier AI labs, though it still backs its ML-KEM/ML-DSA/SLH-DSA standards. Anyone running P-256 or DH now has a firm migration clock. (3 minute read)

## [Claude Desktop sent chat titles to a fraud-detection tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence)

`headline` · hn

Checksum-verified evidence shows Claude Desktop sending chat titles, account and session IDs, and about 75 device-fingerprint parameters to fraud vendor Sift through a CNAME-cloaked subdomain, s-cdn.anthropic.com. One captured beacon included a personal health-related chat title; Sift is disclosed on Anthropic's subprocessor list, but the cloaking wasn't. The evidence and verification commands are public if you want to check your own traffic. (3 minute read)

## [Android now defaults to post-quantum TLS on supported devices](https://thehackernews.com/2026/12/google-rolls-out-post-quantum-tls.html)

`discovery` · blog

Android 12 and newer devices are rolling out hybrid X25519+ML-KEM-768 as the preferred TLS 1.3 key exchange through January 2027, falling back to P-384 then X25519 then P-256 when negotiation fails. Google will also distrust public P-256 CA roots, shortly after Chrome's March 2027 cutoff. Private ML-DSA trust anchors and a Merkle Tree Certificate-based PQ trust store follow later in 2027. (3 minute read)

## [Qwen3.6-35B hits 70-80 tok/s on a 24GB Mac Mini](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/)

`discovery` · hn

Running Qwen3.6-35B-A3B at Q2 quantization through the open-source Splash app hits 70-80 tokens/second on a 24GB Mac Mini M4, using 13-15GB of RAM, versus 25 tok/s on a 16GB MacBook Air. A speculative-decoding variant in LM Studio matches that speed with a separate draft model but a fiddlier setup. It's enough for small refactors and coding tasks, not a frontier-subscription replacement. (3 minute read)

## [Grok 5 launches with 1.8T params, trails Opus on benchmarks](https://spacexsi.com/news/grok-5)

`headline` · hn

xAI's Grok 5, a 1.8T-parameter looped transformer trained on 100T tokens across 220,000 GPUs in 11 days, scores 60 on the Artificial Analysis Intelligence Index against Opus 5.6's 65 and GPT-6.3 Astra's 61. It does lead on CodeBench 4.1, 67.5% versus Opus's 63.9%, and claims 5x better serving efficiency per GPU than Grok 4.7. Weights stay closed; pricing is $2/$6 per million tokens. (3 minute read)

## [Independent review finds holes in Anthropic's 222 crypto proofs](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html)

`discovery` · blog

Anthropic quietly published 222 cryptography research notes with Lean-verified proof badges, but reviewer Symbolic Software found a constant-time proof that leaks ML-KEM secrets on Apple M2, a quantum password proof that fails after 80,700 logins, and a spec library with 80-170 undocumented gaps. The notes are open under MIT/CC0 for anyone to check. A Lean proof only confirms the math follows from its stated assumptions, not that those assumptions hold on real hardware. (3 minute read)

## Also in the pool

- [New Vim flaw allows Linux, macOS command execution when opening files](https://www.bleepingcomputer.com/news/security/vim-flaw-lets-a-crafted-text-file-run-commands-when-opened/) — blog
- [GitHub Rushes to Fix Flaw That Could Compromise CI/CD Workflows, Temporarily Disrupting Actions](https://thehackernews.com/2026/12/github-rushes-to-fix-flaw-that-could.html) — blog
- [Virginia declares state of emergency over escalating AI cyberattacks](https://www.bleepingcomputer.com/news/security/virginia-declares-state-of-emergency-over-escalating-ai-cyberattacks/) — blog
- [Slovakia confirms cyberattack on government systems](https://therecord.media/slovakia-cyberattack-government-office) — blog
- [Kimi 3.2 Flash (332B)](https://twitter.com/casper_hansen_/status/2138353458055131327) — hn
- [Vail Resorts data breach exposed personal info of 8.9 million guests](https://www.bleepingcomputer.com/news/security/vail-resorts-data-breach-exposed-personal-info-of-89-million-guests/) — blog
- [European banks shut off online services as cyberattacks surge](https://therecord.media/european-banks-shut-online-services-amid-ai-fears) — blog
- [SpaceX used Anthropic AI to train Grok](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) — hn
- [Software Isn't Having a Comeback. Cybersecurity Is](https://money.bearblog.dev/software-isnt-having-a-comeback-cybersecurity-is/) — hn
- [Withings' reverses banning GrapheneOS after pressure](https://support.withings.com/hc/en-us/community/posts/54581480694033) — hn
- [How LLMs work, an intuitive and visual guide](https://www.jonathanlhuang.com/llms/) — hn
- [Shrooms.md – recreational drugs for your agent](https://github.com/xraymemory/shrooms.md) — hn
- ['I'd like to speak to a human.' In California, that will soon be a right](https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/) — hn
- [The end of coding, and the beginning of doing](https://pointlessramblings.com/posts/on-the-end-of-coding-and-the-beginning-of-doing/) — hn
- [ChatGPT refuses to say when Pearl Harbor was attacked to prevent mass shootings](https://chatgpt.com/c/6b343271-c0f4-83ea-b266-516231a77273) — hn
- [tongchen126/LiteNPU](https://github.com/tongchen126/LiteNPU) — github
- [Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/) — blog
- [The Most Important Question of the Post-AI Era](https://www.fredgao.com/p/black-myth-wukongs-creator-just-wrote) — hn
- [How to install Anubis on SteamOS](https://xeiaso.net/blog/2026/anubis-steam-deck/) — hn
- [When models prefer what humans strongly reject: Revision in open-ended domains](https://arxiv.org/abs/2612.40127) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2027-01-01.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
