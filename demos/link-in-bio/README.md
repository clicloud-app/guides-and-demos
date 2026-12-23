# Link in bio: demo and tutorial

One page with your name, a line about you and your links, for your social profiles. Everything is set from variables in the deploy form, so there's no code to touch, and it works on your own domain.

## Who it's for

- **Creators and founders** who want their own link page instead of a third-party one.
- **Projects and tokens** that need one place for their website, docs, X and Discord.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Your page

![Your page](screenshots/02-the-page.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-link-in-bio)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Link in bio** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Make me a link-in-bio page on CLI with my website, X and GitHub.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-link-in-bio name="Ada" links="X|https://x.com/ada"
```

## Settings

```
NAME         your name
BIO          one line about you
LINKS        Label|https://url pairs, separated by ;
AVATAR_URL   an https image (optional)
ACCENT       a CSS colour, like #0052ff (optional)
```

Add your domain under the app's **Domains** (see [Going live](../../guides/going-live)).

## Links

- Code: [clicloud-app/starters/link-in-bio](https://github.com/clicloud-app/starters/tree/main/link-in-bio)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
