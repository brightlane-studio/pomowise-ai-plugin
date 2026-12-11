# Pomowise for Claude

Pomowise is a pomodoro timer for iPhone, Apple Watch and Mac. This plugin lets Claude plan your day in it: Claude turns what must get done into focus blocks around your meetings, replans the rest of the day when things change, and reviews your week with you. You run the timer in the app; Claude does the planning.

## Install

In Claude Code, add Pomowise's marketplace, then install the plugin from it:

```
/plugin marketplace add https://plugins.pomowise.com/marketplace.json
/plugin install pomowise@pomowise
```

## What it adds

- **Plan my day:** Claude reads your working hours, your projects, your open tasks and how last week's estimates went, asks only what it still needs (what must be done today, fixed meetings, when your day ends), adds the new tasks and writes the day's plan.
- **Replan my day:** when the day changes, Claude keeps what is done, replaces the blocks still to come, and moves what no longer fits to another day.
- **Review my week:** a short readout of your focus time against your goal, your best day, when you focus most, and how your estimates compared with what it took. It changes nothing.

## What you need

- A Pomowise account with a running trial or subscription. You start both in the Pomowise app on your iPhone.
- To connect the Pomowise connector the first time you use it: you sign in with the same account you use in the app: Apple, or an email and a code. Then you choose whether Claude may only see your data or also change it. You can end the connection at any time in the app, under Settings, Connected apps.

## What it sends, and where

The plugin has no code of its own. It connects Claude to one server, `https://mcp.pomowise.com`, Pomowise's MCP server, with your own sign-in. Through it Claude reads and changes your Pomowise tasks, projects, day plans, days off, planning settings and focus stats, and nothing else. It cannot start or pause your timer, change your timer's lengths, or delete a task. Nothing else is contacted.

Your task titles, notes and plans are your own: see the [privacy policy](https://pomowise.com/privacy) for how Pomowise keeps them.

## Help

Write to support@pomowise.com, or see [pomowise.com/support](https://pomowise.com/support).
