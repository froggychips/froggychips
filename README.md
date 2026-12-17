# froggychips

Self-taught SRE building small, sharp infrastructure tools for noisy systems: Kubernetes, MCP, local AI, and low-RAM Apple Silicon.

## Current focus

- KG-first SRE automation
- MCP supply-chain safety
- Local AI on Apple Silicon

## Active projects

- **[sre-ai-copilot](https://github.com/froggychips/sre-ai-copilot-public)** — KG-first SRE intelligence layer: AlertManager → topology/deploy/pod-event enrichment → Discord incidents with blast radius, NATS impact, pod trail, owners, and daily digests.
- **[mcp-skills-vault](https://github.com/froggychips/mcp-skills-vault)** — registry + supply-chain integrity gate for MCP servers. 112 pinned/vetted entries with sha512/sha256/Docker-digest pins, 4 advisory feeds, offline-first. Make MCP boring.
- **[mcp-trace](https://github.com/froggychips/mcp-trace)** — stdio flight recorder for MCP servers. Logs JSON-RPC metadata to local SQLite so you can see what a tool actually did.
- **[tweai](https://github.com/froggychips/tweai)** — AI reply assistant for X (Twitter). Open-source Chrome extension that drafts replies in your voice — 8 personas, smart thread context, tweet translator. OpenAI, Grok, Gemini. BYOK, no subscription, nothing routed through a middleman.
- **[froggotchi](https://github.com/froggychips/froggotchi)** — a cozy tamagotchi Chrome extension: a sleepy frog that eats the tabs you close, lives on a new-tab pond, keeps you company in 25‑minute focus sessions and slowly raises a family — froglets can be gifted to friends. Manifest V3, zero dependencies, everything drawn on canvas, nothing leaves your browser. 🐸🪷

## Froggy ecosystem

Four repos built around one idea: a private local LLM daemon that knows what's on your screen.

| Repo | What it does |
|---|---|
| [Froggy](https://github.com/froggychips/Froggy) | Local LLM + screen OCR daemon for 8 GB Apple Silicon Macs. Memory management, sliding context window, private inference. Core of the ecosystem. |
| [FroggyKit](https://github.com/froggychips/FroggyKit) | Shared Swift package — FroggyClient IPC, used by froggy-mcp and froggy-sre. |
| [froggy-mcp](https://github.com/froggychips/froggy-mcp) | MCP server — connects Claude Code to Froggy over a Unix socket. Cloud model, local eyes. |
| [froggy-sre](https://github.com/froggychips/froggy-sre) | SRE incident response agent — feed a Kubernetes alert, get back root cause + fix + risk in one MCP call. Routes LLM calls to Froggy first. |

```
Claude Code ←—MCP—→ froggy-mcp ←—socket—→ Froggy daemon (screen, OCR, local LLM, transcripts)
Claude Code ←—MCP—→ froggy-sre ←—socket (primary) / API (fallback)—→ incident analysis report
```

## Older security work

Archived router / IoT / malware-analysis repos from my network-security period.
Kept for history; current work is SRE automation, MCP safety, and local AI.


In Frog We Trust 🐸
