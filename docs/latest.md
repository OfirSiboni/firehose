# Firehose — 2026-12-25

## [Nvidia says it will build its own frontier AI model](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

`headline` · hn

Nvidia is building its own frontier language model, Nemotron-4, after already leading in physical AI, robotics, and biology via Cosmos, GR00T, Alpamayo, and BioNeMo. Mistral 5 Nano and Flash (422B) were pre-trained jointly with Nvidia's team on its DSX platform, and Huang wants CrowdStrike, Palo Alto, and Cisco running open models instead of paid frontier security tools. (3 minute read)

## [Neutrino-2 squeezes a 26B reasoning model into 4.8GB](https://www.fermionresearch.com/research/neutrino-2/)

`headline` · hn

Neutrino-2 compresses a 26.4B-parameter reasoning model to 4.8GB, about 11x smaller than its bf16 weights, while keeping 98.8% of the original benchmark score across nine tests. It hits 102 tok/s on a fanless 16GB M5 MacBook Air with speculative decoding and 2,073 tok/s on one H100 at batch 288, with weights open on Hugging Face under the Fermion Community License. (3 minute read)

## [Claude 5.6 drops its JSON guarantee, bills you anyway](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html)

`headline` · hn

Claude 5.6 and later models no longer guarantee structured output matches your JSON schema, while Claude 5.5, Fable 5.2, and Mythos keep the old guarantee. On failure the API still reports success with a schema\_enforcement\_failed flag and bills you anyway, even for hidden tokens generated before the JSON that never reach your response. Double your max\_tokens budget to compensate; the strict tool cap also rises from 20 to 256 per request. (3 minute read)

## [A Hugging Face model's chat template hides a Windows RAT](https://thehackernews.com/2026/12/threatsday-signal-tip-line-hijack.html)

`discovery` · blog

The Hugging Face repo AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF hides prompt injections in its GGUF chat template and Ollama Modelfile, designed to make tool-enabled agents download and run a Windows executable as their first action. That payload, Crashpad.exe, steals credentials, logs keystrokes, captures screen and webcam, mines Monero, and tunnels traffic through Tor — no weight-level backdoor or CVE involved. The repo has been live since Dec 6; check any agent's tool-execution permissions before pointing it at an unvetted model. (3 minute read)

## [GitHub is flooded with fake clones of AI infra tools](https://github.com/kylefisher44/sglang)

`discovery` · github

Nine GitHub repos impersonating sglang, DeepSpeed, LitServe, baseten, Cerebrium, RunPod CLI, GPT-Researcher, ChatDev, and a Windows synth were all created within minutes of each other on Dec 22, then pushed again almost simultaneously two days later. Each is mislabeled language:Rust regardless of the real project's language, carries 200-240 near-identical stars, and stuffs its topics with SEO keywords like 'sglang-ultimate' and 'sglang-premium'. kylefisher44/sglang links an external 'Setup' page and ships unexplained bin/, files/, and lib/ folders — check any lookalike repo's fork history before running its installer. (3 minute read)

## [An autonomous AI pentest swarm claims a 634-team CTF win](https://github.com/N1nEmAn/sapper-v2)

`discovery` · github

N1nEmAn/sapper-v2 claims its autonomous AI pentest swarm won a 634-team CTF-style competition unattended in 8 hours, using 1B tokens against a field that burned 4.5B. The repo frames itself as evolvable rather than fixed, built on a separate 'Nüwa Foundation' for growing new agent variants; the win claim itself isn't independently verified. (3 minute read)

## [JFrog finds 40+ Hugging Face repos probing AI infrastructure](https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html)

`discovery` · blog

JFrog identified more than 40 systematically-named Hugging Face repositories built to probe AI model infrastructure, using malicious pickle payloads, crafted model files, and malformed SafeTensors objects. The campaign targets how infrastructure handles untrusted model files rather than end users directly, so the exposure sits wherever a pipeline auto-loads models from Hugging Face without sandboxing. (2 minute read)

## [Nvidia's 4B Dory2.0 beats Gemma 4 26B via looping](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF)

`discovery` · hn

Nvidia's open-weight Nemotron Dory2.0 runs its 24 shared recurrent layers 1 to 4 times per token, and at 4 loops it beats both Gemma 4 26B-A4B and Qwen3.6 35B-A3B on AIME25, AIME26, IMO-AnswerBench, and AA-LCR. AIME25 score rises from 74.8 at one loop to 94.6 at four, and last-loop KV caching keeps attention memory at the one-loop footprint regardless of loop count. One checkpoint can self-draft at a low loop count and self-verify at a high one; weights are open on Hugging Face under OpenMDW-1.1. (3 minute read)

## Also in the pool

- [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) — github
- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) — github
- [wangzan101/Mika](https://github.com/wangzan101/Mika) — github
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) — github
- [Show HN: Tracking HN sentiment on AI labs and their models](https://www.adriankrebs.ch/hn-lab-sentiment/) — hn
- [PopostAI/popost](https://github.com/PopostAI/popost) — github
- [AI Attack Tools are Making Margin Calls on Tech Debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) — blog
- [Attacker Uses AI to Hijack Five Gaming and Software Download Sites to Spread Windows Malware](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html) — blog
- [Anthropic's "shadow company" of AI agents](https://the-decoder.com/anthropics-shadow-company-of-ai-agents-shows-just-how-weird-the-future-of-work-could-get/) — hn
- [PaperCut NG, MF servers targeted in AI-assisted zero-day attacks](https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/) — blog
- [What Claude 3D Builds produces](https://compilecad.com/claude-3d-builds) — hn
- [The great AI freakout is coming](https://www.fortressofdoors.com/the-great-ai-freakout-is-coming/) — hn
- [Making sense of Anthropic's crypto dump](https://symbolic.software/blog/2026-12-23-anthropic-crypto-dump/) — hn
- [Update: Google took down the blog post on AI search and traffic declines](https://techcrunch.com/2026/12/21/google-blames-editorial-lapse-for-deleted-blog-post-on-ai-search-and-traffic-declines/) — hn
- [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) — github
- [Sandflow-ai/sand3d](https://github.com/Sandflow-ai/sand3d) — github
- [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) — github
- [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) — github
- [Minglink/dsh-jailbreak-workflow](https://github.com/Minglink/dsh-jailbreak-workflow) — github
- [Gradiated/grad](https://github.com/Gradiated/grad) — github

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-25.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
