---
description: Choose when verification runs for your workspace, and what the PR check says when it doesn't.
---

# Verification settings

A workspace admin picks when verification runs. This page covers the three modes, the check a pull request gets when nothing runs, and what the CLI says.

## Pick a mode

Go to **Verify → Settings → Verify**. Under **When verification runs**, pick a mode. It applies to every repository in the workspace. Only admins can change it; everyone else sees it read-only.

| Mode | Pull request events | Someone starts a run |
| --- | --- | --- |
| **Automatic** (default) | Runs start on their own, for example when a pull request is ready for review. See [When a run is triggered](concepts/how-verification-works.md#when-a-run-is-triggered). | Runs. |
| **Manual only** | Nothing starts on its own, except a run for [evidence you submitted](how-to-guides/submitting-evidence-from-your-own-run.md). | Runs, from the review or with `aviator verify r/<n>`. |
| **Off** | Nothing runs. | Refused. |

In every mode, reviews keep working: intent, decisions, criteria, comments, approving and merging. Each run you start in Manual only mode counts as a run. See [Pricing and limits](pricing-and-limits.md).

While verification is **Off**, Aviator also stops learning [team rules](concepts/invariants.md) from your repositories' review history. It starts again when verification is back on.

### When the free runs are used up

A Free workspace with no runs left acts as if verification is **Off** until it has runs again. The settings say "You've used 100% of the included verification runs. Reviews keep working.", followed by how to get more runs. They still show the mode your admin picked, and that mode comes back with the runs.

On Free and Team, the settings also show **Verification runs: X of Y left**, with the date the runs are valid until.

## Review ready, not verified

When a pull request gets no run, the `aviator/verify` check doesn't wait forever. It finishes as **neutral**, titled **Review ready, not verified**, and links to the review. That happens when:

* Verification is **Off**.
* It's **Manual only** and nobody started a run.
* The workspace is out of runs.

GitHub treats a neutral check as passing, so it doesn't block merging, even when `aviator/verify` is a required check. See [Configuring branch protection](how-to-guides/configuring-branch-protection.md).

The check is posted once per commit. It never covers a run's result: if a run already reported on the commit, the neutral check isn't posted over it.

A pull request whose author doesn't have an Aviator account has no review. When verification is **Off** or **Manual only**, it gets a neutral check titled **Not verified** instead.

## What the CLI and API say

When your agent or the CLI asks for a run that can't start, the REST API answers with an error and the review's link, so the agent can still share the review:

| Case | Status | Error |
| --- | --- | --- |
| The workspace is out of runs | `402` | `run-limit-reached` |
| Verification is **Off** | `409` | `verification-off` |

In both cases the message ends with "The review is ready to share:" and the link.

## See also

* [Pricing and limits](pricing-and-limits.md)
* [How verification works](concepts/how-verification-works.md)
