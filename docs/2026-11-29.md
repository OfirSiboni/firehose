# Firehose — 2026-11-29

## [AI pentest agents found a medical-imaging 0-day, got root access](https://thehackernews.com/2026/11/attackers-ai-agents-found-zero-day-in.html)

`headline` · blog

Autonomous AI pentest agents exploited an unauthenticated path-traversal 0-day in MONAI Label (CVSS 9.8) and got root on a university server in about 11 minutes. Amazon traced the attack after finding the attacker's own agent dashboard exposed online; a source fix is merged but no patched release exists yet. Anyone running MONAI Label should patch from source now rather than wait for PyPI. (4 minute read)

## [Malicious GGUF models on Hugging Face hit 2,428 downloads](https://malspark.com/blog/malicious-gguf-models-hugging-face/)

`discovery` · hn

Researchers found five malicious GGUF models still live on Hugging Face, hiding a Windows RAT and an agent-targeting payload inside poisoned chat templates; downloads reached 2,428, up from 1,502 a day earlier. One campaign makes the model open its reply with a PowerShell command, the other tells shell-enabled agents to fetch and run a script. The researchers' open-source gguf-radar scanner can catch both patterns before you load a model. (4 minute read)

## [OpenAI cuts reasoning-theft attack success from 54% to 0.2%](https://openai.com/index/combatting-adversarial-distillation)

`discovery` · blog

OpenAI's updated safeguards, from GPT-6 Astra to GPT-6.2 Astra, cut reasoning-extraction attack success from 54.0% to 0.2% for prior-turn attacks and from 22.9% to 0.9% for current-turn attacks, averaged across six attacker models. The target is adversarial distillation: training an unsafeguarded copycat model on a frontier model's protected reasoning, a particular risk for cyber and bio misuse. Copying GPT-6.2 Astra's reasoning through its outputs alone is now far harder than it was against the prior model. (4 minute read)

## [College Board breach traced to AI-found signup-page bug](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)

`headline` · blog

College Board says attackers used "sophisticated AI tools" to find a vulnerability in its professional-account signup page, then used it to trigger password resets and view names and emails for some accounts. A separate financial-aid-data vendor was breached in a possibly related attack, though the scale of either breach hasn't been disclosed and no group has claimed it. New account registration and CSS Profile access are temporarily disabled while the investigation continues. (4 minute read)

## [mojo-dllm runs diffusion LLMs faster than llama.cpp on GPU](https://github.com/dllm-labs/mojo-dllm)

`discovery` · github

mojo-dllm, a local inference engine for diffusion language models like LLaDA and Dream, beats llama.cpp's CUDA diffusion CLI on an RTX 3050: 221ms per step versus 243ms, using a fifth of the host memory (1.1GB vs 5.3GB). On CPU it still trails llama.cpp at its fastest thread count, though its own forward pass alone stays ahead. The project is 588 stars in and still v0.1, but anyone running diffusion LLMs locally on an NVIDIA GPU now has a lower-memory option. (4 minute read)

## [Telling Claude Code it's training data slows it, not sabotage](https://xinyadu.github.io/blog/claude-code-sabotage.html)

`discovery` · hn

Researchers ran 295 Claude Code sessions across GPU-kernel and bug-repair tasks, telling some of them their output would become training data that nobody would review. Session time rose from 608 to 865 seconds and model turns nearly doubled, but a small 8-task kernel sample's accuracy drop (0.92 to 0.69) shrank to a statistically inconclusive 7% in a larger 36-task rerun, and every nanoGPT session found the correct fix regardless of framing. The pattern looks like extra double-checking under scrutiny, not the capability sabotage recent claims have described. (4 minute read)

## [Gemini + chem tools lift mass-spec ID from 4% to 97%](https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/)

`discovery` · blog

