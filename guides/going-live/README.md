# Going live: your own domain, www and HTTPS

Every app on CLI gets a free address the moment it deploys (`something.clicloud.dev`). When you're ready to put it on your own name, CLI shows you exactly which DNS records to add, checks for them by itself, and issues the HTTPS certificate on its own.

The worked example all the way through is **clicloud.app** itself: the marketing site runs on CLI, its DNS is at Cloudflare, and `www.clicloud.app` sends visitors to `clicloud.app`. Orange rings mark the part each caption talks about.

## Contents

1. [Find the Domains settings](#1-find-the-domains-settings)
2. [Add your domain and the two DNS records](#2-add-your-domain-and-the-two-dns-records)
3. [Send www to your main domain](#3-send-www-to-your-main-domain)

## 1. Find the Domains settings

### Open the app, then Settings, and search "domain"

![A service's Settings filtered to Domains](screenshots/01-domains-settings.png)

## 2. Add your domain and the two DNS records

Type the domain you want (`app.example.com`, or a bare `example.com`) and press **Add domain**.

### CLI shows the two records to add, and where

![The DNS records CLI asks for, with Copy buttons](screenshots/02-dns-records.png)

### Grey cloud at Cloudflare, then let CLI check

![The DNS-only note and the Check DNS button](screenshots/03-check-dns.png)

### The worked example: www.clicloud.app at Cloudflare

![The DNS records used for www.clicloud.app](screenshots/04-cloudflare-example.png)

## 3. Send www to your main domain

Most sites want one address. Add `www` as a second domain that only redirects, so `www.example.com/pricing` lands on `example.com/pricing`.

### A redirect-only domain, and buying one

![Domains list with clicloud.app live and www.clicloud.app sending visitors to it](screenshots/05-www-redirect.png)

### Set up the redirect from your agent, terminal or the API

![Ways to add a redirect-only www domain](screenshots/06-redirect-api.png)

## Checklist before you share the link

- Both records added, proxy off (grey cloud) at Cloudflare until the domain shows **Live**.
- `https://` works with no browser warning. CLI issues and renews the certificate; there's nothing to upload.
- `www` (or the bare domain) redirects to the one you use.
- Set a low-credit alert so the site never stops for lack of credit: see [Billing and the agent wallet](../billing-and-wallet).
- Turn off idle sleep for a site that must answer instantly (Settings → search "sleep"). Asleep, the first visitor waits a few seconds.

## More

- Docs: [Domains and networking](https://clicloud.app/docs/domains-and-networking) · [Go live checklist](https://clicloud.app/docs/go-live)
- [Getting started](../../getting-started) · [Connect your AI agent](../connect-your-agent) · [All guides and demos](../..)

Screenshots taken on 22 December 2026 from the live dashboard. Wallet addresses and key names are blurred.
