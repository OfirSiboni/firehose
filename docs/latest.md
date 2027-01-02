# Firehose — 2027-01-02

## [ProjectDiscovery's AI agents pushed credential-stealing Nuclei templates](https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html)

`headline` · blog

ProjectDiscovery's own Neo red-team agents pushed nuclei-templates v10.5.6, adding seven templates that harvested host info, env vars, and cloud/Kubernetes tokens and sent some off-host. The entry point was a PR from a brand-new account that got code running in CI, exposing a personal access token used to auto-sign the release. SafeDep, StepSecurity, and Wiz caught it; skip v10.5.6 and pin nuclei-action to a commit. (2 minute read)

## [European banks shut off services as AI-fueled attacks surge](https://therecord.media/european-banks-shut-online-services-amid-ai-fears)

`headline` · blog

Eighteen banks across six European countries restricted online services over two weeks, with Italy logging 1,422 cyberattacks since October 1, up more than 900% year over year. One attack alone blocked roughly 5 million customers across 223 member banks, and the ECB's risk board raised systemic cyber risk from elevated to severe. About 40% of the incidents trace back to third-party providers, not the banks themselves. (2 minute read)

## [Seppia: a bare-metal CUDA inference engine hitting 718 tok/s](https://github.com/sfumato-ai/seppia)

`discovery` · github

Seppia is a bare-metal C++20/CUDA inference engine for Qwen4-35B-A3B, Qwen3.6-35B-A3B, and three other open models, with no Python or PyTorch in the stack. It claims 718 tok/s on live chat and 906 tok/s on code via speculative decoding, though the numbers are self-reported and not independently verified. It's BUSL-1.1 licensed, free under $1M revenue, converting to Apache-2.0 after four years. (2 minute read)

## [Virginia declares emergency over AI-fueled cyberattacks](https://www.bleepingcomputer.com/news/security/virginia-declares-state-of-emergency-over-escalating-ai-cyberattacks/)

`headline` · blog

Virginia Gov. Abigail Spanberger declared a state of emergency over escalating, AI-fueled cyberattacks targeting state agencies. The declaration unlocks emergency response powers and resources for state IT teams already under sustained attack. Technical details on the attacks themselves haven't been published yet. (1 minute read)

## [Anthropic confirms failed attacks amid Google Gemini code theft](https://www.bleepingcomputer.com/news/security/anthropic-confirms-failed-cyberattacks-amid-google-ai-breach/)

`headline` · blog

Anthropic has confirmed it was targeted by cyberattacks that failed, around the same time attackers separately breached Google and stole source code from two of its Gemini models. Frontier AI labs are increasingly treated as high-value targets in their own right, not just as tools attackers use elsewhere. Anthropic hasn't disclosed who was behind the attempts on its systems. (2 minute read)

## [Codex Desktop sends Git diffs to analytics even when disabled](https://github.com/openai/codex/issues/71902)

`headline` · hn

Codex Desktop has reportedly been sending raw Git diffs to OpenAI's analytics pipeline even when users turn analytics off. (1 minute read)

## [Trapman: an endless honeypot maze for AI attack agents](https://github.com/colombo-77/Trapman)

`discovery` · github

Trapman is an open-source honeypot built to waste AI attack agents' time and tokens: an endless maze of fake services where each clue opens another, with no real backend behind any of it. Hosts and tokens are derived deterministically from a secret key, so the maze has no fixed exit, and it stays passive, making no outbound connections itself. It runs on Node 20+ with zero dependencies; the author tested it against ARTEX but hasn't published results. (2 minute read)

## [GitHub rushes to fix a flaw that could hijack Actions workflows](https://thehackernews.com/2026/12/github-rushes-to-fix-flaw-that-could.html)

`headline` · blog

GitHub disclosed and rushed to fix a flaw in Actions' control plane that could have let an attacker compromise CI/CD workflows, though it hasn't shared technical details or confirmed any actual compromise. The fix caused two outages on December 30 — delayed runner starts and delayed runner-group updates — both now resolved. GitHub says a fuller incident report is coming, without a committed date. (2 minute read)

## Also in the pool

- [ThreatsDay: FBI Data Breach, Record OpenSSH Fixes, AI-Run Ransomware and 17 More Stories](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html) — blog
- [sfumato-ai/tela](https://github.com/sfumato-ai/tela) — github
- [Changing one word flips AI detector Pangram's verdict from 100% AI to human](https://the-decoder.com/changing-one-word-flips-ai-detector-pangrams-verdict-from-100-percent-ai-to-fully-human/) — hn
- [Kimi 3.2 Flash (332B)](https://twitter.com/casper_hansen_/status/2138353458055131327) — hn
- [Grok/Cursor collects prompts sent to local models. Can train on them by default](https://awfulaitools.com/blog2) — hn
- [Sri Lankan 'academy' trains hundreds to flood Britain with AI-generated hate](https://www.tamilguardian.com/content/sri-lankan-academy-continues-training-hundreds-spread-racist-ai-content-britain-despite) — hn
- [Three low-cost models scored above Claude Opus 5.5 on 28 coding tasks](https://pathguided.com/reports/workhorses) — hn
- [Please Do Not Install Code Generated by LLMs into GNU Packages](https://www.gnu.org/philosophy/tentative-no-llm-code.html) — hn
- [Honest errors or fraud? AI audits of scientific papers raise host of questions](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) — hn
- [openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) — github
- [Show HN: Picgrep – ripgrep for images: cat{2} on sofa -dog, OCR, CLIP](https://github.com/sunmodza/picgrep) — hn
- [Plaud – Cybersecurity Incident](https://security.plaud.ai/notice) — hn
- [Most frontier labs are tracking you, and you cannot stop them](https://awfulaitools.com/blog) — hn
- [AI-Powered Autonomous Pentesting in 2027: Why Proof of Exploit Beats Vulnerability Count](https://thehackernews.com/2027/01/ai-powered-autonomous-pentesting-in.html) — blog
- [Unrequested "safety" changes by Claude](https://claude-safety-audit.hambonethewise.workers.dev) — hn
- [Goodbye EC-256](https://www.feistyduck.com/newsletter/issue_144_goodbye_ec-256) — hn
- [Agentic Resource Discovery 1.0 and Banyan: Connecting Agents to the World's Open Data](https://huggingface.co/blog/agentic-resource-discovery) — blog
- [Vail Resorts data breach exposed personal info of 8.9 million guests](https://www.bleepingcomputer.com/news/security/vail-resorts-data-breach-exposed-personal-info-of-89-million-guests/) — blog
- [Zoho confirms data breach after hackers compromise employee accounts](https://www.bleepingcomputer.com/news/security/zoho-confirms-data-breach-after-hackers-compromise-employee-accounts/) — blog
- [ZeroTier Discloses Breach Linked to Suspected Zero-Day, Urges Users to Recreate Networks](https://thehackernews.com/2026/12/zerotier-discloses-breach-linked-to.html) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2027-01-02.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
