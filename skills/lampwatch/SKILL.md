---
name: lampwatch
description: Set up Lampwatch monitors for the app being built, through the Lampwatch MCP tools. Use when the person asks to monitor their sign-up, sign-in, checkout or other critical journeys, to "set up Lampwatch", or after shipping a flow they want watched in production or staging.
---

# Setting up Lampwatch monitors

Lampwatch replays a website's critical journeys on a schedule and reports, with evidence, the
moment one stops ending where it should. You set monitors up for the person through the
`lampwatch_*` MCP tools. Work through these steps in order.

## 1. Check the connection

Call `lampwatch_workspace`. Tell the person which workspace you are connected to, and as whom,
and confirm it is the one they mean.

- **If the server asks them to sign in**, tell the person and wait. Their tool opens a browser tab
  on app.lampwatch.com where they sign in or sign up and allow it (in Claude Code, `/mcp` shows
  the Lampwatch server and starts the sign-in if it did not open). Never ask for a password or a
  token in the chat. Call `lampwatch_workspace` again once they say it is done.
- **If the tools are missing**, stop and point them to https://app.lampwatch.com/docs/agents to
  connect the Lampwatch MCP server.
- **If the server refuses the connection and no sign-in ever opens**, Lampwatch's sign-in for
  coding tools is not switched on yet: say so, and point to https://app.lampwatch.com/docs/agents
  for the API-key setup.
- **For CI and scripts**, where no one can sign in through a browser, use an API key from the Team
  page instead: connect the server with `claude mcp add --transport http lampwatch
  https://app.lampwatch.com/mcp --header "Authorization: Bearer $LAMPWATCH_API_KEY"` or a project
  `.mcp.json` with that header, not through this plugin, which signs in through the browser.

## 2. Find where the app runs

Lampwatch walks a public address, never localhost. Look for it in `vercel.json`, `fly.toml`,
`wrangler.toml` or `wrangler.jsonc`, `netlify.toml`, `.env*` values whose names end in `_URL`, and
the README. Prefer a staging host. If you only find production, say so and ask before using it.
Check `lampwatch_list_sites` for a site with that address; add it with `lampwatch_add_site` only if
it is not there.

## 3. Propose journeys from the code

Look for route and page files whose names contain signup, register, login, signin, checkout,
cart, onboarding, waitlist, contact, subscribe or reset; forms with a password field; and whatever
the person built in this session. Show the list, one line each, in the words a person would use
("Sign up with a new account and reach the welcome page"). Let the person trim it before you go on.

A good journey goal is one journey, in the imperative, naming the end state a person would see,
under 600 characters. Never put a password or other secret in the goal.

## 4. Credentials

For a journey that signs in or signs up with a known account, ask for a **test** account, or offer
to add a seed script that creates one. Pass it in the tool's `credentials` field, never in the
goal. Never use the person's own account.

## 5. Safe to repeat?

Ask once per journey: "Is it fine for this to run again and again on a schedule?" A journey that
buys something real, takes a payment, emails or messages real people, or deletes anything is not
safe: say so and leave it out. Set `safeToRepeat` from the answer. Pick a frequency with the person:
every hour is a good default; `lampwatch_workspace` shows what the plan allows.

## 6. Set each one up

Tell the person once that Lampwatch may accept its own success check when it is sure, and that
they will see the check before anything goes live. Then, for each journey, call
`lampwatch_setup_monitor` with `autoConfirmSuccess: true`. It walks the journey, saves the monitor
as a draft and tests it; it never publishes.

- If it stops for a choice of what proves success, show the options and ask; then call
  `lampwatch_confirm_success` and `lampwatch_create_monitor`, and poll `lampwatch_test_status`.
- If it refuses or fails, relay its words to the person exactly as they are.
- When the test passes, show the check it will make and how often it will run, and ask: "Publish
  it? It runs on a schedule and uses credits." Only on a yes, call `lampwatch_activate_monitor`.
  If it answers with a projected overage, only the workspace owner may accept it: relay it and wait.

## 7. Afterwards

Offer, and do only on a yes:

- adding `LAMPWATCH_API_KEY` as a CI secret, if their CI should check monitors;
- adding a short "Monitoring" section to the project's `AGENTS.md` or `CLAUDE.md` that names
  the monitors and links to them, so the next agent knows they exist.

When a monitor fails later, `/lampwatch:failures` (or `lampwatch_monitor_runs` with
`status: "failed"`, then `lampwatch_diagnose_run`) explains why, with a screenshot and video.
`/lampwatch:status` shows every monitor at a glance.