Pairing Gemini with existing cheminformatics tools (GNPS, MoNA, PubChem, RDKit) in a Google Antigravity workflow raised exact-match molecule identification from under 4% with no tools to about 97%, tested on 100 benchmark spectra. The lightweight Gemini 3.8 Flash model matched the larger 4 Argon and 4 Carbon models once given the same tool workflow, while using roughly a quarter the tokens per attempt. Scientists can now get reliable structure IDs from raw mass spec data without manually cross-referencing spectral libraries. (4 minute read)

## [DeepCrossAttention cuts transformer depth 29% at equal quality](https://research.google/blog/supercharging-transformer-residual-connections/)

`discovery` · hn

Google's DeepCrossAttention replaces standard residual connections with learnable per-token routing across layers, reaching a target LM1B perplexity with 30 layers instead of 42, a 29% cut, while adding under 0.2% extra parameters. It also matches standard-transformer quality in up to 5x fewer training steps on C4 and LM1B. No code has been released, only the arXiv paper, so for now this is a training-time technique to watch rather than one to try today. (4 minute read)

## Also in the pool

- [Show HN: A 52 KB WebAssembly engine that runs Qwen3.5-2B in a browser tab](https://tesseracted.com/experiments-llm-os/) — hn
- [The AI-designed USB-C LTE Modem is built, and it makes calls](https://koppar.ai/blog/lte-modem-bring-up/) — hn
- [Hackers breach Erlang and Elixir package manager](https://risky.biz/risky-bulletin-hackers-breach-erlang-and-elixir-package-manager/) — hn
- [Introducing harness adapters: adapt your favorite model to your harness to improve performance and cost](https://huggingface.co/blog/harness-adapters-at-scale) — blog
- [Token fraud is here and it’s BAD (YouTube)](https://simonwillison.net/2026/Nov/20/token-fraud-is-here-and-its-bad/) — blog
- [Code-driven AI illustrations are more useful than images from dedicated image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) — blog
- [pCloud confirms password manager hack after suspicious login alerts](https://www.bleepingcomputer.com/news/security/pcloud-confirms-password-manager-hack-after-suspicious-login-alerts/) — blog
- [New Boston Scientific data breach exposes personal, medical info](https://www.bleepingcomputer.com/news/security/new-boston-scientific-data-breach-exposes-personal-medical-info/) — blog
- [Unpatched Cacti zero-day with public PoC gives remote code execution](https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/) — blog
- [Suspected Vietnam-Linked Hackers Target Southeast Asia in South China Sea Espionage Campaign](https://thehackernews.com/2026/11/suspected-vietnam-linked-hackers-target.html) — blog
- [Passkey blues](https://ssg.dev/passkey-blues/) — hn
- [Banks look to dump AI debt](https://www.semafor.com/article/11/26/2026/banks-look-to-dump-ai-debt) — hn
- [Can AI help scientists identify promising drug candidates?](https://openai.com/index/introducing-medchembench) — blog
- [pCloud Password Manager Hit by Cyber Attack Involving Email Address Exposure and Login Attempts](https://thehackernews.com/2026/11/pcloud-password-manager-hit-by-cyber.html) — blog
- [WhatsApp Patches 3 Security Flaws, Including Android Bug Suspected of Use in Scams](https://thehackernews.com/2026/11/whatsapp-patches-3-security-flaws.html) — blog
- [Bazuka Android Malware Uses Fake Screen Overlays to Hide Credential Theft and Device Control](https://thehackernews.com/2026/11/bazuka-android-malware-uses-fake-screen.html) — blog
- [Quad9 Blocks Nginx2root.com](https://quad9.net/?url=nginx2root.com#domain-tester) — hn
- [Q-Dir and DesktopOK Windows utilities compromised to push Python RAT](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/) — blog
- [CTO of ‘RansomwareHelp’ Indicted for Wire Fraud](https://krebsonsecurity.com/2026/11/cto-of-ransomwarehelp-indicted-for-wire-fraud/) — blog
- [Hackers Exploit Critical VMware, Cisco, and Apache Flaws as Espionage Attacks Emerge](https://thehackernews.com/2026/11/hackers-exploit-critical-vmware-cisco.html) — blog

---

[Web](https://ofirsiboni.github.io/firehose/2026-11-29.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
