# Billing and the agent wallet

CLI is prepaid and billed by the second: you add credit, running things draw it down, and asleep apps cost nothing. This guide shows where your money is, how to add it (card or USDC on Base or Solana), how to never be surprised (budgets, alerts, forecasts), and how agents spend: inside limits you set, asking you past them.

Orange rings mark the part each caption talks about; numbered rings match the numbers in the caption.

**In one minute**

- Each project has its own credit, and can also draw on a shared pot you top up once.
- Prices are per second of what's running, shown on every app as an hourly and monthly figure.
- Out of credit: a 15-minute grace period, then the project's apps stop. Add credit and they start again on their own.
- Hosted AI connectors (Claude, ChatGPT, Gemini) never pay. Only an agent you give a wallet and a limit can pay, over x402.

## Contents

1. [See your credit](#1-see-your-credit)
2. [Add credit](#2-add-credit)
3. [Never be surprised](#3-never-be-surprised)
4. [How agents spend](#4-how-agents-spend)

## 1. See your credit

### Usage and billing: every project's credit in one place

![The Billing page with each project's credit](screenshots/01-billing-page.png)

### A project's Usage and credit tab

![A project's credit, days left and spending this month](screenshots/02-project-usage.png)

## 2. Add credit

### Pay by card (no fee), and optionally top up automatically

![Add credit by card](screenshots/03-add-credit-card.png)

### Or pay in USDC from your wallet

![Add credit in USDC on Base](screenshots/04-add-credit-usdc.png)

## 3. Never be surprised

### Get an alert before credit runs low

![The low-credit alert setting](screenshots/05-low-credit-alert.png)

### Budgets and the cost forecast

![The project's cost forecast with its budget](screenshots/06-forecast-budget.png)

## 4. How agents spend

An agent never gets your card. It spends project credit on hosting like you do, and it can only pay for things itself if you give it a wallet and a limit.

### Make agents ask before they spend

![Ask before spending and rules for agents](screenshots/07-spending-rules.png)

### The agent wallet: paying over x402

![How an agent pays over x402](screenshots/08-x402.png)

## Quick answers

- **What does an app cost?** Its plan, per second while it runs. A small app (0.25 CPU, 256 MB) is about $0.03 an hour. Every app shows its own hourly and monthly figure under Settings.
- **Asleep apps are free.** Turn on idle sleep for anything that doesn't need to answer instantly (Settings → search "sleep").
- **Databases run all the time** and are billed by their size, like apps, plus backup storage at $0.10 per GB a month.
- **Move credit between projects** from the Billing page (Move credit), or let projects share one pot.
- **Statements**: Billing → pick a project → Statements, budgets and alerts.

## More

- Docs: [Billing](https://clicloud.app/docs/billing) · [Approvals](https://clicloud.app/docs/approvals) · [Paying for APIs](https://clicloud.app/docs/paying-for-apis)
- [Getting started](../../getting-started) · [Connect your AI agent](../connect-your-agent) · [All guides and demos](../..)

Screenshots taken on 22 December 2026 from the live dashboard. Wallet addresses and key names are blurred.
