# Link shortener + Postgres: demo and tutorial

Short links on your own domain, with a count of how often each was opened. Make them from a private admin page; they're stored in your own Postgres.

## Who it's for

- **Anyone sharing links in posts, print or talks** who wants short, branded links and to know which ones get used.
- **Teams** tired of paying for a link shortener.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Make links and see how often they're opened

![Make links and see how often they're opened](screenshots/02-admin.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-url-shortener)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Link shortener + Postgres** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Set up a link shortener on CLI and add my domain go.example.com.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-url-shortener
```

## Take it live

Add a short domain under the app's **Domains** (see [Going live](../../guides/going-live)). Each link then works as `https://go.yourdomain.com/name`.

## Settings

```
DATABASE_URL   set by CLI
ADMIN_KEY      the password for /admin (secret)
```

## Links

- Code: [clicloud-app/starters/url-shortener](https://github.com/clicloud-app/starters/tree/main/url-shortener)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
