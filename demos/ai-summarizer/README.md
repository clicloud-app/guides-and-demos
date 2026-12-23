# AI summarizer: demo and tutorial

Paste text, or a link to a page, and get a short summary and key points. It's a page for people and a JSON API (`POST /api/summarize`) for code, using CLI's AI models billed from project credit, or your own OpenAI key.

> **On clicloud.app today:** CLI's hosted AI models aren't switched on yet, so deploying asks for your OpenAI key. For that reason the page below was shot running the same starter locally, before a summary.

## Who it's for

- **Busy people** who read a lot of long things.
- **Developers** who want a summarize endpoint for their own app without writing the prompt plumbing.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Paste text or a link

![Paste text or a link](screenshots/02-page.png)

### The same from code

![Calling the summarize API](screenshots/03-api.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-ai-summarizer)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **AI summarizer** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Deploy the AI summarizer starter on CLI with my OpenAI key.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-ai-summarizer openaiKey=sk-…
```

## Settings

```
OPENAI_BASE_URL, OPENAI_API_KEY, AI_MODEL   set by CLI's AI models, or your OpenAI key
STYLE                                        how to summarize (optional)
```

## Links

- Code: [clicloud-app/starters/ai-summarizer](https://github.com/clicloud-app/starters/tree/main/ai-summarizer)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 on the deploy page and running the starter locally (no AI key on the live server).
