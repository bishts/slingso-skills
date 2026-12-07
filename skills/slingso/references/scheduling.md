# Scheduling: a task in the user's own AI assistant (optional)

The schedule itself lives in Slingso ([schedule.md](schedule.md)): the day, the time and the "Remind me" email. With Autopilot off, the user's AI assistant does the checking; where the surface can run a scheduled task, you may offer one as an extra, so the check runs on its own at that time. With Autopilot on (any plan), Slingso checks and finds the opportunities itself; no task is needed.

Offer it once, after the schedule is set, only on a surface that can do it. Never present it as the reminder setting.

## The task's prompt

A scheduled run starts cold: no memory of this conversation, and often without this skill loaded. Everything it needs to find its way is in the prompt, so write the task with this prompt word for word, filling only the bracketed parts from `workspace_get`. Never write your own shorter version.

> Run Slingso for workspace <code> (<brand>, <site>, <market> market): check what is due, then find the opportunities. Do not ask questions; use the defaults. At the end, post a three-line summary.
>
> How: Slingso is the MCP server named "slingso". Start by reading its guide (get_guide with no topic), then get_session, then read the guide topics check, browser, extract and opportunities, and follow them: they are the method, not this prompt. Use a browser on this computer through your own built-in browser or official browser extension, never screen control or a system permission. Ask each question exactly as the check plan gives it, in a new temporary chat per question, on the assistants the plan lists. Resume an open run rather than starting another, and finish every question before closing it. Never solve a captcha, sign in, or change any account setting: if an assistant blocks, skip it and say which one and why in the summary. If no browser is available or Slingso's tools are not loaded, do not improvise: find opportunities only if there are new recorded answers, leave the check due, and say so in the summary. Do not turn on Autopilot, choose a paid plan, or spend any balance.

Name the task "Slingso check", or "Slingso check: <brand>" when the user has more than one workspace. Its day and time are the schedule's (`schedule.next_run_at_local`), never a time of your own.

A scheduled run never asks the user anything. Every question's default is taken. Anything that needs a person (a decision, a missing fact) is left in the inbox.

## Per surface

| Surface | How | Notes |
|---|---|---|
| Claude desktop app (Cowork) | a scheduled task, at the schedule's day and time (`schedule.next_run_at_local`) | the desktop must be on and online for the browser. If the surface lets you create the task, create it and show its name; if not, tell the user the three fields to fill: the name, the schedule, the prompt above |
| Claude Code | a scheduled agent (routine) or the user's own cron calling `claude -p "<the prompt>"` | a check needs a browser tool (Claude in Chrome, else Playwright); without one the run can only find opportunities |
| claude.ai web, mobile | no recurring browser run | the "Remind me" email covers it; the user says `slingso check` from a desktop when reminded |
| Other CLI harnesses | the harness's own scheduler, if any | same prompt; same browser requirement |

If the surface cannot schedule, say nothing about tasks: the "Remind me" email is the reminder.

## When a scheduled run can't check

No browser, or the desktop was offline: find opportunities anyway if there are new checks, and leave the check due. The reminder email (if on) comes at the next scheduled time.

## Changing the schedule

Always through [schedule.md](schedule.md): it updates Slingso and the task together. Never leave a task running at a different day or time from `schedule`.
