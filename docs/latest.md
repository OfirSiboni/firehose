# Firehose — 2026-11-30

## [Unconfirmed Anthropic cryptanalysis claim spawns a review body](https://twitter.com/AndrewCurran_/status/2127127873802911864)

`headline` · hn

A tweet claims Anthropic made a major advance in theoretical cryptanalysis. Within days, 21 cryptographers including Dan Boneh, Nadia Heninger, and Matthew Green formed the Cryptography Incident Review Group, and a workshop renamed a panel from "Understanding the Anthropic results" to "Discussion." No primary source has confirmed what, if anything, broke. (1 minute read)

## [Genie 4 adds real-time audio and live world edits](https://deepmind.google/blog/genie-4-is-now-available/)

`headline` · blog

DeepMind's Genie 4 world model now ships with real-time native audio tied to the generated scene, and lets users edit a running world mid-session with new prompts. Genie 3 stays available alongside it. Access is limited to Google AI Ultra subscribers, with Pro users on a waitlist. (1 minute read)

## [AI agents backdoor VLMs by editing weights directly](https://arxiv.org/abs/2611.27425)

`discovery` · hn

Researchers used Claude Opus 5.5 and Mythos 5.2 to backdoor vision-language models by editing weights directly, skipping training or gradient optimization entirely. The attack, TrojanMaxxing, hit 93-100% success on content-moderation tasks and 78-100% on OCR. No code or dataset has been released. (2 minute read)

## [Unsecured database exposed nearly 2 billion credentials](https://www.expressvpn.com/research/2billion-credentials-exposed)

`headline` · hn

Researcher Jeremiah Fowler found an unencrypted, publicly accessible database holding nearly 2 billion credential records, 13x larger than his previous 149-million-record find. The data, split across 8,471 country-coded folders, appears to trace back to infostealer malware rather than a single corporate breach. (1 minute read)

## [New GEMM scheme pushes FP64 emulation to 83x](https://arxiv.org/abs/2609.37693)

`discovery` · hn

A Hoefler-group paper unifies low-precision emulation of FP64 math across INT8, FP8, FP6, and FP4, picking moduli that minimize GEMM count for a given format. Their new FP6 and FP4 schemes beat prior GEMM counts and ran up to 83x faster than native FP64 on Blackwell B300 GPUs. No code has been released yet. (3 minute read)

## [Antigravity billed custom agents 4x per token, then reverted](https://github.com/google-antigravity/antigravity-cli/issues/1890)

`discovery` · hn

Google's Antigravity CLI v1.5.17 quietly billed custom agents roughly 4x the quota per token of the default agent, cutting the quota cost per weekly percentage point from about $6 to $1.50. A maintainer called it intentional anti-abuse, then reverted the change days later. (2 minute read)

## [flyx packs a 6x-faster local LLM engine into 50MB](https://github.com/enwove/flyx)

`discovery` · github

flyx is a zero-dependency local inference engine that claims up to 6x faster generation via built-in speculative decoding, hitting 565.5 tok/s on an RTX 5090 running Qwen3.8-27B versus 93.8 tok/s plain. It also claims 1M-token context on 16GB VRAM with 100% needle retrieval at 256K, though none of this is benchmarked against llama.cpp or vLLM. (2 minute read)

## [Perplexity, Cloudflare decision models show China bias, patch cuts it](https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias)

`discovery` · hn

Testing on a 496-pair matched dataset found Perplexity's and Cloudflare's decision models scoring China-related requests 10-16 points more restrictive than matched non-China ones. A patch from Hirundo, which sells it, cut the gap 55-70% while leaving accuracy and safety benchmarks nearly unchanged; the bias traces to the models' shared Qwen base. (2 minute read)

## Also in the pool

- [Show HN: A 52 KB WebAssembly engine that runs Qwen3.5-2B in a browser tab](https://tesseracted.com/experiments-llm-os/) — hn
- [Cryptography Incident Review Group](https://cirg.org/) — hn
- [Claude and I found a dwarf planet candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) — hn
- [Code-driven AI illustrations are more useful than images from dedicated image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) — blog
- [MIT cryptography workshop had a panel on "Understanding the Anthropic results"](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3) — hn
- [GnuPG Warns Critical GPGME Flaw Could Expose App Data via Malicious OpenPGP Keys](https://thehackernews.com/2026/11/gnupg-warns-critical-gpgme-flaw-could.html) — blog
- [Hackers Exploit Critical VMware, Cisco, and Apache Flaws as Espionage Attacks Emerge](https://thehackernews.com/2026/11/hackers-exploit-critical-vmware-cisco.html) — blog
- [Four federal cases trace $974M in Nvidia chips and servers to China](https://ailately.com/articles/chip-smuggling-route-to-china) — hn
- [Post-Quantum Encryption Adoption](https://radar.cloudflare.com/post-quantum) — hn
- [Hackers breach Erlang and Elixir package manager](https://risky.biz/risky-bulletin-hackers-breach-erlang-and-elixir-package-manager/) — hn
- [Q-Dir and DesktopOK Windows utilities compromised to push Python RAT](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/) — blog
- [Elephant in the Server Room: >50% of WordPress Sites Run PHP That's EOL by Jan](https://adamgreenough.net/blog/wordpress-php-versions/) — hn
- [Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) — hn
- [Leaked Gemini API Key Could Lead to Entire Google Account Suspension](https://twitter.com/edandersen/status/2127012038471987306) — hn
- [Silently degrading the model's capabilities is sabotage](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) — hn
- [Evidence Claude silently degrades output, instructed to hide it from the user](https://twitter.com/nixonist/status/2126542374914650114) — hn
- [wangzan101/Mika](https://github.com/wangzan101/Mika) — github
- [The US Lock of the Web: Let's Talk about Let's Encrypt](https://ache.one/notes/the-us-lock-of-the-web) — hn
- [Statement by the Cryptography Incident Review Group](https://cirg.org/statements/1/) — hn
- [Show HN: Fleetlayer – Framework for running many AI agents on multiple machines](https://fleetlayer.ai/) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-11-30.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
