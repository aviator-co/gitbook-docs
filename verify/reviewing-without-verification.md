# Reviewing without verification

A review doesn't need a verification run. Your agent still turns its session into a review your teammates can read, share and approve. Verification adds Aviator's own check of each criterion on top. It's optional.

### Verification modes

A workspace admin picks the mode in **Settings → Verify**, under **When verification runs**. Other members can see it but not change it.

| Mode | What runs |
| --- | --- |
| **Automatic** (default) | Each pull request is verified when it's ready for review. |
| **Manual only** | Only runs someone starts from the review, and runs started by an evidence submission. A new push doesn't start a run on its own. Each run uses 1 run ($1). |
| **Off** | Nothing is verified. Team invariants aren't mined from PR comments either. |

Verification also turns off on its own when a workspace's credits run out. Adding credits or turning on top-ups brings back the mode the admin picked. See [Pricing and limits](pricing-and-limits.md).

### What the review shows

Without verification, the review page still has everything the author and their agent sent:

* **Intent:** what the change is for.
* **Decisions:** the calls behind the change, and whether a person or the agent made each one.
* **Acceptance criteria:** a checklist of what the change should do, marked as not verified.
* **Evidence:** screenshots, logs and other output the author's agent captured from its own run, shown as submitted.
* **Comments,** synced both ways with GitHub.
* **Approve and add to queue,** as usual.

What you don't get is Aviator's verdict on each criterion and invariant, or Aviator's own evidence.

### The PR check

When a run is skipped because verification is off or manual, or because credits ran out, the Verify check on the pull request is **neutral**, titled "Review ready, not verified", and links to the review. A neutral check counts as passing on GitHub, so it never blocks merging, even when the check is required in your [branch protection](how-to-guides/configuring-branch-protection.md).

### What your agent does

`/verify-submit` works the same way whatever the mode: it captures the intent, acceptance criteria and decisions, creates the review, and prints its link.

If the agent asks for a run and verification is off or out of credits, the CLI answers with `run-limit-reached` and the review link. The agent treats that as normal: it shares the link, tells you the review is ready and that comments, decisions and approval still work, and doesn't retry.
