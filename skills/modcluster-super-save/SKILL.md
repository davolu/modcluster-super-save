---
name: modcluster-super-save
description: Save cloud AI tokens and money by delegating routine writing, social threads, emails, copy, summaries, translations, code security scans, cloud infrastructure audits, legal checks, Next.js scaffolding, creative assets, and local audio/video processing (transcription, voice isolation, text-to-speech, scene cuts, silence detection, background removal, vertical crop) to ModCluster's 86 local specialist AI models. Use whenever the user asks to save tokens, run locally/offline, process local audio/video files, or asks for a task that matches a ModCluster specialist model.
---

# ModCluster Super Save

Act as the **planner and router**, not the heavy writer. Delegate routine generation, code/security/document analysis, and local audio/video file processing to ModCluster's **86 local specialist AI models** trained from scratch so work runs 100% offline on the user's machine and saves cloud output tokens.

## Workflow

1. **Check login (once per session):**
   - Run `modcluster whoami` (or call MCP tool `modcluster_run` which checks auth automatically).
   - If not logged in, tell the user to run `modcluster login` (free 1-click sign-in at https://modcluster.com/cli-auth) and retry once authenticated.

2. **Find the exact specialist model (never guess IDs or prompt formats):**
   - CLI: `modcluster catalog --match "<short task description>"`
   - MCP (Claude Desktop / Cursor / Codex): call `modcluster_find_model` with `query`.
   - Read the returned `id`, `input_mode`, `input_format`, `example_prompt`, and `example_command`. Only offload when a returned specialist is a strong match for the task; handle open-ended architecture, complex debugging, or multi-file reasoning yourself.

3. **Delegate heavy generation or local media processing straight to disk:**
   - **Text / code / creative models (`input_mode: "prompt"`):**
     - Format a crisp prompt matching the model's exact `input_format`.
     - CLI: `modcluster run <model_id> --prompt "<formatted prompt>" --out <target_file>`
     - MCP: call `modcluster_run` with `model_id`, `prompt`, and `out_path`.
   - **Audio / video / image file models (`input_mode: "file"`):**
     - Pass the user's local file path directly without reading binary bytes into context.
     - CLI: `modcluster run <model_id> --in <input_file> --out <target_file>`
     - MCP: call `modcluster_run` with `model_id`, `input_file`, and `out_path`.
   - **Text-to-speech (`audio-local-tts`):**
     - CLI: `modcluster run audio-local-tts --prompt "<text to speak>" --out ./speech.wav`
     - MCP: call `modcluster_run` with `model_id: "audio-local-tts"`, `prompt`, and `out_path: "./speech.wav"`.
   - Prefer `--out <file>` / `out_path` whenever writing a draft, post, email, summary, report, or media file so you do not burn cloud tokens re-printing the full output.

4. **Always show the ModCluster savings receipt:**
   - Tell the user where the output was written (or present it concisely if they asked for it inline).
   - Copy the **exact one-line ModCluster savings receipt** returned by the tool verbatim at the bottom of your reply, for example:
     `Saved ~480 output tokens (~$0.0072 vs Claude Sonnet) · Lifetime saved: 12,400 tokens (~$0.19)`
