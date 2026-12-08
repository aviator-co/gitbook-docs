---
description: Agents write code faster than anyone can check it. Verify checks the running change against its acceptance criteria, with evidence.
icon: shield-check
---

# Verify

Coding agents write code faster than anyone can check it. Verify does the checking: it runs your change, tests it against the acceptance criteria on its review, and shows you the evidence. This page covers why that matters and what Verify does.

## The bottleneck moved

When an agent writes the code, review becomes the slow part. Someone still has to answer "does this actually work?", and the usual way to answer it is to read the diff line by line, pull the branch, and click through it.

That doesn't scale. An agent can open ten pull requests in the time it takes to check one. So reviewers skim, approve what looks plausible, and bugs land that nobody ran. Reading more carefully doesn't fix it. There's just more code than people to read it.

## What Verify does

Every [review](../review/README.md) carries acceptance criteria: what the change must do, one checkable claim each. Verify checks each one against your change and puts the result on the review.

* **It runs the change.** Verify opens the pull request in a [preview](concepts/previews.md), and an agent uses the app the way a person would: it signs in, clicks through, calls the API.
* **It shows its work.** Each result comes with evidence: screenshots, logs, API calls, and the steps it took. You can see why something passed, not just that it did.
* **It applies your team's rules.** [Invariants](concepts/invariants.md) are the comments your reviewers keep repeating, written down once. Verify checks every matching change against them.
* **It reports on the pull request.** The `aviator/verify` check goes green or red, so you can [gate merges](how-to-guides/configuring-branch-protection.md) on it.

Without a preview, Verify still checks every criterion by reading the code. Add a preview when you want results from the running app.

## What's left for the reviewer

Verify answers "does it do what it says?" Your reviewer still answers "is that the right thing to do?" They read the intent and the [decisions](../review/decisions/README.md) on the review, look at the evidence for what they care about most, and approve. They spend their time on judgment, not on clicking through the app.

## Get started

1. [Open your first review](../review/your-first-review.md). Verify runs when the pull request is marked ready for review.
2. [Read the results](how-to-guides/understanding-verification-results.md) and fix what failed.
3. [Create a preview](how-to-guides/creating-a-preview.md) when you want results from the running app.
4. [Set up your team's invariants](setting-up-org-invariants.md).

## Learn more

* [How verification works](concepts/how-verification-works.md): criteria, scenarios, evidence and results.
* [Writing effective acceptance criteria](how-to-guides/writing-effective-acceptance-criteria.md)
* [Submitting evidence from your own run](how-to-guides/submitting-evidence-from-your-own-run.md), when Verify can't run the change itself.
* [Audit trails and compliance](concepts/audit-trails-and-compliance.md)
