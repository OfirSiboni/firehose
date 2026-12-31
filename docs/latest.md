# Firehose — 2026-12-31

## [NSA and allies flag DSA, Diffie-Hellman, EC crypto over AI risk](https://therecord.media/nsa-cisa-dni-nist-specify-four-cryptologic-algorithms-for-upgrades)

`headline` · blog

NSA, CISA, ODNI, and NIST are jointly warning that AI models' advancing math-solving ability now threatens DSA, Diffie-Hellman, elliptic-curve pairing, and prime-field EC cryptography. There's no firm migration deadline yet; where systems can't move quickly, the agencies recommend pulling them off the internet instead. CISA and NIST plan further guidance within days. (2 minute read)

## [AI agents breached 37 systems in a 16-hour Uzbekistan hacking spree](https://therecord.media/ai-agents-hit-dozens-of-systems-uzbekistan)

`discovery` · blog

Group-IB traced a hacker's autonomous AI agents, built on PentestCode and a Z.ai model via Venice AI, to access 37 Uzbek government, financial, and telecom systems in about 16 hours. The agents refused to use stolen credentials against bank and government portals as unauthorized, so the operator redirected them to Exchange servers and the intrusions continued. (3 minute read)

## [AI agents mapped HaloPSA's API 24 days before Halo2Shell leaked](https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html)

`discovery` · blog

An AI harness called Numa, running an Operator and Analyst agent pair, replayed 1,506 requests from HaloPSA's public OpenAPI spec three weeks before researchers disclosed Halo2Shell, an unauthenticated exploit chain rated 9.3 CVSS. The crew hit the same build-check endpoint Halo2Shell's proof-of-concept uses first, though researchers found no sign they used the specific fields the real exploit needs. (4 minute read)

## [Anthropic confirms and removes hidden Claude Desktop fingerprinting](https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html)

`headline` · blog

Anthropic removed a fingerprinting module that ran 153 system queries on Windows (136 data fields) and 37 on macOS from Claude Desktop, and is disabling similar code in its iOS and Android apps. The test ran Dec 15-27 on under 10% of accounts to catch fraudulent bulk sign-ups; Anthropic says it never read chats and is deleting the data collected. (3 minute read)

## [ZeroLattice fits a 95B model at 2M context on one RTX 5090](https://arxiv.org/abs/2612.47041v1)

`discovery` · arxiv

ZeroLattice, an open-source C++/CUDA inference engine, runs a 95.2B-parameter model with a 2M-token context resident entirely on one 32GB RTX 5090, decoding at 320-333 tokens/sec via mixed-precision weights and 2-bit sparse KV-cache compression. It scores 93.33% on AIME 2025 and 41/50 on SWE-bench Verified after retries, and held 3,382 zero-error requests in a 25-minute soak test. (3 minute read)

## [ConfusedTCP lets remote attackers corrupt Linux kernel memory](https://www.openwall.com/lists/oss-security/2026/12/29/9)

`headline` · hn

ConfusedTCP (CVE-2026-157840) lets a remote, unauthenticated attacker corrupt Linux kernel memory on default dual-stack configs, by forging an IPv4 ICMP error that gets stored in an IPv6 socket. One attack route needs no guessing and crashed a test VM in about 48 minutes. It's fixed in 7.4 and stable 7.3.11/6.18.71, but unpatched on the 6.12, 6.6, and 6.1 branches as of Dec 29. (3 minute read)

## [Hackers exploit critical RCE in ByteDance's UI-TARS AI agent](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/)

`discovery` · blog

A critical, unauthenticated remote-code-execution flaw (CVE-2026-81735) in ByteDance's open-source UI-TARS AI agent project is being actively exploited in the wild. (1 minute read)

## [Cryptogrep inventories a codebase's crypto ahead of PQC migration](https://blog.trailofbits.com/2026/12/23/its-10-p.m.-do-you-know-what-your-crypto-is-doing/)

`discovery` · blog

Trail of Bits' Cryptogrep statically scans a codebase for cryptographic library calls across 26 libraries and 9 languages, classifying each by algorithm and flagging non-post-quantum choices like X25519 under a bundled policy. It outputs SARIF for GitHub code scanning or a CycloneDX cryptographic bill of materials, so teams migrating off DSA or Diffie-Hellman can get an automated inventory instead of grepping by hand. (3 minute read)

## Also in the pool

- [Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s](https://github.com/simeronAI/marlin) — hn
- [Troomi: “Military-grade security” for kids, zero-grade security in practice](https://pentester.ca/blog/troomi) — hn
- [Show HN: Trapman – Endless honeypot maze for AI attack agents like ARTEX](https://github.com/colombo-77/trapman) — hn
- [The First Collisions for MD5 + SHA-1 and MD5 + SHA-0](https://github.com/kpdyer/dualcoll) — hn
- [Apache Software Foundation Breached via Public Syncope Demo, Exposing Backups and Credentials](https://thehackernews.com/2026/12/apache-software-foundation-breached-via.html) — blog
- [Spain arrests man suspected of AI-powered cyberattack on traffic authority](https://www.reuters.com/technology/spain-arrests-man-suspected-ai-powered-cyberattack-traffic-authority-2026-12-30/) — hn
- [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) — github
- [Cryptography's Main-Character-Syndrome Problem](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) — hn
- [RelaySpec: Adapting Frozen Speculative Drafters With Linear Maps](https://arxiv.org/abs/2612.46444v1) — arxiv
- [SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models](https://arxiv.org/abs/2612.46406v1) — arxiv
- [Evaluation of post hoc explanations: fusing fidelity, explainability and robustness](https://arxiv.org/abs/2612.46405v1) — arxiv
- [Where Should Capacity Go? Rethinking Channel Pruning in Mixture-of-Experts Language Models](https://arxiv.org/abs/2612.46404v1) — arxiv
- [DiTQ: Timestep-Aware Rotation-Efficient Diffusion Transformers Quantization](https://arxiv.org/abs/2612.46383v1) — arxiv
- [PatentSim: Improving Global Prior-Art Retrieval with Citation-Informed Embeddings](https://arxiv.org/abs/2612.46361v1) — arxiv
- [Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation](https://arxiv.org/abs/2612.46346v1) — arxiv
- [ST-BiT: Spatio-Temporal Bipartite Transformer Network for Interaction-Preserving EEG-Based Dementia Subtyping](https://arxiv.org/abs/2612.46307v1) — arxiv
- [Token-Efficient Reasoning in Large Language Models: Understanding, Methods, and Evaluation](https://arxiv.org/abs/2612.46268v1) — arxiv
- [When Can We Stop Evaluating a Large Language Model? Synchronous Elimination and Optimal Query Costs on Finite Benchmarks](https://arxiv.org/abs/2612.46254v1) — arxiv
- [BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications](https://arxiv.org/abs/2612.46224v1) — arxiv
- [DCA$^{2}$: $\\underline{D}$irection-$\\underline{C}$orrected $\\underline{A}$daptive $\\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference](https://arxiv.org/abs/2612.46222v1) — arxiv

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-31.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
