---
name: plan-my-day
description: Plans a day in Pomowise as focus blocks and breaks, around the person's meetings, within their working hours and towards their daily focus goal. Use when the user asks to plan their day, today or another day, to schedule their tasks, or what to work on today. Uses Pomowise's get_preferences, get_day, list_projects, list_tasks, get_stats, create_tasks and set_day_plan tools, and update_preferences or remove_days_off when the person agrees. Needs the pomowise:read scope, and pomowise:write to add tasks and save the plan.
---

# Plan my day

Scopes:

- `pomowise:read` to read the settings, the tasks and the day;
- `pomowise:write` to add tasks and save the plan.

## 1. Read before asking

Call these first, so you ask only what they don't answer:

- `get_preferences`: today's date and the time zone, the working days and hours, the daily focus goal, the timer's lengths (focus, short break, long break, sessions per cycle) and the days off ahead. Every date you send is in that time zone.
- `get_day` for the day to plan (today unless the person names another day): whether it is a working day, a day off or neither, and the plan it already has.
- `list_projects` and `list_tasks` (open tasks): what is already there, with each task's estimate in focus sessions.
- `get_stats` with `period` `week`: under `estimates`, the sessions estimated against the sessions done for the tasks closed. If tasks took more sessions than estimated, plan more for similar work, and say so.

## 2. Check the day

- **A day off:** say so and plan nothing. Only if the person wants to work that day anyway, offer to remove the day off with `remove_days_off`, and do it once they confirm.
- **Outside the working days:** ask the person whether they want to work that day before planning it.
- **A past day:** it cannot be planned.
- **A day already under way** (a block is done or running in `get_day`): plan only what is left, as in the replan-my-day skill, with `replan_rest_of_day`.
- **A plan the person wrote** (`writtenBy` is `person`): ask before replacing it.

## 3. Ask only what is missing

- What must get done that day, if the open tasks don't already say so.
- Fixed meetings, with their times. If the person has a calendar connected to Claude, read that day's events instead of asking, and say which ones you planned around.
- When the day ends, if it differs from their usual hours.

If the person states new usual hours or a new daily goal, offer to save them with `update_preferences`, and do it once they confirm. The goal is whole hours.

## 4. Add the new tasks

Add the tasks the person names that aren't in `list_tasks` yet with one `create_tasks` call: a short title, an estimate in focus sessions (1 to 12), a project if they named one. Don't add a task twice.

## 5. Build the plan

- **Blocks:** a focus block lasts the timer's focus length and names its task; after each comes a short break, and after every `sessionsPerCycle` focus blocks a long break, with the timer's lengths. A break has no task.
- **Time:** start at the day's start (for today, at the current time if later; ask the time if you don't know it), stop by its end, and keep meetings clear. Give a block a start time only where it must begin then, such as after a meeting; the others follow the block before.
- **Amount:** aim for the daily goal's focus time and no more. Leave the rest of the open tasks for later.
- **Order:** what must be done that day first, then by the person's priorities.
- **Size:** at most 40 blocks.

## 6. Save and explain

Save it with `set_day_plan` for that date. Then explain it in a few lines: how many focus blocks and how much focus against the goal, what is planned when, and what did not fit. Don't repeat the whole plan unless asked: the person sees it in the app.

Never start the timer: the person starts each session in the app.

## When a tool fails

Follow what the message says. In particular:

- **The connection is read only:** saving needs `pomowise:write`. Tell the person to connect Pomowise again and leave "Change" ticked: in claude.ai, under Customize, Connectors (in the Claude apps, in their connector settings), disconnect Pomowise and connect it again; in Claude Code, run `/mcp`, select `pomowise`, choose **Clear authentication**, then **Authenticate** again. Don't retry before that.
- **The subscription has ended:** say so; the person renews in the Pomowise app on their iPhone.
- **A task is not found:** find the right id with `list_tasks`. Don't repeat a failing call unchanged.
