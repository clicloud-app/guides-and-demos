# Next.js + Postgres: demo and tutorial

A working Next.js app (App Router, server actions) with a notes page stored in Postgres. Deploy it, then make it yours: it's the shortest path from `create-next-app` to a real app with a real database, online.

- Live demo: https://web-ba4515.clicloud.dev
- Code: [clicloud-app/starters/nextjs-postgres](https://github.com/clicloud-app/starters/tree/main/nextjs-postgres)

## Who it's for

- **Next.js developers** who want Postgres without setting up a database service.
- **Teams moving off another host** who want to see a Next.js deploy before moving theirs.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Notes, saved in Postgres

![The notes page with three notes](screenshots/02-notes.png)

### What's in it

![The project's files](screenshots/03-structure.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Next.js + Postgres** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=starter-nextjs-postgres](https://app.clicloud.app/deploy?template=starter-nextjs-postgres). It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Deploy the Next.js + Postgres starter on CLI and give me the link.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-nextjs-postgres
```

## Settings

```
DATABASE_URL   set by CLI from the template's database
```

See [Databases and backups](../../guides/databases-and-backups) for querying, backups and restore.

## Links

- Code: [clicloud-app/starters/nextjs-postgres](https://github.com/clicloud-app/starters/tree/main/nextjs-postgres)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 22 December 2026 from the live demo on CLI.
