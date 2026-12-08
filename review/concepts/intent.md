---
description: What belongs in a review's intent, and where it comes from.
---

# Intent

The intent is the first thing on a review: a few sentences on what the change is for. This page covers what belongs in it and where it comes from.

## What it's for

The intent tells the reviewer what the change should do before they look at how. It carries what the diff can't: the problem being solved, who it's for, and the constraints the author had in mind. If the reviewer disagrees with the intent, nothing else on the review matters yet.

A good intent:

* Says what changes for a user or a caller, not which files moved.
* Names the constraints that aren't visible in the code, like "must stay backwards compatible with v1 clients".
* Says what's out of scope when someone might expect it to be in.

For example:

> Rate-limit the public API per account, so one heavy customer can't slow down everyone else. Clients over the limit get a 429 with a `Retry-After` header. Internal service tokens aren't limited.

## Where it comes from

Your coding agent writes it when it runs `/verify-submit`, from what you asked for and what the two of you built. It shows you the intent before it submits, so you can fix anything that's off. You submit after the work is done, not before, so there's no separate step to agree on a plan first.

Your team can steer how the agent writes it with [team guidance](../setting-up-your-team.md#add-team-guidance-optional).

## Intent, criteria and decisions

| | What it says | Who checks it |
| --- | --- | --- |
| **Intent** | What the change is for. | The reviewer reads it. |
| **[Acceptance criteria](../../verify/how-to-guides/writing-effective-acceptance-criteria.md)** | What the change must do, one checkable claim each. | [Verify](../../verify/README.md) checks them against the running code. |
| **[Decisions](../decisions/README.md)** | Why it was built this way, and who made each call. | The reviewer judges them. Nothing verifies them. |

## Changing it

To change the intent or criteria on a review you already have, run `/verify-submit` again or ask your agent to update the review. It updates the existing review with [`aviator edit`](../reference/cli.md#aviator-edit). Each pull request gets one review, so a fresh submission for a branch that already has one is refused with a `409 session-exists` error that names the existing review.

## See also

* [What a review shows](what-a-review-shows.md)
* [Writing effective acceptance criteria](../../verify/how-to-guides/writing-effective-acceptance-criteria.md)
