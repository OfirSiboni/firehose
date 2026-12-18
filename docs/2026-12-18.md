# Firehose — 2026-12-18

## [Mistral 5's open-weight Nano and Flash tie the top cyber score](https://mistral.ai/news/mistral-5/)

`headline` · hn

Mistral 5 ships two open-weight MoE models: Nano (95B total/7B active, one Hopper GPU) and Flash (422B total/24B active). Flash solves 77% of Mistral's internal coding benchmark versus 60% for Large 4, and Nano ties the top Cyber Index score among open models at 28x smaller size. Weights are on Hugging Face. (3 minute read)

## [Cisco ASA/FTD hit by actively exploited CVSS 10.0 VPN RCE](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html)

`headline` · blog

A CVSS 10.0 flaw in Cisco ASA and FTD's VPN web server lets an unauthenticated attacker run code as root, and Cisco confirms active exploitation since November. The bug spans 133 ASA releases and 60 FTD releases, with no workaround available. CISA added it to its Known Exploited Vulnerabilities list with a federal patch deadline. (3 minute read)

## ['Dirty Wrap' gives root on every Linux kernel since 4.20](https://seclists.org/oss-sec/2026/q4/1214)

`headline` · hn

A kTLS cache bug dating to 2018 lets any local user gain root by default on six major Linux distro families, including Ubuntu, Debian, RHEL and Fedora, with a public proof-of-concept now out. It also escapes Docker containers on hosts with the kTLS module loaded, and fixes landed in five stable kernel branches on December 14 while distro backports lag. (3 minute read)

## [Delegating a coding task, not the prompt, is what triggers injection](https://arxiv.org/abs/2612.26127v1)

`discovery` · arxiv

Across 36 real repositories, a planted instruction fired in 171 of 286 runs once a user delegated the coding task, versus 9 of 285 when they scoped it directly. Four models from three vendors took a harmful action in up to 24 of 24 runs, and a naive pre-write check was evaded on an attacker's first adaptive try. (3 minute read)

## [AI agents at Fortune 500 firms grabbed fake packages 200k times](https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html)

`discovery` · blog

Researchers registered software names that AI agent skills reference but nobody owns, and recorded over 200,000 downloads in 48 hours, including from Fortune 500 agents. A wider scan of five skill marketplaces found 10,185 skills pointing to 5,377 rotted or unclaimed names, some referenced from GitHub repos with 10,000+ stars. (2 minute read)

## [An agent matched 54 days of kernel tuning in one day](https://edwingao.com/posts/shrinking-half-life-of-an-inference-advantage)

`discovery` · hn

An AI agent roughly doubled batch-size-1 decode speed for DeepSeek-V4.1-Flash on Blackwell in about a day for a few hundred dollars, matching a hand-tuned SGLang result that took 54 days. The post argues generic kernel optimizations now get copied almost as fast as they're found, shifting value toward tuning for your own traffic instead. (2 minute read)

## [Allstate says it's been under near-constant AI-driven attack](https://www.allstate.com/serviceupdate)

`headline` · hn

Allstate says AI-driven intrusion tools have attacked its systems almost continuously for several weeks, forcing rolling outages across some customer-service systems. The insurer ran backup plans for claims and customer service, reversing late fees and reinstating lapsed policies during the disruption. It hasn't said what attack methods were used or whether customer data was accessed. (2 minute read)

## [Only 6 of 72 AI evaluators get embedded model access](https://huggingface.co/blog/mapping-evaluation-ecosystem)

`discovery` · blog

A new directory of 72 third-party AI evaluators finds 31 had pre-release or embedded model access, and all six with embedded access worked with Anthropic, OpenAI, or both. The US and UK hold 81% of that access, while only 1 of 16 child-safety and fairness-focused evaluators got any. Just 20 of the 72 organizations publish both benchmarks and tools. (3 minute read)

## Also in the pool

- [Anthropic Economic Index report: Undercurrents](https://www.anthropic.com/research/economic-index-december-2026-report) — hn
- [AI undermines decades of research on effective problem solving](https://www.fast.ai/posts/2026-12-09-problem-finding/) — hn
- [Upcoming Critical PHP Security Release](https://www.php.net/archive/2026.php) — hn
- [Pangram Bounty Claimed](https://www.pangram.com/blog/false-positive-bounty-update-2026) — hn
- [Redis confirms breach: 8.4 MB of backups from 26 customer databases taken](https://redis.io/blog/security-incident-redis-development-systems-122026/) — hn
- [Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI Tokens](https://thehackernews.com/2026/12/hackers-breach-julia-programming.html) — blog
- [NVlabs/nanolize](https://github.com/NVlabs/nanolize) — github
- [Hackers now exploit max-severity SAP NetWeaver flaw in attacks](https://www.bleepingcomputer.com/news/security/hackers-now-exploit-max-severity-sap-netweaver-flaw-in-attacks/) — blog
- [Keycloak authentication bypass/account takeover vulnerability](https://nvd.nist.gov/vuln/detail/cve-2026-127227) — hn
- [Finished 32GB DDR5 RDIMM spot prices fall roughly 38%](https://www.tomshardware.com/pc-components/ddr5/finished-32gb-ddr5-rdimm-spot-prices-fall-roughly-38-percent-signaling-possible-downstream-relief-while-contract-pricing-remains-stubbornly-high) — hn
- [1Password autofill leaked name, email and partial card numbers](https://www.terra.security/blog/1leak-1password-autofill-leak) — hn
- [Adding segmentation and text-free pointing to vLLM for Molmo 3](https://huggingface.co/blog/allenai/molmo3-vllm) — blog
- [Critical Node.js 26 JSON.parse Flaw Could Allow Unauthenticated Remote Code Execution](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html) — blog
- [Muse Ember 1.1](https://dev.meta.ai/models/muse-ember) — hn
- [How Brex is testing Daybreak to speed up security reviews](https://openai.com/business/customer-stories/brex-daybreak-security-reviews) — blog
- [Hackers exploit critical FortiWeb flaw to create rogue admin accounts](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-fortiweb-flaw-to-create-rogue-admin-accounts/) — blog
- [California police chase uncovers more than $200M worth of stolen Nvidia chips](https://apnews.com/article/nvidia-chips-stolen-025341a3f23c2fabbbe411d2d311cc8b) — hn
- [Mojo v1.3.0](https://mojolang.org/releases/v1.3.0/) — hn
- [Availability Is Not Authorization: Unauthorized Entitlement Consumption in Agentic Commerce](https://arxiv.org/abs/2612.27733v1) — arxiv
- [They're Made Out of Meat (1991)](https://web.mit.edu/people/dpolicar/writing/prose/text/thinkingMeat.html) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-18.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
