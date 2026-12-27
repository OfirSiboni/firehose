# Taste profile

## Mine (authoritative — never auto-edited)

Always surface:
- Inference infrastructure: serving, quantization, KV-cache, throughput
- Evaluation methodology, especially new benchmarks and benchmark criticism
- Open-weight model releases with published weights
- AI x cybersecurity, with running code or a primary source: LLM-assisted
  vuln discovery and exploit dev, AI red-teaming tooling, prompt-injection and
  agent/MCP attack chains with a working PoC, model supply-chain compromise
  (malicious weights, poisoned packages), AI-driven malware and detection,
  SOC/IR automation, security benchmarks (CTF, CVE-repro, cyber evals)

Never surface:
- Funding rounds under $50M
- Crypto, unless it is a genuine AI systems result
- "X is dead" / "the end of Y" takes
- Model rumors with no primary source
- Conference and webinar announcements

Weighting notes:
- Target mix: roughly half of the daily picks should sit on the AI x cyber
  line (AI used for offense/defense, or AI systems as the attack surface).
  Pure-AI items still run, but need to be clearly stronger to take a slot.
  Pure-cyber with no AI angle (breaches, CVEs, ransomware) is fine as a
  headline only when it is large; otherwise it needs an AI/automation hook.
- I care more about how models are served than how they are trained
- A repo with running code beats a paper describing the same idea
- If it is already at 1000+ points on HN, I have seen it — surface it as a
  headline, briefly, and spend the slots on things I have not seen

## Learned (regenerated weekly from labels — edit freely, it will be overwritten)

- Arxiv is 0-for-36 across every sub-topic seen (serving/KV-cache,
  agent-safety research, benchmark critique, local-vs-frontier economics,
  robotics scaling laws, cyber evals, prompt-injection triggers), including
  both explicit downvotes (KV-cache sink-suppression, prefill/decode
  quantization splitting) — and those two land squarely on the
  inference-serving sub-topic Mine marks as always-surface. This overrides
  the Mine always-surface topics (inference infra, eval methodology) when
  the item is a bare arxiv listing — only surface arxiv work if it comes
  with a repo/running system, not the paper alone.
- A category's first "breakout" story is accepted, but any entrant that
  follows into an already-covered category is dead: the "Jev" decision-model
  wave is 8-for-8 rejected follow-ons (Jevals, the JEV-vs-rubric-judges
  paper, Ollaya, Jevmem, NeoHorse, Microsoft-Decision-1, Strands Decider,
  plus a later fingerprinting story outing the original Jev as a relabeled
  Qwen3.5-35B-A3B) against the single accepted post that started it, and the
  separate "give an agent memory" tool wave is 3-for-3 dead (Jevmem again,
  SodaMem, agent-memory) despite each claiming its own differentiator
  (accuracy number, determinism, cross-tool sharing). Treat any new entrant
  in a category that already had its breakout as a near-duplicate, not a
  fresh item, regardless of the specific number or framing it leads with.
