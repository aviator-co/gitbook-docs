# Write specbit guidance for your team

What a reviewer wants to see depends on the code that changed. Guidance files let a team say what [specbits](../concepts/specbits.md) they want in reviews that touch their code. They're markdown files checked into the repo, and the `/aviator:specbits` skill reads the ones that apply to the files a PR changes.

### The file

```markdown
---
category: "Data model"
paths: ["migrations/**", "src/**/models.py"]
---
The table or column before and after, and whether existing rows need a backfill.
```

| Part | Description |
| ---------- | --------------------------------------------------------------------------------------------- |
| `category` | The tab the specbit sits under in the review's Overview. |
| `paths` | Optional. Patterns for the changed files this guidance applies to, following `.gitignore` rules, as `paths` in `verify.yml` do: a pattern without a `/` matches at any depth (`*.py` matches `src/payments/models.py`), a leading `/` anchors it, a trailing `/` matches a directory and everything under it, `**` matches any number of directories, and `!` excludes what an earlier pattern matched. |
| Body | A sentence or two, in plain words, on what the reader wants to see. |

Write the body the way you'd ask a teammate: "show the rows of the pricing table that changed", "list every new string a customer can see". The agent reads it as a place to look. It still decides whether a specbit there makes this change clearer, so a PR that matches your guidance can end up with none.

### Where files go

Guidance can live in one central folder, next to the code, or both.

#### In the central folder

```
.aviator/specbits/<name>.md
```

* `paths` resolve from the repo root.
* A file with no `paths` applies to every PR in the repo. Put that guidance in `.aviator/specbits/general.md`, which is read first.
* A `README.md` in the folder isn't treated as guidance, so the folder can explain itself.

Use the central folder when you want to see all of a repo's guidance in one place, or for guidance that spans several directories.

#### Next to the code

```
src/payments/<name>.specbits.md
```

* `paths` resolve from the directory the file is in, as in a `.gitignore` there, so they only match files under it.
* A file with no `paths` applies to every change under that directory.

Use this when a team wants to own its guidance along with its code. The file is covered by whatever ownership rule covers the directory.

#### When several files apply

Every file that applies to a PR is read. A file in `src/` and one in `src/payments/` both apply to a change under `src/payments/`, and neither overrides the other.

### Who can change guidance

Guidance changes through a pull request like any other file, and your repo's code ownership decides who approves it:

* A file next to the code belongs to whoever owns that directory.
* A file in `.aviator/specbits/` belongs to whoever owns `.aviator/`, often a platform team. To hand a file to another team, add an ownership rule for it.

### See what applies to a branch

```bash
aviator specbits guidance
```

This runs locally. It lists the guidance files that apply to the files your branch changed, with the changed files each one matched. It compares against the repo's default branch, or the branch you name with `--base`.

```bash
aviator specbits guidance --base my-parent-branch   # for a stacked branch
aviator specbits guidance --all                     # every guidance file in the repo
```

A file with a missing `category` or a header that can't be read is reported as a warning and skipped.

### Examples

Repo-wide, in `.aviator/specbits/general.md`:

```markdown
---
category: "User copy"
---
Every new or changed string a customer can see, as a table by where it appears.
```

For one area, in `.aviator/specbits/auth.md`:

```markdown
---
category: "Security considerations"
paths: ["src/auth/**", "src/**/permissions.py"]
---
What the change exposes or trusts that it didn't before, and where the check is.
```

Next to the code, in `services/billing/invoices.specbits.md`:

```markdown
---
category: "Behavior"
---
What happens to an invoice in each state, before and after, including the states that don't change.
```

### See also

* [Concepts: Specbits](../concepts/specbits.md)
* [Add specbits to a review](adding-specbits-to-a-review.md)
* [Aviator CLI: `aviator specbits`](../reference/cli.md#aviator-specbits)
