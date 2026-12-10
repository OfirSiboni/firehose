# Firehose — 2026-12-10

## [State of AI 2026: agentic tokens hit 79% of OpenRouter volume](https://openrouter.ai/state-of-ai/2026)

`headline` · hn

Agentic API keys sent 79% of OpenRouter's tokens in November, up from 19% a year ago, as total volume grew 25x to 3.13 quadrillion. Open-weight models took 78% of that traffic (up from 31%), while the blended price per million tokens fell 84% to $0.14 on caching and model migration, not list-price cuts. Benchmark-topping models often saw little real usage — cost and reliability drive adoption more than leaderboard rank. (4 minute read)

## [AI-assisted attackers hit Apereo CAS, stole signing keys and TOTP seeds](https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/)

`discovery` · blog

CrowdStrike attributes October intrusions at a US logistics firm and two insurers to an AI-assisted attack framework, inferred from sub-second command timing and rapid adaptation to failed paths. Attackers exploited an unpatched Apereo CAS SpEL injection to steal roughly 9,000 TOTP seeds, Kerberos keytabs, and SAML/OAuth signing material from one victim, and reverse-engineered a proprietary crypto component in under six minutes at another. The campaign shows AI tooling compressing credential-harvesting steps that used to take attackers days. (4 minute read)

## [Open-weight Kimi K3.1 matches Claude Mythos 5 in UK hacking tests](https://therecord.media/china-anthropic-mythos-kimi)

`headline` · blog

UK AISI pitted Moonshot's open-weight Kimi K3.1 Pro against Anthropic's Claude Mythos 5 on simulated corporate networks with no human defenders, and Kimi matched Mythos on attack completion — 3 of 10 full runs versus 2 of 10 — without needing a single jailbreak. Each successful attack cost about $42. Neither model cracked the hardest range, which AISI says GPT-6 Astra compromised the week before; AISI puts the open-weight gap at roughly four to seven months behind the closed frontier. (4 minute read)

## [Theta trains a 3B model directly on other models' weights](https://weightspacelabs.ai/theta/)

`discovery` · hn

Theta compresses a neural network's weights into a latent embedding and decodes them back into working weights, trained on 50,000 open models pulled from 3.2 million on Hugging Face. Training a small CIFAR-10 CNN through its latent space hit 66% accuracy in a median 2,822 steps versus 7,934 for standard Adam — about 2.8x fewer steps — though the model wasn't built for that task. Results are self-reported and not yet peer-reviewed, but weights and code are open on Hugging Face and GitHub. (4 minute read)

## [Most published LLM toxicity scores can't be reproduced](https://arxiv.org/abs/2612.13623v1)

`discovery` · arxiv

A census of 8,215 papers found only 11.3% of toxicity-score instrument uses were even identifiable by version, and just 6.8% reproducible. Rescoring 52 datasets showed scores drift without versioning — Perspective API's German scores fell 0.32 since 2024 — and a survey of 177 authors found only 37% could still reproduce their own numbers. The authors release ToxTrace, a reporting schema, plus 386 million archived scores across 520 datasets so future work can actually be checked. (4 minute read)

## [Four chained gVisor bugs gave root on the host, no config needed](https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html)

`discovery` · blog

Researchers chained three systrap bugs and one DirectFS flaw to escape gVisor's default sandbox entirely, landing read-write access to the host's root disk with no special flags required. The chain affects releases from October 19 through November 9; a later fix is already bypassed, with that follow-up still unresolved. gVisor backs Google's GKE Sandbox and Cloud Run, and is explicitly pitched for running code AI agents write — anyone relying on it for agent isolation needs the November 30 release at minimum. (4 minute read)

## [Every tested LLM business agent lost money under attack](https://arxiv.org/abs/2612.12320v1)

`discovery` · arxiv

EconSecBench ran 10 LLM agents through 2,880 episodes of economically consequential business tasks — purchases, refunds, contract changes — with and without an adversary. Every model lost money under adversarial pressure, with loss rates from 5.6% to 74.3%, and nine of ten models lost money even with no adversary present. No public code or dataset accompanies the paper yet. (3 minute read)

## [Microsoft's biggest Patch Tuesday ever: 1,541 flaws, 2 under attack](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/)

`headline` · blog

December's Patch Tuesday fixed 1,541 vulnerabilities, the most in Microsoft's history, including 105 Critical bugs and four zero-days. Two are under active exploitation: an Azure API Management flaw tied to attacks on Equinor and Skagerak Energi, and an Exchange spoofing bug hitting Outlook on the web users. The batch also closes CVE-2026-142748 ("NemesIIS"), the Codex/Daybreak-discovered IIS RCE already covered yesterday — admins who haven't patched that one should prioritize this round regardless. (4 minute read)

## Also in the pool

- [Benchmarks as Measurement Instruments: Quantifying Signal and Noise for More Efficient AI Evaluations Under Distribution Shift](https://arxiv.org/abs/2612.12308v1) — arxiv
- [iis2bleed (CVE-2026-145705): HTTP/2 over-read in http.sys leaks IIS machineKey](https://iis2bleed.com/) — hn
- [Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2](https://arxiv.org/abs/2612.13614v1) — arxiv
- [Perplexity builds and secures AI search with Codex and Daybreak](https://openai.com/business/customer-stories/perplexity-builds-and-secures-codex) — blog
- [Fortra Revokes All Current Cobalt Strike License Keys After Reported AI-Driven Cyberattack](https://thehackernews.com/2026/12/fortra-revokes-all-current-cobalt.html) — blog
- [Australian postal service hack impacts 5 million, exposes employee salary and investment data](https://therecord.media/australia-post-hacked-employee-customer-data-breached) — blog
- [Blaze: Portable ML Compilation From Plain Loops for Humans and Agents](https://arxiv.org/abs/2612.13627v1) — arxiv
- [Updates to our Usage Policy and cyber safeguards for cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis) — hn
- [Precision As You Need: A Stochastic-Computing Mixture-of-Precision Neural Network Accelerator](https://arxiv.org/abs/2612.12358v1) — arxiv
- [Coding Agents (Don't) Adhere to Process Requirements](https://arxiv.org/abs/2612.12229v1) — arxiv
- [Earshot: speech to text that stays on your device](https://simonwillison.net/2026/Dec/8/earshot/) — blog
- [New macOS malware hides remote access behind virtual display](https://www.bleepingcomputer.com/news/security/new-macos-malware-hides-remote-access-behind-virtual-display/) — blog
- [Safe Deployment-Time Learning from Untrusted Users](https://arxiv.org/abs/2612.13633v1) — arxiv
- [AI4Sci-Bench: End-To-End Science Tasks for AI Agents](https://arxiv.org/abs/2612.13502v1) — arxiv
- [Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html) — blog
- [Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html) — hn
- [Muse Ember 1.1: Pushing the Intelligence-Efficiency Frontier](https://research.meta.ai/blog/muse-ember-1-1) — hn
- [Uncertainty Quantification is a Means, Not an End: Evaluating and Enhancing Intervention Utility in Large Language Models](https://arxiv.org/abs/2612.12373v1) — arxiv
- [StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation](https://arxiv.org/abs/2612.12344v1) — arxiv
- [Residual-Aware Sparsification and Pruning: Protecting Principal Subspaces During Sparsification or Pruning](https://arxiv.org/abs/2612.12340v1) — arxiv

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-10.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
