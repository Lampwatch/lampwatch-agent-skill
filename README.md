# Lampwatch for coding agents

Let your coding agent set up [Lampwatch](https://app.lampwatch.com) monitors for the journeys that
matter in the app you're building: signing up, signing in, checking out. The agent finds them in
the code and asks which to keep. Lampwatch's own browser agent walks each one, works out what
success looks like and tests it. You decide what goes live.

> "Set up Lampwatch monitors for sign-up and login on staging."

## Install

### Claude Code

```text
/plugin marketplace add Lampwatch/lampwatch-agent-skill
/plugin install lampwatch@lampwatch
```

This adds the `lampwatch` skill, three commands and the Lampwatch MCP server
(`https://app.lampwatch.com/mcp`). The first time the server is used, Claude Code opens a browser
tab where you sign in to Lampwatch (or sign up) and allow it; `/mcp` starts it again if needed.

> **Needs Lampwatch's sign-in for coding tools (OAuth).** Until that is switched on at
> app.lampwatch.com, the server refuses the plugin's connection without offering a sign-in; use the
> API-key setup below instead.

To connect the server on its own instead:

```bash
claude mcp add --transport http lampwatch https://app.lampwatch.com/mcp
```

Then ask: "Set up Lampwatch monitors for this project", or use the commands:

| Command | Does |
| --- | --- |
| `/lampwatch:setup` | Finds the journeys worth watching, sets each up as a tested draft, asks before publishing |
| `/lampwatch:status` | Every monitor, its last run, what is failing, credits left |
| `/lampwatch:failures` | Why a monitor fails: the step, console errors, screenshot, and whether the site or the page changed |

### With an API key (CI and scripts)

Where no one can sign in through a browser, create a key in Lampwatch under **Team → API keys**
with the `read`, `sites:write` and `monitors:write` scopes, and put it in your environment, never
in a file you commit:

```bash
export LAMPWATCH_API_KEY=lw_live_…
```

Then connect the server with the key, instead of installing the plugin (the plugin signs in
through the browser, and Claude Code does not fall back to that sign-in when a configured
`Authorization` header is refused, so the plugin carries no header):

```bash
claude mcp add --transport http lampwatch https://app.lampwatch.com/mcp --header "Authorization: Bearer $LAMPWATCH_API_KEY"
```

### Cursor, Codex and other agents

Connect the MCP server as [the docs](https://app.lampwatch.com/docs/agents#connect) describe (your tool asks you to sign in in the browser), then:

- **Cursor:** copy [`cursor/lampwatch.mdc`](cursor/lampwatch.mdc) into your project's `.cursor/rules/`
  (it must keep the `.mdc` extension; Cursor ignores a plain `.md` there), and copy
  [`cursor/mcp.json`](cursor/mcp.json) to `.cursor/mcp.json`, or merge its `lampwatch` entry into yours.
  That file reads an API key as `${env:LAMPWATCH_API_KEY}` from your shell environment; to sign
  in through the browser instead, drop its `headers`.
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

Everything the agent does shows in your Lampwatch activity as you, with the tool you signed in from
or the API key's name.

## Files

| File | For |
| --- | --- |
| `skills/lampwatch/SKILL.md` | The Claude Code skill |
| `commands/*.md` | `/lampwatch:setup`, `/lampwatch:status`, `/lampwatch:failures` |
| `.mcp.json` | The MCP server the plugin connects (signs in through the browser, no key) |
| `cursor/lampwatch.mdc` | The same instructions as a Cursor project rule |
| `cursor/mcp.json` | The MCP server in Cursor's `.cursor/mcp.json` form |
| `AGENTS.snippet.md` | The same instructions for `AGENTS.md` |

All three instruction files carry the same steps; change them together.

Docs: https://app.lampwatch.com/docs/agents · Reference for language models: https://app.lampwatch.com/llms-full.txt
