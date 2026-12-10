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
| Free and Team | 100 free runs for the workspace, valid for 90 days. After that, a run is $1 with top-ups. |
| Scale | 50 runs per developer each month. |
| Enterprise | Bring your own AI keys. No per-run charge. |


A run is counted when it finishes, and only if it actually started checking your change. These don't count:

* A run that stopped because of a problem on Aviator's side.
* A run that was replaced because the pull request moved to a newer commit while it waited for a preview.
* A run that found nothing to verify.
* A run that was cancelled on its own, for example because the pull request closed. A run someone cancels after it started still counts.

On Enterprise, you set your own AI keys under **Verify → Settings → AI Provider**. Runs on your own keys aren't counted or charged.

## Top-ups

On Free and Team, a workspace admin can turn on top-ups to keep verifying after the free runs. Top-ups are $1 a run. Turn them on from the **Billing** page, under **Verification top-ups**:

1. Add a card, if the workspace doesn't have one yet.
2. Turn on **Top up automatically**.
3. Set the **Top-up amount**, between $20 and $1,000. The default is $100, which buys 100 runs.
4. Optionally, set a **Monthly limit**. Top-ups stop for the month when the next one would go past it.

When the workspace has fewer than 5 runs left, Aviator charges the card for one top-up and adds the runs. Runs you buy are valid for 12 months.

If a top-up charge fails, or the monthly limit is reached, admins get an email. After a failed charge, top-ups pause until an admin saves the top-up settings again. Top-ups don't charge while verification is **Off**, and moving the workspace to Free turns them off.

Top-ups are only on Free and Team.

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
* The review says "You've used 100% of the included verification runs, so this isn't verified. The review still works.", followed by how to get more runs.
* On Free, a workspace with no runs left acts as if verification is **Off** until it has runs again: no runs start, and learning team rules waits. **Verify → Settings → Verify** says "You've used 100% of the included verification runs. Reviews keep working.", followed by how to get more runs. When runs come back, so does the mode your admin picked.

On Free and Team, workspace admins get an email when the workspace has used 80% of its runs, unless top-ups are on, and another when it has used them all. On Scale, admins get an email naming the developer who ran out. A workspace with no admins gets these at its billing contacts.

## Getting more runs

| Plan | How |
| --- | --- |
| Free and Team | A workspace admin turns on top-ups on the **Billing** page, at $1 a run. |
| Scale | Contact [support@aviator.co](mailto:support@aviator.co). |
| Enterprise | Runs use your own AI keys, so there's no run limit to raise. |
| Other contract plans | Contact [support@aviator.co](mailto:support@aviator.co). |

The out-of-runs check, the review and the emails all say which applies to your workspace.

## See also

* [Verification settings](verification-settings.md)
* [Configuring branch protection](how-to-guides/configuring-branch-protection.md)
