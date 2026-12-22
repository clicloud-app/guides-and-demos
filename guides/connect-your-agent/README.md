# Connect your AI agent

CLI is built to be run by your AI agent. Connect it once, choose which projects it can touch and how much it may spend a day, then ask in plain words: "put my repo online with a Postgres database". The agent does the work, CLI enforces your limits, and every change lands in your activity with its reason and an undo button.

This guide covers Claude, ChatGPT, Codex, Gemini, Cursor and VS Code side by side, then the limits and approvals that keep an agent in its lane. Orange rings mark the part each caption talks about; numbered rings match the numbers in the caption.

**Which way should I connect?**

| Your agent | How it connects | Sign-in | Can it pay? |
|---|---|---|---|
| Claude (web, desktop, phone) | The CLI connector | Approve in your browser | No: you add credit in the dashboard |
| Claude Code | The `clicloud` plugin, or `clicloud-x402` for agent payments | Browser, or a project key | Only with `clicloud-x402`, up to the limit you set |
| ChatGPT | The CLI app | Approve in your browser | No |
| Codex | MCP server at `api.clicloud.app/mcp/openai` | Approve in your browser | No |
| Gemini app and Gemini CLI | The CLI connector or the `clicloud` extension | Approve in your browser | No |
| Cursor, VS Code, other MCP apps | `npx @clicloud-app/mcp` with a project key | A key from the dashboard | Only if you give it a wallet and a limit |
| Anything else | The skill file at `app.clicloud.app/skill.md` | A project key | Only if you give it a wallet and a limit |

## Contents

1. [Make a key for your agent in the dashboard](#1-make-a-key-for-your-agent-in-the-dashboard)
2. [Claude](#2-claude)
3. [ChatGPT and Codex](#3-chatgpt-and-codex)
4. [Gemini](#4-gemini)
5. [Cursor, VS Code and other MCP apps](#5-cursor-vs-code-and-other-mcp-apps)
6. [Set the limits and the rules](#6-set-the-limits-and-the-rules)

## 1. Make a key for your agent in the dashboard

The quickest route for Cursor, VS Code, Claude Code and any MCP app: the dashboard makes the agent its own key, with a spending limit, and writes the line to paste.

### Open Agents and press Connect an agent

![The Agents page with the Connect an agent button](screenshots/01-agents-page.png)

### Pick the project, the agent and a daily limit

![The Connect an agent form](screenshots/02-connect-form.png)

### Choose how your agent connects

![The Agent picker: Claude Code, Cursor, VS Code, Other MCP app, Any agent](screenshots/03-agent-picker.png)

## 2. Claude

Use the **CLI connector** in Claude on the web, desktop or phone: no key, you approve it in your browser. In Claude Code, install the plugin.

### Claude: add the connector, or the plugin in Claude Code

![Commands to connect CLI to Claude and Claude Code](screenshots/04-claude.png)

## 3. ChatGPT and Codex

ChatGPT and Codex share CLI's OpenAI endpoint. Both sign in through your browser.

### ChatGPT: add the app. Codex: add the MCP server

![Steps to connect CLI to ChatGPT and Codex](screenshots/05-chatgpt-codex.png)

## 4. Gemini

Use the connector in the Gemini app, or the `clicloud` extension in Gemini CLI.

### Gemini app or Gemini CLI

![Steps to connect CLI to Gemini](screenshots/06-gemini.png)

## 5. Cursor, VS Code and other MCP apps

These run CLI's MCP server on your machine with the key from step 1.

### Paste the MCP config (or press Add to Cursor)

![The MCP config for Cursor and other apps](screenshots/07-mcp-json.png)

## 6. Set the limits and the rules

However your agent connects, these are the controls that keep it in its lane.

### Change a connector's daily limit, or disconnect it

![Account, Sign-in, Connected apps with the daily limit](screenshots/08-connected-apps.png)

### Decide what agents must ask about

![Project settings: ask before deleting, ask before spending, rules for agents](screenshots/09-rules.png)

### See everything an agent did, and undo it

![The project Activity tab with an Undo button](screenshots/10-activity.png)

## Things to ask once it's connected

- "Deploy github.com/me/my-app to a new CLI project with Postgres and give me the link."
- "Show me my CLI projects, what each one cost this week, and anything that's failing."
- "My api is returning 500s. Check the logs and the last deploy, and roll back if the deploy broke it."
- "Put web on shop.example.com and tell me which DNS records to add."
- "Back up the database, then run the migration."

## Good to know

- **Your limits are enforced by CLI, not by the agent.** Past the daily limit, or on anything your rules say to ask about, the agent gets an approval request and waits for you.
- **Secrets stay in the dashboard.** ChatGPT, Claude and Gemini connectors won't save anything that looks like a key or password; they send you a link to paste it yourself.
- **Payments stay with you.** The hosted connectors can't add credit, withdraw, buy domains or pay over x402. Only the self-hosted `clicloud-x402` plugin or MCP server can pay, from a wallet you fund, up to a limit you set.
- **Disconnect any time** from Account → Sign-in → Connected apps, or pause an agent key from the Agents page.

## More

- Docs: [Connect your agent](https://clicloud.app/docs/connect-your-agent) · [Claude](https://clicloud.app/docs/claude) · [ChatGPT](https://clicloud.app/docs/chatgpt) · [Gemini](https://clicloud.app/docs/gemini) · [Approvals](https://clicloud.app/docs/approvals)
- [Getting started](../../getting-started) · [All guides and demos](../..)

Screenshots taken on 22 December 2026. Wallet addresses and key names are blurred.
