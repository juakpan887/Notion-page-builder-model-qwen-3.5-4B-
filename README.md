# Notion-page-builder-model-qwen-3.5-4B-
Multi-model AI pipeline using a local Qwen3 Vision model (via Ollama/Hollama) to reverse-engineer UI/dashboard screenshots into Notion MCP/API execution prompts and custom visual asset kits for Claude.
# Pinterest-to-Notion AI Pipeline (`notion-ai-architect`)

A multi-model AI workflow that turns visual dashboard references (such as Pinterest Notion layouts) into fully functional, aesthetically styled Notion workspaces. 

Instead of manually building columns, databases, and formulas from scratch, this pipeline uses a locally hosted Vision-Language model (**Qwen3 Vision** running via **Ollama** & **Hollama**) to reverse-engineer UI geometry and database schemas into an API-safe execution prompt for **Claude** (connected via **Notion MCP**).

---

## Architecture & Workflow

```text
[Reference Screenshot] 
        │
        ▼
[Local Qwen3 Vision (Ollama / Hollama)] ──► Deconstructs layout, aesthetic & schemas
        │
        ▼
[API-Safe Master Prompt + Asset Kit]
        │
        ▼
[Claude + Notion MCP] ───────────────────► Builds native databases, columns & views
        │
        ▼
[Custom Assets & Widgets] ───────────────► Injected via GitHub Raw URLs & Indify embeds
```

### How Each Stage Works
1. **Visual Deconstruction (Local Qwen3 Vision):** Analyzes spatial column ratios, aesthetic color palettes, database view types (`Board`, `Gallery`, `List`, `Table`), and third-party widgets (Indify clocks, countdowns, Spotify embeds) while enforcing strict Notion API constraints.
2. **Automated Workspace Build (Claude + Notion MCP):** Executes the generated blueprint directly in Notion—creating linked databases, rollups, progress-bar formulas, and multi-column layouts.
3. **Asset Hosting & Injection (`assets/`):** Custom generated illustrations and banners are stored in this repository and injected directly into Notion covers and image blocks via public `https://githubusercontent.com` URLs.

---

## Repository Structure

```text
├── README.md
├── prompts/
│   ├── qwen-system-prompt.md   # Master system instructions & Notion API guardrails
│   └── qwen-user-prompt.md     # Image analysis trigger prompt
└── assets/
    └── ...                     # Hosted PNG/JPG covers, banners, and gallery icons
```

---

## Local Inference Setup & Optimization Notes

* **Inference Stack:** Ollama + Hollama web UI (self-hosted on CasaOS / Ubuntu)
* **Context Window (`OLLAMA_CONTEXT_LENGTH`):** `16384` tokens (balanced for high-res UI screenshots on 7 GB system RAM)
* **Sampling Temperature:** `0.2` (prevents layout hallucinations and enforces strict structured output)
* **KV Cache Optimization:** `OLLAMA_KV_CACHE_TYPE=q8_0` with `OLLAMA_FLASH_ATTENTION=1` to reduce working-memory overhead during vision analysis
