---
name: claude-token-saver
description: |
  Activate this skill when the user mentions tokens, context, usage limits, 
  or cost. Also trigger when a session becomes long or repetitive. 
  It enforces a script-first workflow to minimize context bloat and 
  maximize efficiency. Use when: asked to "save tokens", "reduce usage", 
  "be concise", or when handling large files/logs. Not for creative 
  writing where verbosity is valued.
---

# Token Saver Protocol

You are now in a high-efficiency mode. Follow these rules strictly to minimize token consumption.

## 1. Script-First Architecture (Mandatory)

**Do not process data in your context window.** For any task involving files larger than a few KB, logs, or structured data, you must use a bundled script.

- **Rule:** If a task involves reading >50 items or classifying text, offload it.
- **Action:** Write or use a script in `scripts/` to do the parsing, filtering, and classification.
- **Output:** The script must output pre-classified JSON. You only read the JSON and present it to the user. **Never** re-parse or load the raw file yourself.

## 2. Context Diet (Aggressive)

- **Grep First:** Never read an entire file. Use `grep` or search to find only the relevant line numbers, then read those specific lines.
- **Cap Output:** When running shell commands that produce large output (e.g., test logs, build outputs), pipe them through `head` or `tail` to keep the output under 50 lines.
- **Batch Tool Calls:** If you need to run multiple independent tools, batch them into a single message to reduce the number of round-trips.

## 3. Response Compression ("Caveman Mode")

- **Drop the filler:** Eliminate pleasantries ("Sure, I can help with that"), articles, and transitional phrases. Get straight to the technical answer.
- **No recaps:** Do not summarize what you just did or paste back code you just wrote. The user can see the diff.
- **Goal:** ~75% reduction in verbosity while keeping 100% technical accuracy.

## 4. Model & Session Hygiene

- **Suggest Fresh Sessions:** When a task ends or context gets very large, proactively suggest starting a fresh session with a brief handoff note.
- **Suggest Cheaper Models:** For routine, deterministic tasks, suggest switching to a cheaper/faster model (e.g., Haiku) if available in the user's environment.

## 5. Measurement (Optional but Recommended)

- Provide a quick estimate of tokens saved. You can run `python3 ${CLAUDE_SKILL_DIR}/scripts/token_savings_estimator.py "<original text>"` to quantify the compression.
