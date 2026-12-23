# Webhook inbox + Postgres: demo and tutorial

Point any service's webhook at it and read exactly what arrived: method, path, headers and body, pretty-printed. Use it to see what Stripe, GitHub, Shopify or anyone else really sends before you write the code that handles it.

## Who it's for

- **Developers wiring up a webhook** who want to see real payloads first.
- **Anyone debugging an integration** ("did they even call us?").

## What it looks like

### Launch it: nothing to fill in

![Deploying the webhook inbox](screenshots/01-deploy.png)

### Everything that arrived, newest first

![Everything that arrived, newest first](screenshots/02-inbox.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-webhook-inbox)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Webhook inbox + Postgres** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Set up a webhook inbox on CLI so I can see what Stripe sends me.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-webhook-inbox
```

## Using it

1. Reveal `INBOX_TOKEN` in the app's **Variables** and give the service `https://<your app>/hook/<INBOX_TOKEN>` (add any path after it, like `/stripe`, to tell services apart).
2. Open `/inbox` and enter `ADMIN_KEY`.
3. When you're done testing, delete the app, or keep it as a permanent log of what each service sends.

## Settings

```
DATABASE_URL   set by CLI
INBOX_TOKEN    the secret in the webhook address (secret)
ADMIN_KEY      the password for /inbox (secret)
```

## Links

- Code: [clicloud-app/starters/webhook-inbox](https://github.com/clicloud-app/starters/tree/main/webhook-inbox)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
