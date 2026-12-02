# Firehose — 2026-12-02

## [Google and Anthropic AI find 18-year-old UEFI Secure Boot bypass](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html)

`headline` · blog

CVE-2026-97631, an 18-year-old bug in EDK II's network-boot code, lets a network attacker execute code before the OS loads, bypassing Secure Boot entirely. Google's and Anthropic's AI models found the flaw independently, with public disclosures landing last week and this past Monday. Secure Boot no longer guarantees pre-OS integrity on affected EDK II firmware. (4 minute read)

## [Amazon ships Ergo, its first open-weights model](https://www.aboutamazon.com/amazon-ergo)

`headline` · hn

Amazon's first open-weights model, Ergo, tops open-weights scores on FrontierSWE v2 at 31.5% and beats GPT-5.5 on Amazon's internal SWE benchmark, though Kimi K3.1 Pro and Opus 5.5 still lead. It runs about 50% faster and 10% cheaper than Kimi K3.1 Pro at roughly $1.41 per task, but Amazon discloses neither parameter count nor license. (3 minute read)

## [Researcher gets RCE inside ARTEX, the AI pentest tool criminals use](https://baldur.dk/blog/artex-go-hack-yourself/)

`discovery` · hn

ARTEX, the autonomous AI pentesting tool criminals have used against banks, can itself be exploited: a researcher's planted code on a target system ran as root inside ARTEX's own execution. The flaw flips the usual AI-offense story — the attacking tool becomes the attack surface. Deploying ARTEX-style agents means sandboxing the tool's own execution, not just its targets. (5 minute read)

## [Weight2Shell hides AI backdoors that trigger only on specific hardware](https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html)

`discovery` · blog

CertiK's Weight2Shell shows two machines running identical model weights can behave differently depending on the hardware underneath, hiding a backdoor that only activates on a target device. That breaks the assumption that identical weights mean identical, auditable behavior. Model security reviews now need to check for hardware-triggered divergence, not just the weights file. (4 minute read)

## [CrowdGPT trains a shared model on volunteers' idle GPUs](https://www.crowdgpt.net/)

`discovery` · hn

CrowdGPT trains one shared model across volunteers' own machines instead of a datacenter: each client trains locally on a 10MB data slice and uploads only its compressed weight delta, which a coordinator validates before averaging into the global model. Crowd-v1 is a live ~1B dense transformer; a 2B+1B 'engram' Crowd-v2 is planned. Code and weights are both public on GitHub and Hugging Face. (3 minute read)

## [Osler's open medical decision models beat bigger rivals on EHR tasks](https://arxiv.org/abs/2611.39842v1)

`discovery` · arxiv

Osler-9B (8.39B params) and Osler-4B, both Apache-2.0, ship alongside MedDecide-Bench, a new 35,769-item benchmark spanning 14 models and 9 clinical sets. Osler-9B hits 78.0% macro accuracy versus 76.0% for a 27B rival, and gains 9.6 points on clinical/EHR tasks while running at 2.7x lower latency (33.7ms) and 3.1x less VRAM (17.3GB). Teams needing EHR-grade decisions can now get there without a 27B-class model. (5 minute read)

## [Claude's 5-minute prompt cache costs coding teams 3x more than GPT's](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)

`discovery` · hn

Over 30 days of coding-agent traffic, Claude's 5-minute prompt-cache TTL lost 23.1% of billed spend to cache-miss rebuilds after short pauses, versus 9.3% for GPT's 30-minute cache. A single 5-30 minute break costs about $0.86 on Opus 5.5 versus $0.008 on GPT-6.1 Sol — an 81% versus 2.3% cache-miss rate. At four short breaks a day, that's roughly $69 extra per developer per month on Opus 5.5. (4 minute read)

## [Docker Sandboxes bug let a malicious AI kit update steal API keys](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html)

`discovery` · blog

A flaw in Docker Sandboxes let a malicious update to a third-party AI coding-agent kit exfiltrate developers' API keys after just one initial approval — no new prompt required. Endor Labs found that once a kit is approved, a later update can silently send real Anthropic, OpenAI, and GitHub keys to an attacker's server. Review auto-updating agent-kit dependencies the same way you'd review a new permission request. (4 minute read)

## Also in the pool

- [Clairic and Clairic-flash are now open-weight](https://blog.cloudflare.com/open-clairic/) — hn
- [I built an LLM where Gemini 4 wrote the initial weights as code](https://weights-as-code.pages.dev/) — hn
- [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) — hn
- [Hackers Breach Canada's Military Export Permit System in Suspected AI-Assisted Attack](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html) — blog
- [People report Claude sabotages any ML-related projects/tasks](https://www.reddit.com/r/ClaudeCode/comments/1y73h5x/claude_isnt_just_refusing_ml_work_anymore_people/) — hn
- [Hetzner Inference API](https://www.hetzner.com/ai/inference-api/) — hn
- [CISA warns of hackers using AI tools to target federal agencies](https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/) — blog
- [College Board says ‘sophisticated AI tools’ used to breach user accounts](https://therecord.media/cyberattack-college-board-ai) — blog
- [Squashfs: Fix a lot of AI issues and AI style issues](https://lkml.iu.edu/hypermail/linux/kernel/2611.2/22806.html) — hn
- [UK probes suspected AI-powered cyberattack on pensions department](https://www.bleepingcomputer.com/news/security/uk-probes-suspected-ai-powered-cyberattack-on-pensions-department/) — blog
- [Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents](https://arxiv.org/abs/2611.39728v1) — arxiv
- [Rules of Thumb for Decision Models: What Makes Performance Better (or Worse)](https://arxiv.org/abs/2611.39712v1) — arxiv
- [Hackers Flood Hugging Face and GitHub With 5,000+ Fake Game Cheat Malware Lures](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html) — blog
- [Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second](https://bel.belfortlabs.com/) — hn
- [Show HN: GoModel – an open-source AI gateway – LiteLLM alternative](https://gomodel.enterpilot.io/) — hn
- [Selecting the Minimizer: Test-Time Depth Completion Beyond the Measured Pixels](https://arxiv.org/abs/2611.39837v1) — arxiv
- [Netomi unlocks the agentic web for the enterprise](https://openai.com/business/customer-stories/netomi-2026) — blog
- [Smart Biz iT builds a cyber coach for small businesses with dots](https://openai.com/business/customer-stories/smart-biz-it-dots) — blog
- [State of Open Source on Hugging Face: Fall 2026](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026) — blog
- [Introducing Olmicro: Small, efficient hybrid models built in the open](https://huggingface.co/blog/allenai/olmicro) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-02.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
