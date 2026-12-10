---
description: Block merges until the aviator/verify check passes.
---

# Configuring branch protection

## How to

Require Aviator Verify to pass before PRs can merge by adding it to your GitHub branch protection rules.

### Prerequisites

* Admin access to the GitHub repository
* Aviator Verify enabled for the repository

### Steps

#### 1. Open branch protection settings

In GitHub, go to your repository’s **Settings → Branches**.

Click **Add rule** or edit an existing rule for your protected branch (usually `main`).

#### 2. Require status checks

Under “Protect matching branches,” enable:

```
☑ Require status checks to pass before merging
```

#### 3. Add the Verify check as required

In the search box, type "aviator" and select:

```
☑ aviator/verify
```

This makes verification a required check. PRs cannot merge until verification passes.

{% hint style="info" %}
When a commit gets no verification run, because verification is off, set to Manual only with no run started, or out of runs, the check finishes as **neutral**, titled "Review ready, not verified". GitHub treats a neutral check as passing, so a required `aviator/verify` check doesn't block those pull requests. See [Verification settings](../verification-settings.md#review-ready-not-verified).
{% endhint %}

#### 4. Optional: Require branches to be up to date

Enable this option if you want PRs to be based on the latest target branch:

```
☑ Require branches to be up to date before merging
```

This helps avoid merge conflicts but can create more CI load.

#### 5. Save changes

Click **Save changes** at the bottom of the page.

### Testing the configuration

Open a PR for a branch where you've submitted an intent with `/verify-submit` or `aviator verify`. You should see:

1. The `aviator/verify` check appears.
2. Merge button is disabled until verification passes.
3. If verification fails, the PR cannot be merged (without admin override).
4. If no run starts because verification is off, manual or out of runs, the check is neutral and the PR can merge.

### Bypassing verification

Admins can bypass branch protection for emergencies. This is logged in both GitHub and Aviator audit trails.

To allow admin bypass:

```
☑ Allow specified actors to bypass required pull requests
```

Add users or teams who should have bypass ability.

### Multiple required checks

You likely have other required checks (CI, tests, linting). The `aviator/verify` check works alongside them:

```
Required checks:
☑ ci/build
☑ ci/test
☑ aviator/verify
```

All checks must pass for the PR to merge.

### See also

* [Connect a repository](../../review/connect-a-repository.md)
* [GitHub integration](../../review/reference/github-integration.md)
