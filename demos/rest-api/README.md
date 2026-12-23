# REST API + Postgres: demo and tutorial

A JSON API with create, read, update and delete on Postgres, behind an API key. It's a small tasks API, written so you can copy its routes for your own data: validation, clear errors with codes, paging and CORS are already done.

## Who it's for

- **Developers starting a backend** for a mobile app, a frontend or an agent.
- **Anyone learning APIs** who wants a real one to call.

## What it looks like

### Deploy it, and it describes itself

![Deploying the REST API and calling its root](screenshots/01-deploy.png)

### Create, update and list, with the key

![Calls to the live API](screenshots/02-calls.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-rest-api)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **REST API + Postgres** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Deploy a REST API with Postgres on CLI for my todo app.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-rest-api
```

## Make it yours

Copy the `/tasks` routes in `server.js` for your own resources, and add a table to `SCHEMA`. Set `CORS_ORIGIN` to call it from a browser app.

## Settings

```
DATABASE_URL   set by CLI
API_KEY        sent as Authorization: Bearer … (secret)
CORS_ORIGIN    a site allowed to call it from the browser (optional)
```

## Links

- Code: [clicloud-app/starters/rest-api](https://github.com/clicloud-app/starters/tree/main/rest-api)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
