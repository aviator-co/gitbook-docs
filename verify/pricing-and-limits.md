# Pricing and limits

Review is free. Verification is pay as you go.

### What's free

Every workspace can create, share and approve reviews at no cost, with or without verification:

* The review page: intent, decisions and acceptance criteria.
* Evidence the author's agent captured from their own run.
* Comments, synced both ways with GitHub.
* Approve, which posts a GitHub review, and add to queue.
* Inbox, the stacked PRs CLI and the Chrome extension.

See [Reviewing without verification](reviewing-without-verification.md) for what a review looks like when nothing is verified.

### What a verification run costs

A verification run is $1. In a run, Aviator checks each acceptance criterion and your team's invariants against the change, attaches its own evidence, and reports the result as a PR check.

Every workspace starts with **$100 in credits (100 runs), valid for 90 days**.

### What counts as a run

A run is charged once, when it finishes. These aren't charged:

* A run that errors on our side.
* A run that's replaced by a newer commit before it finishes.

One review can have several runs, for example after new commits are pushed.

### Automatic top-ups

To keep verifying after your credits are used up, a workspace admin adds a card and turns on top-ups in billing settings.

* When the balance drops below 5 runs, Aviator charges the top-up amount and adds that many runs.
* The amount is $100 by default. The minimum is $20 and the maximum is $1,000.
* You can set an optional monthly spending limit. Top-ups stop when the next one would go past it.
* Purchased runs are valid for 12 months.

If a card is declined or the monthly limit is reached, admins get one email and top-ups stop until an admin saves the settings again.

### When credits run out

Nothing breaks. Verification turns off for the workspace, and:

* The review keeps working: intent, decisions, criteria, comments, approve and queue.
* The Verify PR check is **neutral**, titled "Review ready, not verified". GitHub counts a neutral check as passing, so it never blocks merging, even when the check is required.
* Workspace admins get an email at 80% used and when credits run out.

Adding credits or turning on top-ups turns verification back on with the mode your admin picked. See [Reviewing without verification](reviewing-without-verification.md#verification-modes).

### Plans

| | Free | Team, Scale | Enterprise |
| --- | --- | --- | --- |
| Review | Free | Free | Free |
| Verification runs | $1 per run | $1 per run | Bring your own AI keys, not metered |
| Verification in preview environments | No | Scale only | Yes |

With your own AI keys, runs use your provider account, so Aviator doesn't meter them.
