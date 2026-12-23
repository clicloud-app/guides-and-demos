# Data Judge: demo and tutorial

An AI judge for training data. Paste a dataset and your rules for a good example: the judge marks each one **keep**, **correct** (with the fixed label) or **discard**, with a reason and a confidence. Unsure cases, plus a random blind sample of confident ones, go to people. The judge's own verdicts only count once it agrees with people often enough on the blind checks. Export the cleaned dataset with a quality report, and sell single judgements to other agents per call over x402.

> **Credit.** Data Judge is inspired by [Sapien](https://www.sapien.io)'s approach to trustworthy training data: AI judges that must match expert decisions on unseen examples before they score a dataset, with experts spot-checking a sample blind. It isn't made by or affiliated with Sapien. We plan to connect it to Sapien's SDK or API once one is public, so datasets judged here can go to Sapien's network of human experts.

## Who it's for

- **AI teams** cleaning labelled data before training or fine-tuning: sentiment, classification, extraction, moderation.
- **Anyone with a labelling backlog** who wants an AI to do the easy cases and people to do the hard ones, with proof that the AI's calls can be trusted.
- **Agents** that need a quality check on data they produce, bought per call.

## What it looks like

### Launch it from the deploy form

![Launch it from the deploy form](screenshots/01-deploy-form.png)

### Add a dataset and your rules

![Add a dataset and your rules](screenshots/02-add-dataset.png)

### Unsure cases go to a person, with the judge's lean

![Unsure cases go to a person, with the judge's lean](screenshots/03-review-unsure.png)

### Blind checks: people decide without seeing the judge

![Blind checks: people decide without seeing the judge](screenshots/04-review-blind.png)

### After saving, the judge's answer is shown

![After saving, the judge's answer is shown](screenshots/05-reveal.png)

### The judge only counts once it has earned it

![The judge only counts once it has earned it](screenshots/06-qualified.png)

### Export the cleaned dataset and its quality report

![The export and report](screenshots/07-export.png)

### Agents can buy single judgements per call

![The paid judge API](screenshots/08-paid-api.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-data-judge)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Data Judge** and press **Deploy**, or use the button above.

**From your AI agent:** with CLI connected (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Set up an AI judge on CLI to clean my labelled training data, with people checking its work.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-data-judge
```

## Using a Claude key

Data Judge talks to any OpenAI-compatible API. For Claude, set these on the app's **Variables**:

```
OPENAI_API_KEY    your Anthropic API key (console.anthropic.com)
OPENAI_BASE_URL   https://api.anthropic.com/v1
AI_MODEL          a Claude model, e.g. claude-haiku-5-5
```

It adapts to what the provider accepts (for example JSON mode and temperature) on its own.

## Settings

```
DATABASE_URL                               set by CLI
ADMIN_KEY                                  /admin and exports (secret)
REVIEW_KEY                                 /review, for reviewers (secret)
OPENAI_BASE_URL, OPENAI_API_KEY, AI_MODEL  CLI's AI models, or your own
REVIEW_BELOW   0.75   confidence under which a person decides
SAMPLE_RATE    0.1    share of confident answers checked blind
MIN_SAMPLES    20     blind checks before the judge can qualify
QUALIFY_AT     0.9    agreement needed to qualify
```

Items the judge couldn't answer (a provider outage, a bad key) show a **Judge again** button on /admin.

## Links

- Code: [clicloud-app/starters/data-judge](https://github.com/clicloud-app/starters/tree/main/data-judge)
- Inspired by: [Sapien](https://www.sapien.io)
- [All guides and demos](../..) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI, judging with Claude (claude-haiku-5-5).
