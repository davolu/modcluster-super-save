---
name: modcluster-super-save
description: Save cloud AI tokens and money by delegating routine writing, social threads, emails, copy, summaries, translations, code security scans, privacy redaction, and invoice extraction to ModCluster's local specialist small language models. Use whenever the user asks to save tokens, run locally/offline, or asks for a task that matches a ModCluster specialist model.
---

# ModCluster Super Save

Act as the **planner and router**, not the heavy writer. Delegate routine generation and analysis to ModCluster's local specialist small language models so output runs 100% offline on the user's machine and saves cloud output tokens.

## Workflow

1. **Check login (once per session):**
   - Run `modcluster whoami` (or call MCP tool `modcluster_run` which checks auth automatically).
   - If not logged in, tell the user to run `modcluster login` (free 1-click sign-in at https://modcluster.com/cli-auth) and retry once authenticated.

2. **Find the exact specialist model (never guess IDs or prompt formats):**
   - CLI: `modcluster catalog --match "<short task description>"`
   - MCP (Claude Desktop / Cursor / Codex): call `modcluster_find_model` with `query`.
   - Read the returned `id`, `input_format`, and `example_prompt`. Only offload when a returned specialist is a strong match for the task; handle open-ended architecture, complex debugging, or multi-file reasoning yourself.

3. **Delegate heavy generation straight to disk:**
   - Format a crisp prompt matching the model's exact `input_format`.
   - CLI: `modcluster run <model_id> --prompt "<formatted prompt>" --out <target_file>`
   - MCP: call `modcluster_run` with `model_id`, `prompt`, and `out_path`.
   - Prefer `--out <file>` / `out_path` whenever writing a draft, post, email, summary, or report so you do not burn cloud tokens re-printing the full output.

4. **Always show the ModCluster savings receipt:**
   - Tell the user where the output was written (or present it concisely if they asked for it inline).
   - Copy the **exact one-line ModCluster savings receipt** returned by the tool verbatim at the bottom of your reply, for example:
     `Saved ~480 output tokens (~$0.0072 vs Claude Sonnet) · Lifetime saved: 12,400 tokens (~$0.19)`
