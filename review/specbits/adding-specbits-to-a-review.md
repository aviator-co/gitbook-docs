# Add specbits to a review

[Specbits](README.md) are the short tables, notes, and diagrams in a review's Overview. Your coding agent writes them with the `/verify-submit` skill, and you approve them before they're submitted.

### Before you start

Install the Aviator CLI (v0.0.41 or later). See [Setting up your machine](../setting-up-your-machine.md).

### Run it

`/verify-submit` drafts specbits along with the intent and acceptance criteria, and shows you all of it together. Once you confirm and the branch is pushed, it submits them.

To add or change specbits on a review that already exists, ask in plain words, such as "add a before and after to this review" or "does this PR need a diagram?".

The skill:

1. **Reads the review.** The intent, the decisions, and any specbits already there.
2. **Reads your team's guidance.** The [guidance files](specbit-guidance-files.md) that apply to the files the PR changes.
3. **Decides what helps.** It asks what a reviewer would otherwise have to read the diff to find out. When the intent already says all of it, it tells you so in a line, with what it considered, and writes none.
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

A specbit doesn't change when the code does, so the agent checks them after a push. It resubmits moved line numbers on its own, and shows you anything new or changed first.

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
      "title": "When a review link gets a Slack preview",
      "body": "| Link | Before | After |\n| --- | --- | --- |\n| Public review | No preview | Title and status |\n| Private review | No preview | No preview |"
    }
  ]
}
```

A submit replaces the whole set. To change one specbit, start from `aviator specbits list r/123 --json`, edit it, and submit the result. See [`aviator specbits`](../reference/cli.md#aviator-specbits) for the full format.

### See also

* [Concepts: Specbits](README.md)
* [Write specbit guidance for your team](specbit-guidance-files.md)
* [Aviator agent plugins](https://github.com/aviator-co/agent-plugins)
