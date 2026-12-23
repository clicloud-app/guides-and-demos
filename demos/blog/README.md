# Blog: demo and tutorial

A Markdown blog with an RSS feed. Every file in the `posts/` folder is a post: fork the starter, write, push, and CLI redeploys it. No database, no admin panel, nothing to keep patched.

## Who it's for

- **Writers and builders** who want a fast blog they own, on their own domain.
- **Product teams** that want a changelog or engineering blog next to their app.
- **Anyone who writes in Markdown already** and wants it online without a CMS.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### The front page lists every post, newest first

![The front page lists every post, newest first](screenshots/02-front-page.png)

### A post, rendered from Markdown

![A post, rendered from Markdown](screenshots/03-a-post.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-blog)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Blog** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Put a Markdown blog called Field notes online on CLI.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-blog title="Field notes"
```

## Make it yours

1. Fork [clicloud-app/starters](https://github.com/clicloud-app/starters), or deploy with **Put the code in my GitHub** so CLI makes the repository for you.
2. Add Markdown files to `blog/posts/`, each starting with a `title`, `date` and `summary`.
3. Push. Every push to main redeploys the blog.

## Settings

```
SITE_TITLE         the blog's name
SITE_DESCRIPTION   the line under it
SITE_URL           its public address, for the feed's links (optional)
```

It runs on the smallest plan and sleeps after 30 minutes without readers.

## Links

- Code: [clicloud-app/starters/blog](https://github.com/clicloud-app/starters/tree/main/blog)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
