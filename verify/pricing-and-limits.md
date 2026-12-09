---
description: Review is free. What verification runs cost on each plan, and what happens when you run out.
---

# Pricing and limits

This page covers what's free, what a verification run costs, how to get more runs, and what happens when you run out.

## Review is free

Reviews are free forever, with or without verification. That covers the review page, comments that [sync with GitHub](../review/reviewing/comments-sync-with-github.md), [decisions](../review/decisions/README.md), approving and merging. See [Reviewing without verification](../review/reviewing/reading-a-review.md#when-a-review-isnt-verified).

## Verification runs

| Plan | Verification runs |
| --- | --- |
| Free and Team | The first 100 runs are free, then a run is $1. |
| Scale | 50 runs per developer each month, then top-ups at $1 a run. |
| Enterprise | Bring your own AI keys. No per-run charge. |


A run is counted when it finishes, and only if it actually started checking your change. These don't count:

* A run that stopped because of a problem on Aviator's side.
* A run that was replaced because the pull request moved to a newer commit while it waited for a preview.
* A run that found nothing to verify.
* A run that was cancelled on its own, for example because the pull request closed. A run someone cancels after it started still counts.

On Enterprise, you set your own AI keys under **Verify → Settings → AI Provider**. Runs on your own keys aren't counted or charged.

## Top-ups

On any plan, a workspace admin can turn on top-ups to keep verifying once the included runs are used. Top-ups are $1 a run. Turn them on from the **Billing** page, under **Verification top-ups**:

1. Add a card, if the workspace doesn't have one yet.
2. Turn on **Top up automatically**.
3. Set the **Top-up amount**, between $20 and $1,000. The default is $100, which buys 100 runs.
4. Optionally, set a **Monthly limit**. Top-ups stop for the month when the next one would go past it.

When the workspace has fewer than 5 runs left, Aviator charges the card for one top-up and adds the runs. Runs you buy are valid for 12 months.

If the card is declined, or the monthly limit is reached, admins get an email. After a declined card, top-ups pause until an admin saves the top-up settings again.

Workspaces on their own AI keys (Enterprise) aren't charged per run, so top-ups don't apply to them.

## Team rules

Aviator learns [team rules](concepts/invariants.md) from a repository's review history. How many repositories it learns from depends on your plan:

| Plan | Repositories |
| --- | --- |
| Free and Team | 3 |
| Scale | 10 |
| Enterprise | Unlimited |

## Running out

Nothing breaks when the runs are gone. The review keeps working: intent, decisions, criteria, comments, approving and merging. Only verification stops:

* The `aviator/verify` check on new commits is **neutral**, titled **Review ready, not verified**. A neutral check doesn't block merging, even when it's required. See [Verification settings](verification-settings.md#review-ready-not-verified).
* The review says "No verification runs left, so this isn't verified. The review still works."
* On Free, verification acts as if it's **Off** until the workspace has runs again: no runs start, and learning team rules waits. **Verify → Settings → Verify** says "Your free verification runs are used up. Reviews keep working. Contact us for more runs." When runs come back, so does the mode your admin picked.

Workspace admins get an email when the workspace has used 80% of its runs, and another when it has used them all. On Scale, admins get an email naming the developer who ran out. A workspace with no admins gets these at its billing contacts.

## Getting more runs

| Plan | How |
| --- | --- |
| Free | Contact [support@aviator.co](mailto:support@aviator.co). |
| Team and Scale | A workspace admin turns on top-ups or upgrades the plan on the **Billing** page. |
| Enterprise | Runs use your own AI keys, so there's no run limit to raise. |
| Other contract plans | Contact [support@aviator.co](mailto:support@aviator.co). |

The out-of-runs check, the review and the emails all say which applies to your workspace.

## See also

* [Verification settings](verification-settings.md)
* [Configuring branch protection](how-to-guides/configuring-branch-protection.md)
