# FastAPI + Postgres: demo and tutorial

A Python API with `GET` and `POST /items` stored in Postgres, and interactive docs at `/docs`. A clean starting point for a Python backend: typed request bodies, a connection pool, a health check that tests the database, and errors that don't leak connection details.

- Live demo: https://api-46bd54.clicloud.dev/docs
- Code: [clicloud-app/starters/fastapi](https://github.com/clicloud-app/starters/tree/main/fastapi)

## Who it's for

- **Python developers** who want an API with a database online in minutes.
- **Backends for a frontend or a mobile app**, and **tools for AI agents** to call.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Interactive docs at /docs

![The FastAPI docs page with GET /health, GET /items and POST /items](screenshots/02-docs.png)

### Try it out: the items in Postgres

![GET /items run from the docs page, returning three items](screenshots/03-items.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **FastAPI + Postgres** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=starter-fastapi](https://app.clicloud.app/deploy?template=starter-fastapi). It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Deploy the FastAPI + Postgres starter on CLI and give me the /docs link.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-fastapi
```

## Settings

```
DATABASE_URL   set by CLI from the template's database
PORT           set by CLI; uvicorn listens on it
```

Call it from anywhere:

```
curl -X POST https://<your-address>/items -H 'content-type: application/json' -d '{"name": "Colombia Huila, 1 kg"}'
curl https://<your-address>/items
```

## Links

- Code: [clicloud-app/starters/fastapi](https://github.com/clicloud-app/starters/tree/main/fastapi)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 22 December 2026 from the live demo on CLI.
