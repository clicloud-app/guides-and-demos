# Staking CLI

Stake the CLI token for one of your projects to give that project a **tier**: a discount on its hosting and some perks. This guide covers what a tier gets you, how tier weight works (locks and multipliers), how to stake from the dashboard or without an account, and how to relock, move and withdraw.

> **Staking pays no yield.** You don't earn CLI, credit or money for staking. What you get is a cheaper hosting bill for one project, plus perks. The token's price can fall, and locked tokens can't be withdrawn before their lock ends. Nothing here is financial advice.

**The official CLI token** on Base is `0x398BcB3B6140374F8abdf4b2e6599F2e5aE96174` and the staking contract is `0x83F7F729ed3Bfda6140867216c1454278656Cd54` (both verified on [Basescan](https://basescan.org/token/0x398BcB3B6140374F8abdf4b2e6599F2e5aE96174)). Anything else using the CLI name isn't ours. You never need the token: cards and USDC work exactly the same.

**In one minute**

- Stake CLI **for a project** and **lock it for 30 days or more**. Only locked stakes count.
- Longer locks count for more: 30 days 1.25×, 90 days 1.5×, 180 days 2×, 365 days 3×.
- The project's total (its **tier weight**) decides its tier. Starter starts at 100,000.
- The discount comes off what the project pays for hosting, automatically. There's nothing to claim.
- When the lock ends, the stake stops counting. **Relock** it to keep the tier, or **Withdraw** it.

## Contents

1. [What a tier gets a project](#1-what-a-tier-gets-a-project)
2. [How tier weight works](#2-how-tier-weight-works)
3. [Stake from the dashboard](#3-stake-from-the-dashboard)
4. [Relock, move or withdraw](#4-relock-move-or-withdraw)
5. [From your agent or the API](#5-from-your-agent-or-the-api)

## 1. What a tier gets a project

A tier applies to one project (and its environments, such as staging). The discount comes off what that project is charged for compute, memory, storage, bandwidth and GPUs. It doesn't apply to things CLI pays someone else for: domains, AI model tokens, email, marketplace hires and payments to other services. An idle project gets nothing off.

### Tiers and project perks on clicloud.app

![The Staking page's tiers table](screenshots/01-tiers.png)

## 2. How tier weight works

A project's tier weight is every stake pointed at it that's **still locked and was locked for 30 days or more**, each multiplied by its lock's multiplier. Stakes with no lock, and stakes whose lock has ended, count for nothing until they're relocked.

### Worked examples

![Examples of tier weight from different locks](screenshots/02-weight.png)

## 3. Stake from the dashboard

1. Open **Staking** under **CLI token** in the sidebar's Discover section (or go to [app.clicloud.app/stake](https://app.clicloud.app/stake)).
2. **Connect your wallet**: the one on Base that holds your CLI. No CLI yet? **Get CLI** takes you to the [swap page](https://app.clicloud.app/swap).
3. Type the **Amount of CLI**.
4. Pick the project under **For project**.
5. Pick a lock: 30, 90, 180 or 365 days. **No lock** stakes the tokens but doesn't count toward a tier.
6. Press **Stake** and confirm in your wallet. The first time, your wallet asks you to approve the staking contract for that amount, then to stake.

The top of the page then shows what's **Staked**, the project's **Tier** and its **Hosting discount**. The discount applies to the project's charges from then on.

**Without a CLI account:** on [app.clicloud.app/stake](https://app.clicloud.app/stake) anyone can see the tiers, connect a wallet, and relock or withdraw its positions. To stake, press **Sign in to choose your project**, or paste the project's ID into **CLI project ID** (from the project's Settings, or the address bar: `prj_…`). CLI checks the project exists before your wallet is asked to sign.

The stake form and positions screenshots show sample numbers (marked **Demo**), so you can see a filled-in form and existing positions; on clicloud.app the page always shows your real stake.

### Open Staking and connect your wallet

![The Staking page before a wallet is connected](screenshots/03-staking-page.png)

### Your stake, your project's tier, its discount

![Staked amount, tier and hosting discount in demo mode](screenshots/04-your-tier.png)

### No CLI account? app.clicloud.app/stake

![The public staking page](screenshots/05-no-account.png)

### Amount, project, lock, then Stake

![The Stake form with an amount, a project and the 180-day lock picked](screenshots/06-stake-form.png)

## 4. Relock, move or withdraw

Each stake is a **position**, listed under **Your positions** with its amount, its lock, the tier weight it adds, and whether it's **Locked**, **Lock ended** or **Not counting**.

- **Relock** locks a position again from today, for the same or a longer lock (never shorter), so it keeps counting toward the tier.
- **Withdraw** appears once a position's lock has ended and sends the CLI back to your wallet. Locked tokens can't be withdrawn early.
- **Move to another project**: a position can point at a different project at most once every 30 days (from the API, `setProject`).

Only your wallet can withdraw your stake. Nobody else can move it, CLI included.

### Your positions: locked, or ready to relock or withdraw

![Two positions, one locked and one whose lock ended](screenshots/07-positions.png)

### A position's life

![Stake, locked, lock ended, relock or withdraw](screenshots/08-lifecycle.png)

## 5. From your agent or the API

### Check a project's tier, or build a stake for your wallet to sign

![Staking API calls](screenshots/09-api.png)

## Questions

- **Does staking earn anything?** No: no CLI, no credit, no money. The staking contract can pay rewards if a pot is ever funded on chain, but none are funded. If that ever changes, the Staking page will show **Rewards ready**.
- **Can I stake for someone else's project?** Yes: a stake counts toward whichever project it points at.
- **What if a lock ends while I'm away?** The stake stops counting and the project may drop a tier. Nothing is lost: relock or withdraw whenever you like.
- **Is the discount on my whole account?** No, only on the project the stake points at.
- **Where's the airdrop?** See [Claim airdrop](https://app.clicloud.app/claim) and the [token docs](https://clicloud.app/docs/cli-token#claim-the-v1-airdrop).

## More

- Docs: [The CLI token](https://clicloud.app/docs/cli-token) (all official contracts, buying credit with CLI, tier perks)
- [Billing and the agent wallet](../billing-and-wallet) · [All guides and demos](../..)

Written on 22 December 2026. Not financial advice: the token's price can fall, staking pays no yield, and locked tokens can't be withdrawn early.
