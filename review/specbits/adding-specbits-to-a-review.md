# Add specbits to a review

[Specbits](README.md) are the short tables, notes, and diagrams in a review's Overview. Your coding agent writes them with the `/aviator:specbits` skill, and you approve them before they're submitted.

### Before you start

* Install the Aviator CLI (v0.0.41 or later). See [Setting up your machine](../setting-up-your-machine.md).
* The branch needs a review. Ask your agent to submit the branch for review first if it doesn't have one.
* Push the branch. Links from a specbit into the PR's diff need the commit to be on GitHub.

### Run it

`/verify-submit` does this for you. Once it has created or refreshed a review and the branch is pushed, it loads the specbits skill for that review.

To run it yourself, in the agent session that did the work:

```
/aviator:specbits
```

You can also ask in plain words, such as "add a before and after to this review" or "does this PR need a diagram?". Without the Aviator plugin, ask your agent to run `aviator skill specbits` and follow it.

The skill then:

1. **Reads the review.** The intent, the diff against the branch's parent, the decisions, and any specbits already there.
2. **Reads your team's guidance.** The [guidance files](specbit-guidance-files.md) that apply to the files the PR changes.
3. **Decides whether anything helps.** It asks what about this change is hard to see from the intent, the diff, and the decisions. When the answer is nothing, it tells you so in a line and stops.
4. **Shows you the drafts.** Each specbit's category and title, a line on what it clarifies, and the body or diagram source in full.
5. **Submits on your yes.** Nothing is sent until you confirm.

Then open the review and check that each diagram rendered and each link goes where you meant.

### What makes a good one

* **Small enough to take in at a glance.** A table of four cases reads faster than four paragraphs.
* **A title that says what it shows.** Specbits start collapsed.
* **A diagram only when a picture is clearer than a table.** Draw systems, services, states, and actors. A diagram that walks from function to function is the diff redrawn.
* **Links on the phrase they support.** Link the few places a reader would jump to.
* **No "why".** A reason belongs in a [decision](../decisions/README.md).

Leave out secrets, customer names, and production data. Anyone who can see the review can read its specbits.

### After a push

A specbit doesn't change when the code does. After a push that changes what one shows, ask the agent to update it. It submits the whole set again, with your yes.

A new commit also moves the PR's head, so links into the diff fall back to links at the older commit until the set is submitted again.

### By hand, with the CLI

```bash
aviator specbits list r/123                          # the current set
aviator specbits show r/123 31                       # one specbit, with its Mermaid source
aviator specbits submit r/123 --file specbits.json   # replace the set
```

A minimal file:

```json
{
  "head_sha": "<git rev-parse HEAD>",
  "author": {"role": "person"},
  "specbits": [
    {
      "category": "Behavior",
      "title": "When a runbook link gets a Slack preview",
      "body": "| Link | Before | After |\n| --- | --- | --- |\n| Public runbook | No preview | Title and status |\n| Private runbook | No preview | No preview |"
    }
  ]
}
```

A submit replaces the whole set. To change one specbit, start from `aviator specbits list r/123 --json`, edit it, and submit the result. See [`aviator specbits`](../reference/cli.md#aviator-specbits) for the full format.

### See also

* [Concepts: Specbits](README.md)
* [Write specbit guidance for your team](specbit-guidance-files.md)
* [Aviator agent plugins](https://github.com/aviator-co/agent-plugins)
