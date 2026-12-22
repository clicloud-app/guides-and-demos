# SaaS starter: demo and tutorial

A Next.js app where people sign in with an emailed code and keep their own notes in Postgres, and get a welcome email. Sign-in and email are CLI's: no auth provider to sign up for, no email service to wire up. It's the skeleton of a SaaS with the boring parts done.

- Live demo: https://web-2-a737f8.clicloud.dev
- Code: [clicloud-app/starters/saas](https://github.com/clicloud-app/starters/tree/main/saas)

## Who it's for

- **Founders** who want sign-in, per-user data and email on day one.
- **Developers** who'd rather not stitch together an auth service, an email service and a database.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### The home page

![Harbor Notes home page with a Sign in button](screenshots/02-home.png)

### Sign in with an emailed code

![The sign-in page asking for an email](screenshots/03-sign-in.png)

### Your users, in the project's settings

![Sign-in for your app in project settings](screenshots/04-users.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **SaaS starter** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=starter-saas](https://app.clicloud.app/deploy?template=starter-saas). It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Start a SaaS on CLI called Harbor Notes with email sign-in and Postgres.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-saas title="Harbor Notes"
```

## Settings

```
DATABASE_URL      set by CLI from the template's database
CLI_AUTH_ISSUER   the project's sign-in address (set by the template)
CLI_EMAIL_URL     CLI's email API (set by the template)
CLI_EMAIL_KEY     its key (secret, set by the template)
EMAIL_FROM        the welcome email's sender, on a domain you've added under Email (optional)
APP_NAME          the name in the header and emails
```

## Links

- Code: [clicloud-app/starters/saas](https://github.com/clicloud-app/starters/tree/main/saas)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 22 December 2026 from the live demo on CLI.
