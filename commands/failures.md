---
description: Why are my Lampwatch monitors failing? The failing step, console errors and screenshot
argument-hint: "[monitor name]"
---

Show the person why their Lampwatch monitors are failing.

1. Call `lampwatch_status` to find the failing monitors and their ids. If the person named one after
   the command (here: $ARGUMENTS), keep only that one; if none is failing, say so and stop.
2. For each failing monitor, call `lampwatch_monitor_runs` with its `monitorId` and
   `status: "failed"`. Show, for the newest failure: when it ran, the plain-words summary, the
   step it most likely failed on, the console errors, and the screenshot and video links. Look at
   the screenshot it returns.
3. To tell a site outage from a page change from a success check that never appeared, call
   `lampwatch_diagnose_run` with that run's id and say which it is.
4. If the cause is in this project's code, say where you think it is and offer to fix it. Change
   nothing until the person says yes.

Relay refusals word for word. If the tools are missing or ask the person to sign in, say so and
wait. These calls only read; they never publish, pause or resume a monitor.