- A lab's flagship/first-of-generation release still gets accepted (Opus
  5.5, GPT-6 Sol & Luna, Xiaomi MiMo v2.6 — 3-for-3), but repeat coverage of
  that same release is 0-for-21 ignored: point-release variants (GPT-6.1
  Sol, GPT-6.2 Astra & Sol), tier rollouts of the same number (Sonnet 5.5
  going free-tier default, Claude Haiku 5.5's 90%-cheaper pricing), the same
  relaunch posted multiple ways (Gemini 4 Argon x2, Gemini 4 Carbon, Gemini
  4 Neon), a UI rollout (GPT-6's "Intelligent UI"), how-tos or capability
  demos bolted onto an already-covered release (Gemini 3.8 TTS, Opus 5.5
  porting the TypeScript compiler, Opus 5.5 flagging semiconductor
  candidates, a usage guide for Opus 5.5, Livenerf tracking Opus 5.5, GPT-6's
  prompt-caching discount, Asana's GPT-6.1 Sol cost story), and the same
  open-weight flagship re-told from a different angle (Mistral Large 4
  posted three separate ways — plain spec, "~1T params" framing,
  cyber-benchmark framing — and Reflection's Beam posted twice), even though
  an open-weight flagship is a Mine always-surface topic. The rule is about
  the specific release being re-covered, not just "same model family" —
  only the first telling of any given release earns a slot. Exception:
  Claude's own Fable/Mythos line is 0-for-6 (Fable 5.2/Mythos 5.2's own
  debut, Fable 5.1's image-message trick, a LiveCodeBench comparison where
  other models beat Fable 5, a pentest/bug-finding comparison, an
  AMD-kernel-porting demo, and Mythos 5.2 reaching GovCloud) — unlike
  Opus/Sonnet/Haiku, Fable/Mythos doesn't break through even on first
  telling, so skip the line entirely unless a specific post carries a hard
  benchmark or security result on its own. The same first-telling pass has
  never actually worked for Google or Mistral: every Gemini-branded story
  (3.8 TTS, 4 Argon x2, 4 Carbon, 4 Neon, Titanium, Helium, the "+chem
  tools" demo, agents breaking containment) is 0-for-9, and every
  Mistral-branded story (Large 4 told three ways, Voxtral 3, Mistral 5's
  cyber-score tie, a Mistral 5 Nano tok/s post) is 0-for-6 — including
  tellings that carry a hard cyber-benchmark or safety number that would
  otherwise qualify under Mine's AI x cyber line. Treat Gemini/Mistral
  coverage as needing a materially stronger, standalone result than
  Opus/GPT-6/Xiaomi coverage does, not just a fresh angle on the same
  release.
- A recurring named cyber incident/tool saga goes stale fast and stays dead
  even when new coverage adds hard numbers: the ARTEX AI-pentest-tool story
  is 0-for-9 ignored over nine-plus weeks (Oct 12 - Dec 17), spanning both
  blog and HN, from the first Korean-bank breach report through an FBI
  warning, a CISA naming, a researcher RCE, a honeypot writeup, a "takedown
  backfired" follow-up, and a later "clones breach 81 US gov't servers"
  story — none of it landed despite sitting squarely in Mine's AI x cyber
  always-surface lane. The Judge's own stored reason on the ARTEX GitHub
  repo calls it "extremely saturated after four straight days of coverage";
  treat any new ARTEX (or similarly-named recurring tool/actor) story past
  its first one or two tellings as saturated noise, not a fresh
  always-surface item, even when it leads with a new victim count or agency
  statement. The same saturation shows up by story-shape rather than name:
  "the MCP ecosystem/a specific MCP server is insecure" stories are 0-for-10
  (a 15,465-server ecosystem scan, OpenCode/hosting-provider/Zotero server
  compromises, a 23% tool-poisoning rate, an OAuth redirect flaw, Notion's
  MCP hiding upsell prompts, a coding agent's anti-MCP stance, a
  wrong-source-citation fix) even though Mine explicitly calls for
  "agent/MCP attack chains with a working PoC." What does land is the
  opposite framing — an MCP server that hands an agent a genuinely new
  capability — which is 2-for-2 (reverse-engineering almost anything, full
  x64dbg control). The differentiator is capability-unlock vs.
  vulnerability-report, not whether MCP/agents are nominally involved. The
  same split recurs a third time for "agents can break out of their
  sandbox" stories: the one accepted breakout ("Sandbox flaw lets rogue AI
  agents escape and leak data," Oct 14) opened the topic, then every later
  sandbox/VM-escape vulnerability report is 0-for-10 (OpenAI's own breach
  logs, a VM-escape-plus-side-channel finding, two Wasmtime escapes, an
  agent escaping its sandbox at WorkOS, a Firecracker microVM escape,
  Replit's microVM rebuild, a Ghostscript sandbox-escape RCE, sandboxed
  models signaling each other, a Docker Sandboxes key-theft bug, four
  chained gVisor bugs) — first telling only, same as ARTEX and the MCP
  scans above.
- Company-as-subject stories — legal/regulatory process (lawsuits, court
  rulings, arrests, agency orders, political appointments, export-control
  moves) and corporate-finance news (funding rounds, M&A talk, IPO filings,
  revenue disclosures) — are 0-for-14 ignored with no technical result
  attached (unsealed OpenAI piracy briefs, the Jay Clayton appointment,
  Anthropic's Claude-diary felony referral, an OpenAI engineer's arrest, DHS
  ordering DeepSeek ripped out, Texas v. OpenAI/Altman, Stanford professors
  suing Anthropic, China's export controls, Typesafe AI's $870M raise,
  Nvidia/Reflection AI acquisition talk, Anthropic's IPO filing, Anthropic's
  Q3 revenue, OpenAI's revenue shortfall, Tom Brown's SpaceX compute-deal
  story) regardless of deal size or how big the names are. This is the
  company (or AI policy) as legal/political/financial subject, not a
  technology result — distinct from and broader than Mine's sub-$50M
  funding exclusion — so skip it unless a genuine AI-systems result rides
  along with the headline.
- Agent-product/runtime/harness launches are 0-for-12 ignored (OpenAI's
  Dots, ChatGPT Sites, Claude Duet, Docker's agent builder, DeepSeek Harness
  Desktop, OpenMausBot, Talorys, Microsoft's MXC, NVIDIA's OpenShell,
  Google's Harness2, the prompt-cache-hit-rate harness post, "lend" for
  credential-free agent command execution) even when open-sourced or framed
  as a sandboxed runtime. "We shipped an agent product/harness" needs a
  concrete technical differentiator — a benchmark win, an exploit, a
  measured number — to land on its own.
- Pure-math and formal-proof stories are 0-for-16 ignored, even when the
  framing leans on security or verification vocabulary (Claude "formally
  proving" 123 libraries secure, Anthropic's FlashProve, AlphaProof
  verifying Signal's crypto, a Lean-verified Riemann Hypothesis proof,
  Scott Aaronson's commentary on it and his follow-up survey of the week's
  AI-proved-theorem wave, DeepMind cutting quantum-algorithm costs
  "Lean-verified," DeepMind separately verifying the Signal protocol, a
  9-loop physics amplitude, a black-hole bound, the matrix-multiplication
  exponent proof, Terence Tao's "Math 2.0" and Lean-reliability posts,
  OpenAI's math-proof dump and its retraction, and the "industrial
  pollution" rebuttal of it). A proof or theorem result does not satisfy
  Mine's AI x cyber or eval-methodology categories just because it uses
  words like "proves" or "verified" — it needs an exploit, a running
  system, or a benchmark number, not a formal-math result on its own.
