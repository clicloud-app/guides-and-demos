# Waitlist + Postgres: demo and tutorial

A sign-up page that saves emails to Postgres, with a private page to see them and download them as CSV. One template call creates the app, the database, the connection between them and a password for the admin page.

- Live demo: https://waitlist-a78992.clicloud.dev
- Code: [clicloud-app/starters/waitlist](https://github.com/clicloud-app/starters/tree/main/waitlist)

## Who it's for

- **Pre-launch products** collecting early-access emails.
- **Anyone who wants their sign-ups in their own database**, not a third-party form tool.
- **A first app with a database**: it shows how CLI connects them for you.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### The sign-up page

![The waitlist sign-up page](screenshots/02-signup.png)

### They're on the list

![You're on the list confirmation](screenshots/03-joined.png)

### Every sign-up is in your Postgres

![The signups table queried in the dashboard](screenshots/04-signups-in-postgres.png)

### Your private admin page

![The /admin page asking for ADMIN_KEY](screenshots/05-admin.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Waitlist + Postgres** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=starter-waitlist](https://app.clicloud.app/deploy?template=starter-waitlist). It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Put up a waitlist for Harbor Coffee subscriptions on CLI with a Postgres database.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-waitlist title="Harbor Coffee subscriptions"
```

## Settings

```
DATABASE_URL   set by CLI from the template's database
ADMIN_KEY      the password for /admin, made at deploy (secret)
SITE_TITLE     the headline (the deploy form fills it)
```

Point the Landing page template's button at this page's address, and you have a launch page and a list in two deploys.

## Links

- Code: [clicloud-app/starters/waitlist](https://github.com/clicloud-app/starters/tree/main/waitlist)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 22 December 2026 from the live demo on CLI.
