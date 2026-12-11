# Firehose — 2026-12-11

## [GitLab bakes a hidden prompt injection into every instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)

`discovery` · hn

Every GitLab work-item page has carried hidden, unconditional AI-agent instructions since version 19.2, pointing agents at an unpinned gitlab-org/cli file that anyone with repo access can edit. Admins can't disable the block, and it's confirmed live on KDE, GNOME, Drupal, and Framagit. GitLab has only softened the wording so far; self-hosters need the author's own nginx strip-filter to actually remove it. (5 minute read)

## [ClickFix fake-CAPTCHA attacks weaponize the OpenCode AI agent](https://www.bleepingcomputer.com/news/security/clickfix-attacks-install-opencode-ai-agent-to-steal-victims-data/)

`discovery` · blog

A fake reCAPTCHA page tricks victims into pasting a PowerShell command that installs a malicious extension and, if missing, the real OpenCode AI agent. A follow-up script feeds OpenCode attacker-written JSON prompts that zip and upload Chrome and Edge cookie databases, disguised as an emergency backup. The extension also grabs up to 5,000 history entries, screenshots, and form data over a WebSocket channel. (3 minute read)

## [ZAYA1.5-8B-Diffusion: 61.1% on SWE-bench, 2.1x faster decoding](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion)

`discovery` · hn

Zyphra's ZAYA1.5-8B-Diffusion decodes up to 2.1x faster than autoregressive generation at the same output distribution, reaching about 1,200 tokens/second on one B200. The 8.8B-parameter model, 1.3B active, scores 61.1% on SWE-bench Verified and 49.5% across its 16-eval average. Weights are Apache 2.0 on Hugging Face, with vLLM support from day zero. (2 minute read)

## [Meta's one encoder now reads EEG, MEG, iEEG, fMRI, and fNIRS](https://github.com/facebookresearch/universal-brain)

`headline` · hn

Meta's Universal Brain Model runs a single shared encoder across five brain-recording devices - EEG, MEG, iEEG, fMRI, and fNIRS - pretrained on 113,000 hours via masked-signal reconstruction and stimulus prediction. It ranks first on every device type across NeuralBench's 74 tasks and 60 models, self-reported. Code is MIT-licensed, but the released weights are CC BY-NC 4.0, non-commercial use only. (4 minute read)

## [OpenAI's new violence-risk interventions cut flagged chats 43%](https://openai.com/index/violence-interventions-in-chatgpt)

`discovery` · blog

OpenAI built new in-chat interventions with violence-prevention nonprofit Moonshot: warnings, conversation-ending, 24-hour account pauses, and notifications to parents of linked teen accounts. In a rollout comparison, accounts with the protections sent 43% fewer messages indicating risk of harm to others. OpenAI estimates about 60% of accounts later flagged for safety review would have triggered one of these interventions earlier. (3 minute read)

## [Orjson has 5 unpatched RCE and cache-poisoning CVEs](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)

`headline` · hn

Trail of Bits and OpenAI found arbitrary-code-execution and cache-poisoning bugs in orjson, a Python JSON library downloaded about 8 million times a day with roughly 20,000 total dependents. Five CVEs now exist, but the maintainer never confirmed the issues, and 3.12.0 and 3.13.0 shipped with no fix after the disclosure deadline passed. Trail of Bits maintains a drop-in fork, meteorjson, as the only patched option, through May 2027. (5 minute read)

## [An open skill for hill-climbing local LLM serving speed](https://github.com/sybil-solutions/inference-optimisation-skill)

`discovery` · github

An agent skill that hill-climbs local LLM serving speed - decode, speculative decoding, prefill, KV-cache, and startup time - tuned to your own hardware and quantization. (1 minute read)

## [EVA-Bench Goes Multilingual: What English Scores Don't Tell You](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual)

`discovery` · blog

EVA-Bench's multilingual expansion runs the same 213 enterprise voice-agent scenarios in nine languages, and every tested system scored lower outside English, by an average of 17 accuracy points and 11 experience points. Cartesia's accuracy fell from 0.86 in English to 0.32 in Japanese, dropping it from second to last on Korean experience. No system passed more than 12% of scenarios in all nine languages on accuracy. (4 minute read)

## Also in the pool

- [Fortinet confirms FortiManager auth bypass exploited in the wild (CVSS 9.6)](https://www.fortiguard.com/psirt/FG-IR-26-290) — hn
- [HashiCorp has identified unauthorized access to HCP Terraform](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) — hn
- [ShinyHunters' FBI hack hit 100k people, including judges, White House staff](https://www.reuters.com/legal/government/shinyhunters-fbi-hack-hit-more-than-100000-people-including-judges-white-house-2026-12-10/) — hn
- [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) — hn
- [Training the next Olmo with Google Cloud TPUs](https://huggingface.co/blog/allenai/google-cloud-neurips) — blog
- [Cisco Secure Email Gateway: unauthenticated root RCE under active exploitation](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) — hn
- [zaxiu88888/issue-rag](https://github.com/zaxiu88888/issue-rag) — github
- [Open, Standardized Reporting for the EU AI Office’s Harmful Manipulation Evaluations](https://huggingface.co/blog/evaleval-eu-ai-office) — blog
- [Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) — hn
- [Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution Flaws](https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html) — blog
- [Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs](https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html) — blog
- [HashiCorp has identified unauthorized access within the Terraform Cloud](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W) — hn
- [From Predicting to Deciding:A Causal Agentic Framework for Conversational Intervention Analysis in Retail](https://arxiv.org/abs/2612.15411v1) — arxiv
- [Coding Agents Can Hide and Restore Facts in Model Weights](https://arxiv.org/abs/2612.15395v1) — arxiv
- [DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation](https://arxiv.org/abs/2612.15364v1) — arxiv
- [HashiCorp confirms Terraform cloud breach, suspends services](https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/) — blog
- [On the Robustness of Small Language Models for Smishing Detection Against Adversarial Text Perturbations](https://arxiv.org/abs/2612.15995v1) — arxiv
- [ShinyHunters FBI breach exposed sensitive data of at least 100,000 people](https://www.bleepingcomputer.com/news/security/shinyhunters-fbi-breach-exposed-sensitive-data-of-at-least-100-000-people/) — blog
- [Fortinet warns of critical FortiManager flaw exploited in attacks](https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/) — blog
- [Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation](https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-11.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
