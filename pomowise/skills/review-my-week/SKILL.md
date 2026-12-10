---
name: review-my-week
description: Reviews the person's week in Pomowise with the numbers, against their goal and the week before, and changes nothing. Use when the user asks how their week went, for a weekly review, how much they focused, whether they met their goal, when they focus best, or how good their estimates are. Uses Pomowise's get_stats, list_tasks and get_preferences tools. Needs the pomowise:read scope.
---

# Review my week

Scope:

- `pomowise:read`. This review writes nothing.

## 1. Fetch the numbers

- `get_stats` with `period` `week`: the seven days ending today, or ending on the date the person names. It holds each day's focus against its goal, the totals, the goal days and the days the goal was met, the streak, the best day, focus by hour and by project, the estimates against reality, and `previous`, the seven days before.
- `get_stats` again for the week before, with `date` seven days earlier, only if the person wants that week day by day.
- `list_tasks` with `status` `closed`, for the names of the tasks closed in the week (their `closedOn` falls in it).
- `get_preferences`, for the daily goal and the working days, if you need them to explain a day.

## 2. Write the readout

Short, numbers first, with the exact dates from `from` and `to`:

- **Focus time** of the week, against the week before (`previous`), and the daily average.
- **The goal:** on how many goal days it was met, and the streak. A day off and a day outside the working days have no goal: don't count them as missed.
- **The best day**, and **when focus happens**: group `focusByHour` into morning, afternoon and evening, and name the strongest.
- **Projects:** where the focus went, from `byProject`.
- **Estimates:** sessions estimated against sessions done for the tasks closed. Say whether tasks took more or less than planned.
- **Tasks closed:** how many, and the main ones by name if there are few.

Then one or two suggestions, labelled as suggestions, that follow from these numbers only, such as planning focus in the hours that work best, or estimating a kind of task higher.

Rules:

- Use only numbers you fetched. Don't invent benchmarks or causes.
- Show times in hours and minutes: the API gives seconds.
- Change nothing: no plan, no task, no setting.

## When a tool fails

Follow what the message says. In particular:

- **The subscription has ended:** say so; the person renews in the Pomowise app on their iPhone.
- **The connection was ended:** tell the person to connect Pomowise again: in claude.ai, under Customize, Connectors (in the Claude apps, in their connector settings); in Claude Code, run `/mcp`, select `pomowise`, choose **Clear authentication**, then **Authenticate** again. Don't retry before that.
- Don't repeat a failing call unchanged.
