# AI chatbot: demo and tutorial

A chat page that talks to an AI model with your own instructions ("You are the friendly helper for my bakery…"). The model is any OpenAI-compatible API: CLI's own AI models where the server offers them, or your OpenAI key.

- Code: [clicloud-app/starters/ai-chat](https://github.com/clicloud-app/starters/tree/main/ai-chat)

> **On clicloud.app today:** CLI's hosted AI models aren't switched on yet, so the deploy asks for your OpenAI key. There's no public live demo for that reason: it would answer on someone's key.

## Who it's for

- **Small businesses** that want a helper on their site that knows their menu, hours or policies.
- **Anyone prototyping a bot** before building a real product.
- **Agents** asked to "make me a chatbot": one template call with the instructions filled in.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### The chat page

![The chat page with its greeting and message box](screenshots/02-chat-page.png)

### What happens when someone sends a message

![How the chatbot calls the model](screenshots/03-how-it-works.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **AI chatbot** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=starter-ai-chat](https://app.clicloud.app/deploy?template=starter-ai-chat). It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Make me an AI chatbot on CLI that answers questions for Harbor Coffee Roasters about brewing, beans and orders.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-ai-chat instructions="You are the friendly helper for Harbor Coffee Roasters."
```

## Settings

```
SYSTEM_PROMPT     what the bot should do (the deploy form fills it)
OPENAI_API_KEY    your OpenAI key (secret), unless CLI's AI models are on
OPENAI_BASE_URL   any OpenAI-compatible API (default https://api.openai.com/v1)
AI_MODEL          the model (default gpt-4o-mini)
```

## Links

- Code: [clicloud-app/starters/ai-chat](https://github.com/clicloud-app/starters/tree/main/ai-chat)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 22 December 2026 from the live demo on CLI.
