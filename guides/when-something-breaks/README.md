# When something breaks

Where to look, in order, when an app is down, slow or misbehaving, and how to put it back the way it was. Most fixes take one click: roll back the deploy, undo the change, or wake the app.

Orange rings mark the part each caption talks about; numbered rings match the numbers in the caption.

**The 60-second checklist**

1. Is it just asleep? An asleep app wakes on the first visit in a few seconds.
2. Did it start after a deploy? Roll back.
3. Did someone (or an agent) change something? Undo it in Activity.
4. Still not sure? Read the logs, or ask CLI what happened.
5. Out of credit? Add credit and the project starts again by itself.

## Contents

1. [Roll back a bad deploy](#1-roll-back-a-bad-deploy)
2. [Undo a change](#2-undo-a-change)
3. [Read the logs](#3-read-the-logs)
4. [Asleep, or out of credit](#4-asleep-or-out-of-credit)
5. [From your terminal or your agent](#5-from-your-terminal-or-your-agent)

## 1. Roll back a bad deploy

### One click back to the last version that worked

![A service's quick panel with Redeploy and Roll back](screenshots/01-rollback.png)

## 2. Undo a change

### Activity shows every change, with Undo

![The project Activity tab with an Undo button](screenshots/02-undo.png)

## 3. Read the logs

### Investigate → Logs

![A service's live logs with search and filters](screenshots/03-logs.png)

### Ask CLI what happened

![The Debug tab answering what changed in the last deploy](screenshots/04-ask.png)

## 4. Asleep, or out of credit

### Idle sleep: free while nobody's using it

![The When nobody's using it setting](screenshots/05-sleep.png)

### Out of credit: add some and it restarts by itself

![A project's credit, shared pot and services stop](screenshots/06-out-of-credit.png)

## 5. From your terminal or your agent

### The same checks without the dashboard

![Troubleshooting commands](screenshots/07-terminal.png)

## When it's not your app

- **Status:** [clicloud.app/uptime](https://clicloud.app/uptime) shows whether CLI itself is having a problem.
- **Support:** [clicloud.app/support](https://clicloud.app/support), or the assistant in the bottom-right corner of the dashboard.

## More

- Docs: [Monitoring](https://clicloud.app/docs/monitoring) · [Previews and releases](https://clicloud.app/docs/previews-and-releases) · [Sleep](https://clicloud.app/docs/sleep) · [Error codes](https://clicloud.app/docs/errors)
- [Getting started](../../getting-started) · [Connect your AI agent](../connect-your-agent) · [All guides and demos](../..)

Screenshots taken on 22 December 2026 from the live dashboard. Wallet addresses and key names are blurred.
