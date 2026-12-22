# Landing page: demo and tutorial

A fast one-page site with a headline, three features and a sign-up button, online in about a minute. Name it in the deploy form, then edit one HTML file to make it yours. It's the quickest way to see CLI work end to end: deploy, a live HTTPS address, your own domain, and it sleeps for free when nobody's visiting.

- Live demo: https://site-8996ee.clicloud.dev
- Code: [clicloud-app/starters/landing-page](https://github.com/clicloud-app/starters/tree/main/landing-page)

## Who it's for

- **Anyone launching something** who needs a page today and a real domain tomorrow.
- **First-time CLI users**: the smallest thing that shows the whole loop.
- **Agents** asked to "make me a landing page": it's one template call.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Your page, live on HTTPS

![The landing page: headline, tagline and Get early access](screenshots/02-page-top.png)

### Three features and a call to action

![Three feature columns and a Be first to try it section](screenshots/03-page-bottom.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Landing page** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=starter-landing-page](https://app.clicloud.app/deploy?template=starter-landing-page). It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Put a landing page for my coffee shop, Harbor Coffee Roasters, online on CLI.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-landing-page title="Harbor Coffee Roasters"
```

## Make it yours

1. Fork [clicloud-app/starters](https://github.com/clicloud-app/starters) and edit `landing-page/public/index.html` and `style.css`.
2. In the app's **Settings**, change the source to your fork. Every push redeploys.
3. Add your domain: see [Going live](../../guides/going-live).

## Settings

```
SITE_TITLE   the headline and page title (the deploy form fills it)
```

It runs on the smallest plan (0.25 CPU, 256 MB, about $0.03 an hour while awake) and sleeps after 30 minutes without visitors, for free.

## Links

- Code: [clicloud-app/starters/landing-page](https://github.com/clicloud-app/starters/tree/main/landing-page)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 22 December 2026 from the live demo on CLI.
