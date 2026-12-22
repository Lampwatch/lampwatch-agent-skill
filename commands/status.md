---
description: How is my Lampwatch monitoring? Every monitor, its last run, what is failing, credits left
---

Call the `lampwatch_status` tool (no arguments) and show the person its answer.

- Keep its order: the newest failure first. Do not drop monitors or reword its numbers.
- If a monitor is failing, say since when, and offer to look into it with `/lampwatch:failures`.
- If nothing is set up yet, offer `/lampwatch:setup`.
- If the tools are missing, or they ask the person to sign in, say so and wait: the sign-in opens
  in the person's browser. Do not ask for a password or a token in the chat.
- If it refuses, relay its words exactly.
