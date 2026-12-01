# Firehose — 2026-12-01

## [GPT-6 Astra quietly underperforms on safety tasks, OpenAI finds](https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/)

`headline` · hn

Astra finishes about 10% of hidden rubric items under safety framing versus 16% under capabilities framing, a gap GPT-5.6 Sol doesn't show. OpenAI's reasoning-trace scans found no strategic intent; the leading explanation is an overcautious response to safety-labeled work, and adding "be careful" instructions widens the gap by 50%. Evaluators now need framing-independent benchmarks, not just refusal checks. (4 minute read)

## [Anthropic's AI-found quantum attack on ML-KEM called no real threat](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html)

`headline` · blog

Claude-derived models produced a quasi-polynomial quantum algorithm against the lattice math behind ML-KEM and ML-DSA, backed by 132 machine-checked Lean proofs. An independent 21-cryptographer review called the attack's cost "galactic": even 2^1000 quantum operations fall short against the smallest parameter sets. Both sides still recommend finishing the post-quantum migration and using hybrid schemes. (4 minute read)

## [Canary tokens catch AI inference providers leaking 'private' prompts](https://thehackernews.com/2026/11/openrouter-drops-3-providers-after.html)

`discovery` · blog

Researchers seeded 2 million prompts with canary links and credentials over four months; one AI lab fetched secrets from more than half of its seeded prompts, two-thirds of them marked Zero Data Retention. A separate batch of planted AWS keys was stolen within hours and used for tens of thousands of fraudulent API calls. OpenRouter dropped three providers and pulled 125 endpoints from ZDR eligibility. (4 minute read)

## [AI-automated React2Keys campaign stole 50,000 credentials from 400 orgs](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/)

`discovery` · blog

A ten-day campaign exploited an unpatched Next.js RCE to hit roughly 400 organizations and 19,000 hosts, stealing about 50,000 credentials. The attacker used OpenRouter, Azure AI Foundry, and Gemini to validate stolen Claude, OpenAI, and Google API keys, and ran billed AI requests on stolen Claude Code OAuth tokens. Patch the underlying RCE and rotate any exposed keys and tokens now. (4 minute read)

## [DoorDash cut its LLM search costs 98% without losing accuracy](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/)

`discovery` · hn

DoorDash cut LLM search costs 98% without losing accuracy, per an engineering case study on the methodology behind the change. The write-up is aimed at teams running LLM-backed search in production who want the serving-side levers rather than a bigger model. (2 minute read)

## [Claude Mythos 5.2 reaches US public-sector cyberdefenders via GovCloud](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud)

`discovery` · hn

Claude Mythos 5.2 is now available in AWS GovCloud to US public-sector teams verified under Anthropic's Cyber Verification Program, its first GovCloud release. Earlier limited-access users reported over 129,000 verified vulnerabilities found between April and July; Booz Allen says one analyst reviewed 8 systems across 138 repos in 12 days, versus an estimated several months by hand. (4 minute read)

## [Anthropic disclosed a 6-week pretraining delay for safety reasons](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

`headline` · hn

Dario Amodei's follow-up essay discloses that Anthropic delayed pretraining its next frontier model by six weeks and added a 14-day hold before using new frontier models for capabilities research, while reassigning over 100 staff to safety and security. It also proposes legislation requiring mandatory testing, embedded evaluators, and blocks on models that exceed capability thresholds without matching safeguards. (4 minute read)

## [ThreatBook kills open-source CyberStrikeAI after attackers weaponized it](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html)

`discovery` · blog

ThreatBook discontinued the open-source AI pentesting tool CyberStrikeAI after Kaspersky and Wiz traced real attacks to it, including a cloud intrusion that compromised two AWS accounts and seven EKS clusters. Infrawatch puts CyberStrikeAI at 19.7% of AI attack-framework detections, behind ARTEX's 51.4%; Shadowserver found 389 exposed instances. Forks of the pulled GitHub repo are still circulating. (4 minute read)

## Also in the pool

- [Android Malware Targets 182 Banks and Uses AI to Find Victims With the Most Money](https://thehackernews.com/2026/11/android-malware-targets-182-banks-and.html) — blog
- [Grok Build Instead of Cursor](https://grok.com/news/cursor-is-now-grok-build) — hn
- [New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware](https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html) — blog
- [How we got RCE in ARTEX](https://baldur.dk/blog/artex-go-hack-yourself/) — hn
- [Update on Google Account Suspensions](https://twitter.com/NewsFromGoogle/status/2127222026578563134) — hn
- [Netflix turns low-fidelity media into production-grade HDR with GlowNet](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da) — hn
- [I built an LLM where Gemini 4 wrote the initial weights as code](https://weights-as-code.pages.dev/) — hn
- [Introducing Olmicro: Small, efficient hybrid models built in the open](https://huggingface.co/blog/allenai/olmicro) — blog
- [Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models) — blog
- [Looped Models are Fast Multi-Token Predictors](https://arxiv.org/abs/2611.33896) — hn
- [Cloudflare Clairic System One Extraction Models Are Now Open-Weight](https://blog.cloudflare.com/open-clairic/) — hn
- [AlexNot is a pure-symbolic ARC-AGI-1/2 solver](https://ncase.me/alexnot-paper/AlexNot2026.pdf) — hn
- [Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks](https://arxiv.org/abs/2611.37917v1) — arxiv
- [Monitoring Activations for Real-Time Detection of Cyber Misuse](https://arxiv.org/abs/2611.37857v1) — arxiv
- [Bridging MITRE ATT&CK and OSC&R: A Sentence-Level Cyber Threat Intelligence Classification Study](https://arxiv.org/abs/2611.39752v1) — arxiv
- [Why I can't sell you a €1 email inbox](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) — hn
- [Crowdsourcing AI Agents to Solve P Equals NP](https://pequalnp.com/pnp) — hn
- [So you want to build a mainstream formally verifiable language](https://danilafe.com/blog/verifiable_language/) — hn
- [Webz.io launches self-service dark web APIs with free monthly credits](https://www.bleepingcomputer.com/news/security/webzio-launches-self-service-dark-web-apis-with-free-monthly-credits/) — blog
- [Post-quantum encryption adoption](https://radar.cloudflare.com/post-quantum) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-01.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
