# Databases and backups

Postgres, MySQL, Redis and MongoDB run next to your apps on CLI's private network. Add one, connect it to your app in one click, then query it, back it up, restore it and take your data with you, all from the dashboard. The examples use the database behind the [Waitlist demo](../../demos/waitlist).

Orange rings mark the part each caption talks about; numbered rings match the numbers in the caption.

## Contents

1. [Create a database and connect it](#1-create-a-database-and-connect-it)
2. [Look at your data](#2-look-at-your-data)
3. [Back up and restore](#3-back-up-and-restore)
4. [Take your data with you](#4-take-your-data-with-you)

## 1. Create a database and connect it

### Add a service → Database

![Adding a Postgres database and connecting it to an app](screenshots/01-add-database.png)

### The database's own page

![A Postgres database's overview: private address and public access](screenshots/02-database-overview.png)

## 2. Look at your data

### Browse tables and run queries

![The Data tab with a query and its results](screenshots/03-query.png)

## 3. Back up and restore

### Daily backups, Back up now, and Restore

![The Backups tab with a manual backup and a Restore button](screenshots/04-backups.png)

### The same from your terminal or your agent

![Database commands](screenshots/05-db-terminal.png)

## 4. Take your data with you

### Export: your data in standard formats

![Ways to get your data out of CLI](screenshots/06-export.png)

## Good to know

- **Private by default.** Databases are reachable only from apps in the same project. Open one to your machine only when you need to, and it closes on its own.
- **Bigger or safer.** Change a database's size under its Settings. For Postgres you can add a standby that takes over in about 30 seconds if the primary stops, and read replicas.
- **Copies with personal data scrubbed** (branches) are handy for previews and testing: see the docs.

## More

- Docs: [Databases](https://clicloud.app/docs/databases) · [Migrations](https://clicloud.app/docs/migrations) · [Export](https://clicloud.app/docs/exit-export)
- [Getting started](../../getting-started) · [Connect your AI agent](../connect-your-agent) · [All guides and demos](../..)

Screenshots taken on 22 December 2026 from the live dashboard. Wallet addresses and key names are blurred.
