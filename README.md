# ModCluster Super Save

Save cloud AI tokens and money in **Claude Code**, **Claude Desktop**, **Cursor**, and **Codex** by routing routine tasks to all **86 / 86** of [ModCluster](https://modcluster.com)'s verified local specialist AI models trained from scratch.

Instead of spending expensive cloud output tokens on social threads, cold emails, summaries, copywriting, translations, code security scans, cloud infrastructure audits, legal contract checks, support triage, Next.js app scaffolding, creative studio assets, or offline audio and video processing, your assistant acts as the planner and delegates the heavy work **100% locally and offline** on your own machine—writing straight to disk and printing a per-run and lifetime savings receipt right inside your chat:

```text
Saved ~1,850 output tokens (~$0.03 vs Claude Sonnet) · Lifetime saved: 48,200 tokens (~$0.72)
```

- **Website:** https://modcluster.com
- **Python SDK & CLI:** https://github.com/davolu/modcluster-sdk (`pip install "modcluster[all]"`)
- **Live Model Catalog:** **86 / 86 verified CPU-runnable specialist models** (updated automatically—new ModCluster specialist models appear without updating this skill).
- **Private & Offline:** Free 1-click sign-in at https://modcluster.com/cli-auth. Models download once to a 2 GB LRU cache (`~/.modcluster/cache`) and run **100% offline** on your CPU. ModCluster never sees your prompts, files, or outputs.

---

## Included Specialist Models (86 / 86 Full Catalog)

| Category | Models | What They Cover |
|---|---:|---|
| **Code Review & Secret Scanning** | 22 | Python, JS/TS, Go, Rust, and Java security, concurrency, reliability, and secret-leak scanners |
| **Creative Studios** | 16 | Website Studio (design systems, sections, 3D showcases, scroll choreography), Logo Studio, Whiteboard Explainer, Pitch Deck Studio, and 3D Motion Ad Studio |
| **Next.js App Builder** | 10 | App spec planning/extraction, database schema, API routes, auth, pages, UI components, build fixing, diff patching, and request routing |
| **Content & Chat** | 9 | Social threads, cold emails, copywriting, summaries, translations, YouTube packaging, and offline chat assistants |
| **Media & Audio (Local Files)** | 8 | Offline speech-to-text transcription, voice isolation, text-to-speech WAV synthesis, video scene-cut detection, silence detection, background matting, 9:16 vertical crop, and FFmpeg command generation |
| **Cloud Security & SecOps** | 7 | Terraform, Docker/Kubernetes, IAM, and CI/CD security auditors plus log triage, intrusion, and severity classifiers |
| **Privacy & DLP** | 4 | PII/secret detection, auto-redaction, DLP classification, and prompt-injection blocking |
| **Customer Support** | 4 | Intent classification, escalation detection, policy grounding, and support PII tagging |
| **Invoice Parsing** | 3 | Invoice header/vendor extraction, line-item parsing, and JSON formatting |
| **Legal Contract Review** | 3 | Clause extraction, risk flagging, and non-standard clause detection |

---

## Quick Setup (2 Minutes)

### 1. Install the local runner & log in (free)

Requires **Python 3.9+**. Recommended with [`uv`](https://docs.astral.sh/uv/):

```bash
uv tool install --python 3.12 "modcluster[all]"
modcluster login
which modcluster
```

Or with `pip` (make sure `python3 --version` is 3.9+):

```bash
python3 -m pip install -U "modcluster[all]"
modcluster login
which modcluster
```

`modcluster login` opens https://modcluster.com/cli-auth in your browser for a free 1-click sign-in and saves your personal token locally in `~/.modcluster/auth.json`.

*(macOS tip: if `modcluster login` shows `SSL: CERTIFICATE_VERIFY_FAILED`, run `"/Applications/Python 3.12/Install Certificates.command"` once—matching your Python version—then run `modcluster login` again.)*

*(Optional extras: for local audio/video file processing, install `ffmpeg` via `brew install ffmpeg` or `sudo apt install ffmpeg`. For local writing/content models, also install `llama.cpp` via `brew install llama.cpp` or `pip install "modcluster[gguf]"`.)*

---

### 2. Add ModCluster Super Save to your AI tool

#### Claude Code
```bash
/plugin marketplace add davolu/modcluster-super-save
```

Then chat normally or invoke `/modcluster-super-save`. Claude will automatically find the right specialist model, run it locally, write the result to disk, and display your token and dollar savings receipt.

#### Claude Desktop (Local MCP Server + Skill)
1. Open your `claude_desktop_config.json` file:
   - **In Claude Desktop:** click **Claude → Settings…** (`Cmd + ,` on macOS) → **Developer** → **Edit Config**
   - **macOS Terminal shortcut:** `open -a TextEdit ~/Library/Application\ Support/Claude/claude_desktop_config.json`
   - **Windows path:** `%APPDATA%\Claude\claude_desktop_config.json`
2. Add this entry using the exact path printed by `which modcluster` (for example `/Users/<you>/.local/bin/modcluster`):

```json
{
  "mcpServers": {
    "modcluster-super-save": {
      "command": "/Users/<you>/.local/bin/modcluster",
      "args": ["mcp"]
    }
  }
}
```

3. Optionally zip `skills/modcluster-super-save/` and upload it under **Customize → Skills → `+` → Upload a skill** so Claude automatically delegates matching tasks to ModCluster without needing to be reminded.
4. Restart Claude Desktop and chat normally—Claude can now call `modcluster_find_model`, `modcluster_run`, and `modcluster_stats` locally with no terminal needed.

#### Cursor / Codex / Windsurf
```bash
npx skills add davolu/modcluster-super-save
```

You can also connect the local MCP server (`modcluster mcp`) in Cursor or Codex MCP settings using the same JSON block above.

---

## Useful Commands

```bash
# Find the best specialist model + exact prompt or file command
modcluster catalog --match "twitter thread"
modcluster catalog --match "transcribe audio"

# Run a text specialist model offline
modcluster run content-social-thread-writer \
  --prompt "User: Turn these notes into an X thread and LinkedIn post.\nSource: ...\n\nAssistant:" \
  --out ./thread.json

# Run local audio & video specialist models on local files
modcluster run audio-offline-asr --in ./meeting.mp3 --out ./transcript.txt
modcluster run audio-voice-isolator --in ./noisy.wav --out ./clean.wav
modcluster run audio-local-tts --prompt "Hello from ModCluster running offline." --out ./speech.wav
modcluster run video-scene-cut-detector --in ./clip.mp4 --out ./cuts.json
modcluster run video-smart-vertical-crop --in ./landscape.mp4 --out ./vertical.mp4

# Check savings & account
modcluster stats
modcluster whoami
```

## License

Apache-2.0 — built by [ModCluster](https://modcluster.com).
