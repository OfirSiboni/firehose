# Firehose — 2026-12-28

## [Intel's D270 hits 2,119 tok/s serving Qwen4-35B before the chip even ships](https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html)

`discovery` · hn

Intel's unreleased GPU D270 decoded Qwen4-35B-A3B at 2,119 tok/s with 64 concurrent requests on vLLM and SGLang, backed by an MXFP4 KV cache holding ~3x the tokens of BF16. MTP acceptance ran 53-60% across both stacks. Anyone evaluating non-Nvidia inference hardware now has a real throughput number to benchmark against, ahead of the card's actual release. (3 minute read)

## [Gemini now refuses requests that would help crack encryption](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)

`headline` · hn

Google now blocks Gemini (Carbon and Neon) from requests that would weaken widely-used cryptography, citing the Dec 2 NSA/CISA/ONCD advisory on post-quantum migration. Its usage policy now explicitly bans using its models to reduce cryptographic security, while defensive work, education, and formal-proof use stay permitted. Security teams keep access for hardening and PQC migration; cryptanalysis-adjacent requests get blocked outright. (4 minute read)

## [LookAtMyQuant quantizes models by sensitivity score, not bit-width](https://github.com/ShinMegamiBoson/lookatmyquant)

`discovery` · github

LookAtMyQuant compiles models to a size budget via per-piece sensitivity scoring (KL divergence from full precision) instead of one blanket bit-width, plus lossless speculative decoding with small drafters. An 11.0GB Gemma 4 26B-A4B build scores 75.0% vs 78.3% full precision; a 3.6GB Qwen3.5-4B build hits 1,175.7 tok/s on an H100. Anyone fitting a model on one GPU or phone now has a working compiler and checkpoints to start from. (4 minute read)

## [Week-two usage, not launch week, predicts whether a model sticks](https://jeremycai.com/writing/new-model-decay)

`discovery` · hn

One engineer logged his own model usage across 18 releases: week-2 share predicts week-4 share far better than week-1 does (r=0.90 vs 0.45). 17 of 18 models were tried within 3 days of release, but only 5 still handled a fifth of his work by week 4, and the median model kept just 10% of its peak share after two weeks. Judge a launch by its week-two usage, not week-one hype. (5 minute read)

## [Proxmox VE bug lets a container console user become root on the host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root)

`headline` · hn

A CVSS 9.9 integer overflow in Proxmox VE's spiceterm lets anyone with container console access (the built-in PVEVMUser role) corrupt memory and run commands as root on the host, via an oversized SPICE screen-resize request. The bug dates to a 2013 change and is fixed in spiceterm 3.4.3 for Proxmox VE 9; VE 8 has no fix. No public exploit exists yet, so patch now before one does. (4 minute read)

## [US AI compute set to grow 5.7x by 2028](https://www.apollo.com/wealth/insights-news/insights/daily-spark/us-ai-compute-to-more-than-quintuple-by-2028)

`headline` · hn

US AI data-center compute is projected to rise 5.7x, from 13 million to 74 million H100-equivalent-years, between 2026 and 2028, per Apollo's chief economist using Epoch AI's data-center timelines. Installed capacity grows more slowly, about 3.4x, from 17 million to 58 million H100e, as new facilities come online through 2028. Plan infrastructure and pricing expectations around that gap between cumulative compute and installed capacity. (2 minute read)

## [Nvidia's AI chips now use 6-9% of world EUV capacity, up from 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share)

`discovery` · hn

Nvidia's AI chips now consume 6-9% of the world's EUV lithography capacity, up from about 1% in 2023, per Epoch AI. That's the clearest single number yet on how much the AI buildout is bending chip manufacturing capacity away from everything else. Anyone forecasting chip supply or pricing now has a concrete share to track quarter over quarter. (2 minute read)

## [llama.blood's 3.92x speedup claim is a best-case number, not typical](https://github.com/Heman10x-NGU/llama.blood)

`discovery` · github

llama.blood rewrites llama.cpp's serving layer to share one prompt's KV cache across up to 8 agents, written in an obscure language called Blood. Its headline 3.92x claim is the best-case HTTP setup (16 agents, H100); the engine-only speedup for the same test is a more modest 1.31x, and llama.cpp still beats it 1.4-1.6x on Qwen3 32B by the project's own numbers. Treat 3.92x as a ceiling, not a typical gain. (4 minute read)

## Also in the pool

- [WorldFlow – Large-scale Text-to-Video Generation in Representation Space](https://tianxingwu.github.io/pages/WorldFlow/) — hn
- [oy-ai/konyok](https://github.com/oy-ai/konyok) — github
- [US bill would require identity checks to download certain AI models](https://www.biometricupdate.com/202612/us-bill-would-require-identity-checks-to-download-certain-ai-models) — hn
- [opensetlabs/openset-llm](https://github.com/opensetlabs/openset-llm) — github
- [brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning](https://github.com/brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning) — github
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) — github
- [aryamandarda/tamserve](https://github.com/aryamandarda/tamserve) — github
- [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) — github
- [mankidev/antialgorithm](https://github.com/mankidev/antialgorithm) — github
- [Popular Torrent Site EZTV Hacked, TV Shows Replaced with Windows Malware](https://torrentfreak.com/popular-torrent-site-eztv-hacked-tv-shows-replaced-with-windows-malware/) — hn
- [OSAI Defense](https://osaidefense.org/) — hn
- [future-agi/omega](https://github.com/future-agi/omega) — github
- [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) — github
- [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) — github
- [German voice actors who fear being dubbed out of existence by AI](https://www.bbc.com/news/articles/c3rrr5gdreveo) — hn
- [If AI is so good, why is no one using it?](https://www.theguardian.com/technology/2026/dec/26/artificial-intelligence-economy) — hn
- [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) — github
- [expo/exact](https://github.com/expo/exact) — github
- [Japan's word of the year is 'gyurareru', a term for losing your job to AI](https://www.nippon.com/en/articles/-/58275) — hn
- [Why you should still hire human engineers](https://www.seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers/) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-28.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
