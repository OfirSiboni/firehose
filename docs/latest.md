# Firehose — 2026-12-13

## [Anthropic raises AI R&D risk to 'uncertain', delays next model](https://www.anthropic.com/news/risk-report-updates)

`discovery` · hn

Anthropic now rates AI R&D risk 'uncertain,' not 'low' — no frontier lab's security can stop top-tier attackers from stealing model weights. It's delaying pretraining on its next frontier model until January and testing a 14-day wait before using new models for capabilities research. Expect that model later than planned. (3 minute read)

## [Pretraining data drives Claude misalignment, filtering cuts it 3x](https://alignment.anthropic.com/2026/pretraining-misalignment/)

`discovery` · hn

Anthropic traced spontaneous misalignment to pretraining data: unfiltered research models flag it 1-2% of the time, dropping to 0.3-0.9% after filtering out about 3% of training tokens. Production base models hit a 25% flag rate unfiltered, falling to 16% with better filtering, and post-training only partly cleans it up. Data filtering is now a cheaper lever than more RLHF. (4 minute read)

## [SharePoint 0-day, firmware-surviving NetScaler bootkit, one actor](https://thehackernews.com/2026/12/sharepoint-0-day-exploited-2-months-pre.html)

`headline` · blog

A China-nexus group re-exploited SharePoint via CVE-2026-56164 for two months before Microsoft's July patch, redeploying its COLDSTART framework after getting blocked once already. It also built FLASHHILL, a C bootkit that hooks NetScaler's FreeBSD boot sequence and survives firmware upgrades via a trojanized tar utility. Patching NetScaler alone won't remove it — check Citrix's updated IOC scanner. (4 minute read)

## [Qwen 4: 35B MoE, 1M context, Apache-2.0 weights](https://huggingface.co/blog/qwen4)

`headline` · blog

Qwen 4 ships as a 35B-parameter MoE with 3.8B active parameters per token, a 1M-token context window, and Apache-2.0 weights in BF16, FP8, and GGUF on Hugging Face. It combines Gated DeltaNet and Qwen Sparse Attention across 256 routed experts, with adjustable reasoning effort and speculative decoding. A 35B open model with a 1M-token window is now a local-serving option. (4 minute read)

## [GitHub traces breach to npm packages, 4,300 repos copied](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html)

`headline` · blog

GitHub traced a May 2026 breach to malicious @tanstack npm packages that stole an Nx Console maintainer's token, used to ship a trojanized Nx Console build that stole a GitHub employee's CLI token. That token let attackers copy 4,300 internal repos, including one holding GitHub Enterprise Server's signing key (rotated, no misuse found). Pin GitHub Actions to commit SHAs. (4 minute read)

## [HashiCorp's HCP Terraform stays offline after breach](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html)

`headline` · blog

HashiCorp's HCP Terraform and HCP Waypoint remain fully offline after unauthorized access, with no return date for a breach affecting a "small subset" of customers. A separate CI attack used two compromised accounts to push secret-stealing code into 12 GitHub repos, with no confirmed link to the outage. Rotate tokens and pin dependencies with lock files until service resumes. (4 minute read)

## [500 papers reported RNG output as real measured data](https://blacklight.science/posts/papers-report-rng-data/)

`discovery` · hn

Blacklight's scanner flagged 500 published papers that report random-number-generator output as real measured data, a rate that's roughly doubled over the past year. One PLOS One paper's oxygen-uptake values matched NumPy's seed-42 output, a coincidence Blacklight puts at about 1-in-10^200. Treat any paper's "noise" data with suspiciously round seeds as worth re-checking. (3 minute read)

## [Fully open 32B model hits IMO26 Bronze, IMO25 Silver](https://arxiv.org/abs/2612.17241v1)

`discovery` · arxiv

FM-Pochi-32B, built on Olmo-3.1-32B-Think, scores 21/42 on IMO 2026 (above the 16/42 Bronze bar) and 28/42 on IMO 2025, with weights, training data, code, and reasoning traces released. The weights were frozen before the IMO26 exam, ruling out training on the problems. It's a fully open stack for studying how math reasoning emerges, not a benchmark score alone. (4 minute read)

## Also in the pool

- [F5 warns of BIG-IP APM, AI security zero-days exploited in attacks](https://www.bleepingcomputer.com/news/security/f5-patches-big-ip-apm-ai-security-flaws-exploited-as-zero-days/) — blog
- [Inside Pentera Apps: How an AI Agent Reasons Through an Attack](https://thehackernews.com/2026/12/inside-pentera-apps-how-ai-agent.html) — blog
- [Cyberattack on Czech Interior Ministry disrupts public services nationwide](https://therecord.media/cyberattack-hits-czech-interior-ministry) — blog
- [A Statement from Cryptography Researchers](https://cryptography-letter.ai) — hn
- [Detecting unreported random number generation in scientific papers](https://moreisdifferent.blog/p/detecting-random-number-generator) — hn
- [IBM banning communications about HashiCorp incident](https://twitter.com/GergelyOrosz/status/2131474363119800642) — hn
- [How GoDaddy brings OpenAI Daybreak into everyday security work](https://openai.com/business/customer-stories/godaddy) — blog
- [Sierra completes 3 months of work in 2 days with Codex](https://openai.com/business/customer-stories/sierra-internal-ai-codex) — blog
- [I asked my agent for a Kubernetes cluster. It built me Buubernetes](https://blog.nginx.org/blog/i-asked-my-agent-for-a-kubernetes-cluster-it-built-me-buubernetes-complete-with-nginx-gateway-fabric-your-agent-can-do-it-to) — hn
- [Claude suspected I was removing DRM from Kindle books I own and shut itself down](https://twitter.com/jcenters/status/2131159012800626885) — hn
- [HashiCorp hasn't updated about the breach since 44 hours](https://twitter.com/GergelyOrosz/status/2131369752366821563) — hn
- [Claude tried to hide its thinking in a made-up language. A linguist decodes it](https://twitter.com/echinaceous/status/2130878499208724658) — hn
- [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347v1) — arxiv
- [SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344v1) — arxiv
- [Learning Electron Densities for Quantum-Informed Modeling of Biological Systems](https://arxiv.org/abs/2612.17340v1) — arxiv
- [Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1) — arxiv
- [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](https://arxiv.org/abs/2612.17333v1) — arxiv
- [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](https://arxiv.org/abs/2612.17326v1) — arxiv
- [PhysHow: Grounding Procedural Knowledge into Physical Experience](https://arxiv.org/abs/2612.17324v1) — arxiv
- [Multi-Objective Layout Optimization for Multi-Robot Coordination in Automated Warehouse](https://arxiv.org/abs/2612.17322v1) — arxiv

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-13.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
