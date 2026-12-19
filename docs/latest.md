# Firehose — 2026-12-19

## [Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/)

`headline` · hn

Running LiveMCPBench 23 times with the same model and judge swung scores from 58% to 77%; changing only the harness moved Claude Sonnet 4.5's SWE-bench Verified Mini score from 34% to 68%. OpenAI dropped SWE-bench Verified after finding 59.4%+ of audited failed-task tests reject valid fixes. Check a benchmark's failing traces before trusting its number. (4 minute read)

## [Anthropic's Rattle Language](https://github.com/anthropics/rattle)

`headline` · hn

Anthropic released Rattle, a dependently-typed language that proves contracts in a companion assistant, AnTT, which holds a checked translation of ~230,000 Lean Mathlib theorems. Its verified zlib decompresses ~1.5x faster than libdeflate, and its x86/Linux model boots to a shell running GCC, Python, nginx and Doom. The repo is unaudited and not meant for deployment. (4 minute read)

## [When the U.S. Military Implemented AI, Civilian Deaths Rose](https://theintercept.com/2026/11/18/ai-strikes-project-maven-civilian-deaths/)

`discovery` · hn

Airwars logged 64 alleged U.S. strikes in Somalia in the two years before Project Maven's computer vision went live, versus 153 after. Civilian deaths rose from at least 25 to at least 79, and the harm rate climbed from about 1-in-7 strikes to over 1-in-5. Early Maven models reportedly scored under 30% detection accuracy in new terrain. (3 minute read)

## [107\.9 tok/s on One RTX 3090 With Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp)

`discovery` · hn

chonk.cpp patches llama.cpp to run a 95B-parameter MoE (Mistral 5 Nano) on one RTX 3090 at 107.9 tok/s, 2.45x over stock llama.cpp on the same hardware. It layers GPU expert caching, async PCIe prefetch and speculative decoding, at a quantization cost of +0.17% perplexity versus BF16. A 95B model now runs at usable speed on a single consumer GPU. (3 minute read)

## [1Password Autofill Leaked Names, Emails and Partial Card Numbers](https://www.terra.security/blog/1leak-1password-autofill-leak)

`headline` · hn

A timing side-channel let any webpage measure 1Password's autofill-menu height to binary-search saved entries character by character, recovering 3 cards' first/last 4 digits in about 15 seconds. The card-digit leak was fixed Dec 1 and the name leak Dec 15; the email leak is still on by default. Turn off autofill suggestions for emails and usernames manually. (3 minute read)

## [Pangram Bounty Claimed](https://www.pangram.com/blog/false-positive-bounty-update-2026)

`discovery` · hn

Pangram offered $2,500 for a pre-2021 human text over 750 words scored 75%+ AI; the winner found one via a 2020 Google Drive folder of early-2000s hypnosis transcripts, after scanning 214 million words of fiction and 34.6 million Common Crawl pages the usual way first. Pangram's false-positive rate above 50 words stays near 1 in 10,000. (2 minute read)

## [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

`headline` · hn

Gemini Helium matches predecessor Hydrogen's top intelligence score while using 40%+ fewer output tokens, and cuts successful indirect-prompt-injection attacks to 1.3% from 3.7% on Gray Swan's benchmark. It also saw about 3x fewer successful biological red-team attacks. Pricing is $1.50/M input and $7.50/M output tokens with a 1M-token context window. (2 minute read)

## [GPT-Live-1.2 Adds Full-Duplex Video](https://openai.com/index/introducing-gpt-live-1-2/)

`headline` · hn

GPT-Live-1.2 adds full-duplex video to ChatGPT's voice mode, processing camera or shared-screen frames while listening and speaking in real time. It beat or tied every other model on 4 of 5 video benchmarks and 4 of 5 voice benchmarks, and adds a speech\_eagerness API parameter to tune latency. ChatGPT now has 41 voices across 11 languages. (2 minute read)

## Also in the pool

- [AI Used to Recover Shredded Documents](https://www.schneier.com/blog/archives/2026/12/ai-used-to-recover-shredded-documents.html) — blog
- [Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html) — blog
- [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) — hn
- [Technical analysis of the November 2026 security incident](https://1password.com/blog/security-incident-technical-analysis-nov-2026) — hn
- [Unshredding the Epstein Files](https://thijs.net/posts/epstein-files-unshredded) — hn
- [Adding segmentation and text-free pointing to vLLM for Molmo 3](https://huggingface.co/blog/allenai/molmo3-vllm) — blog
- [Open-source ~30 MB Go alternative to OpenAI Skydive](https://github.com/web-casa/divemakeup) — hn
- [AlphaFold Kinome: Mapping the internal wiring of the cell](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) — blog
- [Testing ubiquitous binary formats, Part 1: zlib(s)](https://projectzero.google/2026/12/ubiquitous-binary-zlib.html) — blog
- [Critical ServiceNow AI Platform Bug Exploited in Attacks Allows Unauthenticated Code Execution](https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html) — blog
- [How to Prove Your AI Guardrails Stop Real Attacks](https://thehackernews.com/2026/12/how-to-prove-your-ai-guardrails-stop.html) — blog
- [British tax agency was hacked and never told 8.5M people their data was stolen](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) — blog
- [More than 20 brands hit in 10 days as Britain’s Christmas cyber breach wave spreads](https://therecord.media/british-brands-report-wave-of-christmas-breaches) — blog
- [I resigned from Google today. I ran the AI interpretability team for 3 years](https://twitter.com/NeelNanda5/status/2134011578966216936) — hn
- [DHS Software Used to Find Noncitizen Voters Had a 22% False Positive Rate](https://www.techdirt.com/2026/12/18/dhs-software-used-to-find-noncitizen-voters-had-a-22-false-positive-rate/) — hn
- [Run Gemma 4 faster on desktop with new LiteRT accelerators](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) — hn
- [Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer) — hn
- [Redis confirms GitHub breach: Hijacked accounts hit signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) — hn
- [From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched) — blog
- [Keycloak authentication bypass/account takeover vulnerability](https://nvd.nist.gov/vuln/detail/cve-2026-127227) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-19.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
