# Getting started with CLI

A step-by-step tour of the CLI dashboard at [app.clicloud.app](https://app.clicloud.app): signing in, creating your first project, putting an app online, and where everything lives once it's running. Every screenshot is from the live dashboard. Orange rings mark the part each caption talks about, and numbered rings match the numbers in the caption.

**New to CLI?** It's a cloud for apps, databases and background jobs that you can run from this dashboard, from your terminal, or by asking your AI agent (Claude, ChatGPT, Gemini, Cursor). You pay for what runs, by the second, from prepaid credit.

## Contents

1. [Sign in or create an account](#1-sign-in-or-create-an-account)
2. [Find your way around](#2-find-your-way-around)
3. [Create a project and put an app online](#3-create-a-project-and-put-an-app-online)
4. [Inside a project](#4-inside-a-project)
5. [Run a service: deploys, logs, settings and money](#5-run-a-service:-deploys-logs-settings-and-money)
6. [A project's activity, usage, config and settings](#6-a-projects-activity-usage-config-and-settings)
7. [Credit, agents and your account](#7-credit-agents-and-your-account)

## 1. Sign in or create an account

Go to [app.clicloud.app](https://app.clicloud.app). You can sign in with an email code, GitHub or a crypto wallet: no passwords to remember.

### Sign in with email, GitHub or a wallet

![The CLI sign-in page](screenshots/01-sign-in.png)

### Creating an account works the same way

![The Create your account form](screenshots/02-create-account.png)

### While CLI is invite-only: join the waitlist

![The Get early access waitlist form](screenshots/03-early-access.png)

### Or try it without an account

![The Try page: paste a public GitHub link](screenshots/04-try-without-account.png)

## 2. Find your way around

After signing in you land on **Home**. These are the parts you'll use every day.

### Home: everything at a glance

![The Home page with health, credit and getting-started steps](screenshots/05-home.png)

### The sidebar opens when you point at it

![The sidebar expanded with its labels](screenshots/06-sidebar.png)

### Discover: agents, paid APIs and the CLI token

![The Discover menu](screenshots/07-discover-menu.png)

### Account: settings, billing and help

![The Account menu](screenshots/08-account-menu.png)

### Search and commands: jump anywhere

![The command palette](screenshots/09-search-and-commands.png)

### Ask CLI: the assistant in the corner

![The Ask CLI panel](screenshots/10-ask-cli.png)

## 3. Create a project and put an app online

A **project** holds everything for one product: its apps, databases, variables, domains and credit. Press **New project** on Home (or the + next to Projects in the sidebar).

### Start from one of your GitHub repos

![New project: pick a GitHub repo](screenshots/11-new-project-from-github.png)

### Other ways to start

![New project: folder, git link, starter or empty project](screenshots/12-other-ways-to-start.png)

### Templates: complete apps and agents in one click

![The Templates gallery searched for Base](screenshots/13-templates.png)

### Fill in a template's form and deploy

![A template's deploy form](screenshots/14-template-form.png)

## 4. Inside a project

Open **All projects** in the sidebar, then a project.

### All projects

![The Projects page with project cards](screenshots/15-all-projects.png)

### A project's map

![A project's map of services](screenshots/16-project-map.png)

### The same project as a list

![A project's services as a list with costs](screenshots/17-project-list.png)

### Add a service

![Add a service: GitHub repo, Docker image, database or empty service](screenshots/18-add-service.png)

### Add a database and connect it

![Add a database: engine and which app to connect](screenshots/19-add-database.png)

## 5. Run a service: deploys, logs, settings and money

Click a service on the map or in the list. A small panel opens first. The sliders icon opens the full view.

### The service panel

![A service's panel: what it's serving, Redeploy and Roll back](screenshots/20-service-panel.png)

### Versions: every deploy, and which one is serving

![A service's versions](screenshots/21-versions.png)

### Details: address, cost and variables

![A service's details](screenshots/22-details.png)

### The full view: Overview

![A service's full view with its tabs](screenshots/23-service-overview.png)

### Activity: deploys and what happened

![A service's deploys](screenshots/24-service-activity.png)

### Investigate: logs and more

![A service's live logs](screenshots/25-logs.png)

### Settings: variables

![A service's variables, masked](screenshots/26-variables.png)

### Settings: find any setting, such as domains

![Searching a service's settings for domain](screenshots/27-domains.png)

### Money: charge for your app

![A service's Money tab](screenshots/28-money.png)

### Charge per request

![Paid routes and their prices](screenshots/29-paid-routes.png)

## 6. A project's activity, usage, config and settings

Back on the project, the tabs along the top cover the whole project.

### Activity: everything that changed, and who did it

![A project's activity](screenshots/30-project-activity.png)

### Usage and credit

![A project's credit and spending](screenshots/31-usage-and-credit.png)

### Where the money went

![A chart of credit in and spending out](screenshots/32-where-the-money-went.png)

### Config: shared variables, webhooks and flags

![A project's Config tab](screenshots/33-config.png)

### Project settings

![A project's settings list](screenshots/34-project-settings.png)

## 7. Credit, agents and your account

Three pages for everything that isn't one project.

### Billing: credit across your projects

![The Billing page](screenshots/35-billing.png)

### Agents: connect your AI with a spending limit

![Connect an agent with a project and a limit](screenshots/36-connect-an-agent.png)

### Your account

![The Account page](screenshots/37-account.png)

## Do it from your terminal or your AI agent instead

Everything in this guide can also be done without the dashboard.

- **Terminal:** `npm i -g @clicloud-app/cli`, then `cli login` and, in your app's folder, `cli up`. `cli templates` lists the templates and `cli template <id>` deploys one. See the [CLI command docs](https://clicloud.app/docs/cli-command).
- **AI agent:** connect CLI to [Claude](https://clicloud.app/docs/claude), [ChatGPT](https://clicloud.app/docs/chatgpt), [Gemini](https://clicloud.app/docs/gemini) or [any MCP client](https://clicloud.app/docs/connect-your-agent), then ask in plain words: "deploy my repo with a Postgres database". It asks before anything that costs money or can't be undone, and stays inside the projects and daily limit you chose.

## Quick answers

- **How much does it cost?** You pay by the second for what's running, from prepaid credit. Every service shows its cost per hour and per month, and asleep services are free. See [pricing](https://clicloud.app/tour#rails).
- **What happens when credit runs low?** You get an alert first. Set a monthly limit and what happens at it (alert, sleep or stop) under the project's **Usage and credit**.
- **Can I undo things?** Most changes can be undone from **Activity**, and every deploy can be rolled back from the service's **Versions**.
- **Where are my logs?** Open the service, then **Investigate → Logs**.
- **How do I add my own domain?** Open the service, then **Settings** and search "domain". Add the two DNS records it shows, and the certificate follows on its own.
- **Something's wrong?** Ask the assistant in the bottom-right corner ("why is my site down?"), check the [status page](https://clicloud.app/uptime), or [contact support](https://clicloud.app/support).

## More

- [Docs](https://clicloud.app/docs) · [Quickstart](https://clicloud.app/docs/quickstart) · [New to hosting? Start here](https://clicloud.app/docs/beginners)
- [Demos of each agent template](../demos)

Screenshots taken on 21 December 2026. Personal details are blurred, and menu items only CLI's operators see are hidden.
