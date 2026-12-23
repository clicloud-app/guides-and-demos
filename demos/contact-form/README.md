# Contact form + Postgres: demo and tutorial

A contact page that saves every message to Postgres, emails it to you, and lists them all on a private page. Use its page as it is, or post to it from your own site's form. Bots are caught by a hidden field, and each address can send five messages an hour.

## Who it's for

- **Small businesses and freelancers** who want messages in their inbox and a copy they own.
- **Static sites** that need a form backend.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### The contact page

![The contact page](screenshots/02-form.png)

### Every message, on a private page

![Every message, on a private page](screenshots/03-admin.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-contact-form)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Contact form + Postgres** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Put a contact form on CLI that emails messages to me at hello@example.com.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-contact-form notify=hello@example.com
```

## Posting from your own site

Set `ALLOWED_ORIGIN` to your site (for example `https://example.com`) and point your form at `https://<this app>/send` with fields `name`, `email` and `message`.

## Settings

```
DATABASE_URL                  set by CLI
ADMIN_KEY                     the password for /admin (secret)
NOTIFY_EMAIL                  where each message is emailed
EMAIL_FROM                    an address on a domain added under the project's Email
CLI_EMAIL_URL, CLI_EMAIL_KEY  set by CLI
ALLOWED_ORIGIN                your site, to post from it (optional)
SITE_TITLE                    the heading
```

## Links

- Code: [clicloud-app/starters/contact-form](https://github.com/clicloud-app/starters/tree/main/contact-form)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
