---
name: replan-my-day
description: Replans what is left of today in Pomowise when the day changes, keeps what is done, and moves what no longer fits to another day. Use when the user asks to replan their day or the rest of it, says a meeting came up, they are running late, something took longer, or a task is done or no longer needed. Uses Pomowise's get_day, get_preferences, list_tasks, update_task, move_blocks and replan_rest_of_day tools. Needs the pomowise:read and pomowise:write scopes.
---

# Replan my day

Scopes:

- `pomowise:read` to read the day and the tasks;
- `pomowise:write` to change the plan and the tasks.

## 1. Read the day

- `get_day` for today: the plan's blocks, each `done`, `running` or `toCome`, with its task, and the timer if one runs. Blocks that are done or running stay as they are.
- `get_preferences`: when the working day ends, the timer's lengths, the working days and the days off ahead.

If the plan is empty, there is nothing to replan: plan the day instead, as in the plan-my-day skill.

## 2. Ask what changed

If the person hasn't said, ask in one question: a new meeting, a task that took longer, something urgent, an earlier end. Ask the current time if you don't know it.

## 3. Update the tasks first

- A task the person finished outside the plan: close it with `update_task`, `closed` true.
- A task that will take more or fewer sessions: change its `estimate` with `update_task`.
- A task no longer needed: close it. Never delete a task.

## 4. Move what no longer fits

Count the time left until the day ends, minus meetings. Blocks to come that don't fit move to another day with one `move_blocks` call: today's date, their ids from `get_day`, and the day to move them to. They arrive at the end of that day's plan, with their tasks.

Pick the next working day that is not a day off (from `get_preferences`); never move work onto a day off. If the person names a day, use it, and if it is outside the working days, ask first.

## 5. Replace the rest of today

Call `replan_rest_of_day` with the blocks still to come, in their new order: focus blocks of the timer's focus length for open tasks, a short break after each, a long break after every `sessionsPerCycle` focus blocks. Keep meetings clear with start times where needed. The blocks that are done or running stay before them by themselves.

## 6. Say what moved

In a few lines: what is planned for the rest of today, what moved to which day, and what was closed or re-estimated.

Never start, pause or stop the timer: the person does that in the app.

## When a tool fails

Follow what the message says. In particular:

- **A block has started** and cannot move: leave it, and move only blocks still to come.
- **The connection is read only:** changes need `pomowise:write`. Tell the person to connect Pomowise again and leave "Change" ticked: in claude.ai, under Customize, Connectors (in the Claude apps, in their connector settings), disconnect Pomowise and connect it again; in Claude Code, run `/mcp`, select `pomowise`, choose **Clear authentication**, then **Authenticate** again. Don't retry before that.
- **The subscription has ended:** say so; the person renews in the Pomowise app on their iPhone.
- Don't repeat a failing call unchanged.
