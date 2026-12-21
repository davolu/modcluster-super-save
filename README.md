# ModCluster Super Save

Save cloud AI tokens and money in **Claude Code**, **Claude Desktop**, **Cursor**, and **Codex** by routing routine tasks to [ModCluster](https://modcluster.com)'s **79 verified local specialist small language models** trained from scratch.

Instead of spending expensive cloud output tokens on social threads, cold emails, summaries, copywriting, translations, code security scans, cloud infrastructure audits, legal contract checks, support triage, Next.js app scaffolding, FFmpeg commands, or creative studio assets, your assistant acts as the planner and delegates the heavy generation **100% locally and offline** on your own machine—writing straight to disk and printing a per-run and lifetime savings receipt right inside your chat:

```text
Saved ~1,850 output tokens (~$0.03 vs Claude Sonnet) · Lifetime saved: 48,200 tokens (~$0.72)
```

- **Website:** https://modcluster.com
- **Python SDK & CLI:** https://github.com/davolu/modcluster-sdk (`pip install modcluster`)
- **Live Model Catalog:** **79 verified CPU-runnable specialist models** (updated automatically—new ModCluster specialist models appear without updating this skill).
- **Private & Offline:** Free 1-click sign-in at https://modcluster.com/cli-auth. Models download once to a 2 GB LRU cache (`~/.modcluster/cache`) and run **100% offline** on your CPU. ModCluster never sees your prompts or outputs.

---

## Included Specialist Models (79 / 86 Catalog)

| Category | Models | What They Cover |
|---|---:|---|
| **Code Review & Secret Scanning** | 22 | Python, JS/TS, Go, Rust, and Java security, concurrency, reliability, and secret-leak scanners |
| **Creative Studios** | 16 | Website Studio (design systems, sections, 3D showcases, scroll choreography), Logo Studio, Whiteboard Explainer, Pitch Deck Studio, and 3D Motion Ad Studio |
| **Next.js App Builder** | 10 | App spec planning/extraction, database schema, API routes, auth, pages, UI components, build fixing, diff patching, and request routing |
| **Content & Chat** | 9 | Social threads, cold emails, copywriting, summaries, translations, YouTube packaging, and offline chat assistants |
| **Cloud Security & SecOps** | 7 | Terraform, Docker/Kubernetes, IAM, and CI/CD security auditors plus log triage, intrusion, and severity classifiers |
| **Privacy & DLP** | 4 | PII/secret detection, auto-redaction, DLP classification, and prompt-injection blocking |
| **Customer Support** | 4 | Intent classification, escalation detection, policy grounding, and support PII tagging |
| **Invoice Parsing** | 3 | Invoice header/vendor extraction, line-item parsing, and JSON formatting |
| **Legal Contract Review** | 3 | Clause extraction, risk flagging, and non-standard clause detection |
| **Media Scripting** | 1 | Ready-to-run FFmpeg command generation from plain-English descriptions |

*(The remaining 7 catalog models operate on raw video frames or audio waveforms rather than text prompts and are available in ModCluster's browser studio apps.)*

---

## Quick Setup (2 Minutes)

### 1. Install the local runner & log in (free)

```bash
pip install -U "modcluster[all]"
modcluster login
```

`modcluster login` opens https://modcluster.com/cli-auth in your browser for a free 1-click sign-in and saves your personal token locally in `~/.modcluster/auth.json`.

*(For local writing/content models, also install `llama.cpp` via `brew install llama.cpp` on macOS/Linux or `pip install "modcluster[gguf]"`.)*

---

### 2. Add ModCluster Super Save to your AI tool

#### Claude Code
```bash
/plugin marketplace add davolu/modcluster-super-save
```

Then chat normally or invoke `/modcluster-super-save`. Claude will automatically find the right specialist model, run it locally, write the result to disk, and display your token and dollar savings receipt.

#### Claude Desktop (Local MCP Server)
Add this to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "modcluster-super-save": {
      "command": "modcluster",
      "args": ["mcp"]
    }
  }
}
```

Restart Claude Desktop and chat normally—Claude can now call `modcluster_find_model`, `modcluster_run`, and `modcluster_stats` locally with no terminal needed.

#### Cursor / Codex / Windsurf
```bash
npx skills add davolu/modcluster-super-save
```

You can also connect the local MCP server (`modcluster mcp`) in Cursor or Codex MCP settings using the same JSON block above.

---

## Useful Commands

```bash
modcluster catalog --match "twitter thread"   # Find the best specialist model + exact prompt format
modcluster run content-social-thread-writer \
  --prompt "User: Turn these notes into an X thread and LinkedIn post.\nSource: ...\n\nAssistant:" \
  --out ./thread.json                         # Run locally offline & print savings receipt
modcluster stats                              # View lifetime runs, tokens saved, $ saved, and cache usage
modcluster whoami                             # Check your logged-in ModCluster account
```

## License

Apache-2.0 — built by [ModCluster](https://modcluster.com).
