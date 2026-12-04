# Specbits

A specbit is a small piece of a spec for one change: a short table, a few sentences, or a diagram that shows something about the change that's hard to see from the intent and the diff. A review's specbits appear in the **Overview** section of the review page, after the intent and before the diff.

They're written by the author's coding agent and submitted once the author approves them. To add them to a review, see [Add specbits to a review](../how-to-guides/adding-specbits-to-a-review.md). To tell agents what your team wants to see, see [Write specbit guidance for your team](../how-to-guides/specbit-guidance-files.md).

{% hint style="info" %}
Specbits were called artifacts before CLI v0.0.39. `aviator artifacts` still works, and the HTTP API still uses that name.
{% endhint %}

### What a specbit is for

A specbit is a good fit for:

* What the system now does in each case, as a before and after.
* A table, column, or contract that changed shape.
* A new or changed path between services, states, or actors.
* The strings a user can now see, by state or trigger.
* New flags, limits, and other values a reader should know.
* What the change exposes, trusts, or checks.

It's a poor fit for anything the intent already says, anything one diff hunk shows in full, or a description of how the surrounding system already works. A review with no specbits is normal.

Specbits sit next to a few similar things:

| Thing | What it does | How a specbit differs |
| -------------------- | ------------------------------------------------ | -------------------------------------------------------------- |
| Intent | Says what the change is for. | Shows the shape of the change, not its purpose. |
| Acceptance criterion | States what the code must do. Verify judges it. | Nothing judges it. It helps a reader, and doesn't gate anything. |
| [Decision](decisions.md) | Records why something was built this way. | Shows what was built. A "why" belongs in a decision. |
| Evidence | Shows what the running change did. | Is written by the agent, not captured from a run. |

### What a specbit holds

| Field | Description |
| ------------ | ------------------------------------------------------------------------------------------------ |
| `category` | The tab it sits under in the Overview. Free text, such as `Behavior`, `Data model`, or `User copy`. |
| `title` | What it shows, specific to this change. Specbits start collapsed, so the title is what a reader sees first. |
| `body` | Optional. Markdown: a table or a few sentences. |
| `diagram` | Optional. Mermaid source. Nodes marked `:::new`, `:::changed`, and `:::removed` are highlighted. |
| `pr_numbers` | Optional. On a review that covers several PRs, the PRs this specbit is about. |

Each specbit needs a body, a diagram, or both.

#### Links to the code

A link in a body can point at a file, as `[polls every 2s](frontend/src/QueueButton.tsx:165-180)`. The target is a path from the repo root, with an optional line or line range.

* When the specbits were written against the PR's current head and the PR changed that file, the link opens the file in the PR's diff.
* Otherwise it opens the file at the commit the specbits were written against.

After a new commit, links stop pointing into the diff until the specbits are submitted again for the new head.

### The set

A review has one current set of specbits. Each submission replaces the whole set, so a submission carries every specbit that should remain. A set has 1 to 30 specbits, and it can be replaced but not emptied.

Each set records who submitted it and, optionally, the commit it was written against and a one-line summary. Earlier sets stay attached to the verification runs that started while they were current, so an older run still shows what its reviewers saw.

### Guidance from your team

What's worth showing depends on the code. A team that owns migrations wants the data shape, and a team that owns a checkout page wants the copy. Teams say so in guidance files checked into the repo, and the agent reads the ones that apply to the files a PR changes. See [Write specbit guidance for your team](../how-to-guides/specbit-guidance-files.md).

Guidance tells the agent where to look. It doesn't require a specbit, and nothing checks that one was written.

### What specbits don't do

* **They don't affect the Verify check or merging.**
* **They don't get a verdict.** Verify doesn't check them against the code, so a specbit can be wrong or out of date.
* **They don't update themselves.** After a push that changes what one shows, the agent has to submit the set again.
* **They don't sync with GitHub.** They aren't posted to the PR.

### See also

* [Add specbits to a review](../how-to-guides/adding-specbits-to-a-review.md)
* [Write specbit guidance for your team](../how-to-guides/specbit-guidance-files.md)
* [How Verify reviews a change](review-model.md)
* [Aviator CLI: `aviator specbits`](../reference/cli.md#aviator-specbits)
