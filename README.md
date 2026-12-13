# Lampwatch for coding agents

Let your coding agent set up [Lampwatch](https://app.lampwatch.com) monitors for the journeys that
matter in the app you're building: signing up, signing in, checking out. The agent finds them in
the code and asks which to keep. Lampwatch's own browser agent walks each one, works out what
success looks like and tests it. You decide what goes live.

> "Set up Lampwatch monitors for sign-up and login on staging."

## 1. Get an API key

In Lampwatch, open **Team → API keys** and create a key with the `read`, `sites:write` and
`monitors:write` scopes. Put it in your environment, never in a file you commit:

```bash
export LAMPWATCH_API_KEY=lw_live_…
```

## 2. Install

### Claude Code

```text
/plugin marketplace add Lampwatch/lampwatch-agent-skill
/plugin install lampwatch@lampwatch
```

This adds the `lampwatch` skill and connects the Lampwatch MCP server
(`https://app.lampwatch.com/mcp`, authenticated with `LAMPWATCH_API_KEY`). To connect the server
on its own instead:

```bash
claude mcp add --transport http lampwatch https://app.lampwatch.com/mcp --header "Authorization: Bearer $LAMPWATCH_API_KEY"
```

### Cursor, Codex and other agents

Connect the MCP server as [the docs](https://app.lampwatch.com/docs/agents#connect) describe, then:

- **Cursor:** copy [`cursor/lampwatch.mdc`](cursor/lampwatch.mdc) into your project's `.cursor/rules/`
  (it must keep the `.mdc` extension; Cursor ignores a plain `.md` there), and copy
  [`cursor/mcp.json`](cursor/mcp.json) to `.cursor/mcp.json`, or merge its `lampwatch` entry into yours.
  It reads the key as `${env:LAMPWATCH_API_KEY}` from your shell environment.
- **Anything that reads `AGENTS.md`** (Codex and others): paste
  [`AGENTS.snippet.md`](AGENTS.snippet.md) into your project's `AGENTS.md`.

## What stays with you

- **Publishing.** The agent stops at a tested draft and asks before anything runs on a schedule,
  because live monitors use credits.
- **Going over your credits**, which only the workspace owner can accept.
- **Which journeys are watched.** Only journeys that are safe to repeat: nothing that buys,
  pays, messages real people or deletes.
- **Credentials.** The agent passes test accounts only, in their own field. Lampwatch stores them
  encrypted and never logs them.

Everything the agent does shows in your Lampwatch activity as you, "via API key", with the key's name.

## Files

| File | For |
| --- | --- |
| `skills/lampwatch/SKILL.md` | The Claude Code skill |
| `.mcp.json` | The MCP server the plugin connects |
| `cursor/lampwatch.mdc` | The same instructions as a Cursor project rule |
| `cursor/mcp.json` | The MCP server in Cursor's `.cursor/mcp.json` form |
| `AGENTS.snippet.md` | The same instructions for `AGENTS.md` |

All three instruction files carry the same steps; change them together.

Docs: https://app.lampwatch.com/docs/agents · Reference for language models: https://app.lampwatch.com/llms-full.txt
