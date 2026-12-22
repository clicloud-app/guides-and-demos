# Cron worker: demo and tutorial

A Python job CLI runs on a schedule (hourly by default), with each run's output, duration, cost and exit code in the dashboard. The example checks that a web page answers; replace it with your own work: reports, syncs, cleanups, reminders.

- Code: [clicloud-app/starters/cron-worker](https://github.com/clicloud-app/starters/tree/main/cron-worker)

## Who it's for

- **Anyone with a script that should run on a timer**, without keeping a machine on for it.
- **Teams replacing a crontab** on a server they'd rather not maintain.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### The job and its schedule

![Cron jobs in the service settings](screenshots/02-schedule.png)

### Each run's result and output

![A cron run that succeeded, with its output](screenshots/03-run.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Cron worker** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=starter-cron-worker](https://app.clicloud.app/deploy?template=starter-cron-worker). It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Run a Python job every hour on CLI that checks my site answers.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-cron-worker url="https://example.com"
```

## Make it yours

Replace the body of `run()` in `job.py`. Anything it prints shows up in the run's output; `sys.exit(1)` marks the run failed. Change the schedule under Settings → Cron jobs, or add more jobs with their own commands.

## Settings

```
CHECK_URL   the page the example job checks
```

## Links

- Code: [clicloud-app/starters/cron-worker](https://github.com/clicloud-app/starters/tree/main/cron-worker)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 22 December 2026 from a live deploy on CLI.
