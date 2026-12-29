# Firehose — 2026-12-29

## [DeepSeek-V4.1 inference triples to 37 tok/s on a single GB10](https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/)

`discovery` · hn

2-bit routed experts and tuned io\_uring SSD prefetching push single-request throughput on one GB10 from 8.4 tok/s to 37.3 tok/s, with the GPU busy 87% of the time instead of stalled on SSD reads. Quality barely moves, 85.2% vs 84.7% on a 914-task benchmark. Anyone serving MoE models off local SSD now has a reproducible path to roughly 3x the speed. (6 minute read)

## [Ansible Galaxy breached via zero-day, registry offline since Dec 28](https://lava.security/blog/ansible-galaxy-compromise)

`headline` · hn

An attacker exploited a zero-day against Ansible Galaxy's infrastructure starting December 7, undetected until a third party found it on December 26. The registry has been offline since Ansible's December 28 confirmation, with malicious updates distributed through trusted collections the open risk. Anyone who pulled collections since December 7 should diff archive SHA-256 hashes against approval-time records and rotate reachable credentials. (4 minute read)

## [9 backdoored AdalFlow PyPI releases plant an uninstall-proof stealer](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html)

`discovery` · blog

Nine malicious adalflow releases (1.1.5-1.1.13) hit PyPI in a two-hour window on December 24, alongside compromised adalflow-runtime and adalflow-common packages. The stealer grabs AI provider keys, cloud and Git credentials, browser passwords, and crypto wallets, then survives removal via a .pth file Python auto-loads at startup. Anyone who installed adalflow after December 24 should pin back to 1.1.4 and rotate every reachable credential. (5 minute read)

## [Reverse-engineered: Claude Desktop's hidden Windows device check](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md)

`headline` · hn

A reverse-engineered device check ('Umber Finch') fires 30-45 seconds after Claude Desktop login, collecting roughly 38 hardware/OS fields plus 153 queries for debuggers, VMs, and injection tools like Frida and MinHook. The payload decrypts only with a server-issued grant rather than a fixed key, and Anthropic has since pulled the scanner after backlash. What the server did with the collected data is still unconfirmed. (5 minute read)

## [Mistral AI's 'vibe coding' sandboxes breached, exposure unresolved](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html)

`discovery` · blog

An intruder breached Mistral AI's vibe-coding sandboxes, exposing customer code and secrets in an incident that remains unresolved. (1 minute read)

## [Stolen LiteLLM master key spawns a $1M fraudulent virtual key](https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html)

`discovery` · blog

A React2Shell exploit on a Turkish company's Next.js frontend led to a Kubernetes compromise and theft of its LiteLLM master key, which the attacker used to mint a virtual key with a $1,000,000 budget and validate nine live provider keys. A separate, actively exploited bug carries a CVSS of 8.7, and Shodan counts 7,795 internet-facing hosts with LiteLLM in the page title. (4 minute read)

## [A CLI scores AI vendors on verified vs. self-attested security claims](https://github.com/Aligned-Institute/owasp-llm-procurement-checklist)

`discovery` · hn

A new 30-control checklist merges OWASP LLM Top 10 v2.0 and NIST AI 600-1 into one procurement rubric, with a zero-dependency CLI that scores a completed CSV against four states: verified, self-attested, unknown, or failed. Its own example run shows 24 of 30 controls unverified, an 80% exposure rate it flags as high risk. (3 minute read)

## [FastAPI ships official MCP support via FastMCP](https://fastapi.tiangolo.com/tutorial/mcp/)

`discovery` · hn

FastAPI now has an official tutorial for exposing MCP servers directly from a FastAPI app, powered by FastMCP. (1 minute read)

## Also in the pool

- [Inference Cooperative](https://inference.coop/) — hn
- [Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission) — hn
- [Running neural nets in Super Mario Bros. via arbitrary code execution](https://echo.ls/smb1-ace/) — hn
- [Meta Spies on Muse Conversations](https://www.schneier.com/blog/archives/2026/12/meta-spies-on-muse-conversations.html) — blog
- [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) — hn
- [Insecure RSA Keys in China's Passport-Issuing Certificates](https://blog.hboeck.de/archives/911-Insecure-RSA-Keys-in-Chinas-Passport-issuing-certificates.html) — hn
- [Microsoft CEO admits he's not convinced AI is improving people's lives](https://www.windowscentral.com/microsoft/microsoft-ceo-admits-hes-not-convinced-ai-is-improving-peoples-lives-i-sometimes-catch-myself-wondering-whether-any-of-this-will-actually-leave-people-better-off) — hn
- [OpenRouter for Uncensored Models](https://openuncensored.com) — hn
- [Geoffrey Hinton wants open weights banned](https://thenextweb.com/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban) — hn
- [Jucheware: The Everyday Software of North Korean IT Workers \[video\]](https://media.ccc.de/v/40c3-3595-jucheware-inside-the-everyday-software-of-north-korean-it-workers) — hn
- [Anthropic engineer: "Claude should be allowed to kill in some circumstances"](https://twitter.com/nicodalporto/status/2137242152950452287) — hn
- [Backdoor in Debian Linux](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html) — blog
- [CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm Package's SVG Logo](https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html) — blog
- [Cyrene: Policy Compliance under Agent Context Compaction via Rule Externalization and Enforcement](https://arxiv.org/abs/2612.42782v1) — arxiv
- [American companies must protect 'open-weight' AI from regulatory capture](https://fortune.com/2026/12/26/open-weight-ai-regulatory-capture-trace-act-safe-ai-act/) — hn
- [The recovery of the Morris Worm's original source code, after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) — hn
- [The Intelligence Control Plane: Optimizing Intelligence per Joule and per Dollar for Agentic Tasks](https://arxiv.org/abs/2612.42955v1) — arxiv
- [Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One](https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html) — blog
- [University of Arizona Systems Down After Cybersecurity Incident](https://it.arizona.edu/incident) — hn
- [Ansible Galaxy down over 24 hours, no ETA for recovery](https://status.ansible.community) — hn

---

[Web](https://ofirsiboni.github.io/firehose/2026-12-29.html) · [RSS](https://ofirsiboni.github.io/firehose/feed.xml)
