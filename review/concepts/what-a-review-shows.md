# What a review shows

A review gives your reviewer what they need to trust a change without rebuilding the author's reasoning from the diff. This page covers what's on it, where each part comes from, and what's left for a person to judge.

## The problem with reviewing the diff alone

A diff shows what changed. It doesn't show what the change was for, whether it works, or why it was built this way.

A reviewer used to fill that in by assuming the author had thought through each line, and by asking about the ones that looked odd. With a coding agent, the author may have directed the work without reading every line, and the reasoning stays in a session nobody else sees.

## Four questions

A review splits the work into four questions and answers each one on its own.

| Question | Answered by | Where it comes from |
| --- | --- | --- |
| What is this change for? | [Intent](intent.md) | The author and their agent |
| Does it do that? | [Acceptance criteria](../../verify/how-to-guides/writing-effective-acceptance-criteria.md), results and evidence | Criteria from the author and their agent. Results and evidence from [Verify](../../verify/README.md) |
| Does it break our standing rules? | [Invariants](../../verify/concepts/invariants.md) | The team's catalog. Results and evidence from Verify |
| Why is it built this way, and who made the call? | [Decisions](../decisions/README.md) | The author, their agent, reviewers and review agents |
| What does the change look like? | [Specbits](../specbits/README.md) | The author's agent, with the author's approval |

The first three tell you whether the change does what was agreed. Decisions tell you whether what was agreed, and how it was built, was the right call. Specbits make the change quicker to take in, and nothing judges them.

## Why decisions matter most

Verification checks claims. It can show that the API returns 429 once a client's budget is spent. It can't say whether the budget should be per account or per repo, or whether it's fine to ship without a backfill. Those calls are what's left for a person to judge, and they're where a reviewer's time is best spent.

A decision records one of those calls: the question, the outcome, the reason, and who made it. People and agents are credited separately on every entry, so a reviewer can see which positions a person took and which ones an agent took on its own. A risk a person accepted and a risk an agent accepted without anyone weighing in need different amounts of attention.

## Author and reviewer

The **author** owns the pull request and works with a coding agent. They record the calls behind the change and answer what's still open.

The **reviewer** judges those calls, usually along with the Verify results and evidence. They read what's recorded, push back by commenting or reopening, and approve when they're satisfied.

See [Author and reviewer](../decisions/README.md#author-and-reviewer) for how these positions relate to what's recorded.

## How a review goes

1. **The author builds the change** with their agent.
2. **The agent opens the review** with `/verify-submit`. It writes the intent and criteria and [records the decisions](../decisions/recording-decisions.md) the author confirms.
3. **The author opens the pull request,** which links to the review.
4. **Verify runs,** if the team uses it, when the pull request is marked ready for review or when someone starts a run. See [When a run is triggered](../../verify/concepts/how-verification-works.md#when-a-run-is-triggered).
5. **The reviewer reads the review.** See [Reading a review](../reviewing/reading-a-review.md).
6. **The reviewer and author go back and forth.** The reviewer comments on or reopens decisions, and the author or their agent answers and settles them. See [Work with decisions](../decisions/working-with-decisions.md).
7. **The reviewer approves** from the review page, and the pull request moves on to your normal merge flow. See [Commenting, approving and merging](../reviewing/commenting-approving-and-merging.md).

## What a review doesn't establish

* **A criterion nobody wrote isn't checked.** Part of a review is asking whether the criteria cover the right things.
* **A result is a judgment made from evidence, and it can be wrong.** Read the evidence for the criteria you care about most.
* **A call nobody recorded doesn't appear.** No decisions on a review doesn't mean no calls were made.
* **Decisions aren't verified.** Nothing checks that a decision's summary or resolution is true of the code.
* **The diff still matters.** A review changes where review starts. Read the code wherever your judgment needs it.

## See also

* [Intent](intent.md)
* [Decisions](../decisions/README.md)
* [How verification works](../../verify/concepts/how-verification-works.md)
* [Audit trails and compliance](../../verify/concepts/audit-trails-and-compliance.md)
