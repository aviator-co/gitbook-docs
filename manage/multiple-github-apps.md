---
description: >-
  Connect an extra GitHub App to your Aviator workspace to raise your GitHub API
  rate limit.
---

# Using Multiple GitHub Apps

GitHub limits how many API requests an app can make each hour. If your organization is busy enough to hit that limit, you can create a GitHub App of your own and connect it to Aviator. Each app you add comes with its own hourly limit.

The main Aviator app stays installed and keeps receiving webhooks, merging pull requests and posting checks. Aviator uses your app for reading from GitHub, opening pull requests and posting comments, so some of those will show your app's name.

You need to be an admin of your Aviator workspace and an owner of your GitHub organization.

{% hint style="info" %}
For on-prem, replace `app.aviator.co` with your Aviator hostname and `github.com` with your GitHub hostname.
{% endhint %}

## 1. Create the GitHub App

In your GitHub organization, go to **Settings > Developer settings > GitHub Apps** and click **New GitHub App**. Use these settings:

| Setting | Value |
| --- | --- |
| GitHub App name | Any name, such as `acme-aviator` |
| Homepage URL | `https://aviator.co` |
| Request user authorization (OAuth) during installation | Off |
| Setup URL | `https://app.aviator.co/api/setup/alt-tokens/<app-slug>` |
| Webhook > Active | Off |
| Permissions | The same as the main Aviator app, listed in [GitHub App Permissions](github-app-permissions.md) |
| Where can this GitHub App be installed? | Only on this account |

`<app-slug>` is the last part of the app's URL, `https://github.com/apps/<app-slug>`. GitHub makes it from the name, so `Acme Aviator` becomes `acme-aviator`.

After creating the app, note its **App ID**, then click **Generate a private key** to download the key.

## 2. Add the app to Aviator

Go to [app.aviator.co/settings/workspace/ghapps](https://app.aviator.co/settings/workspace/ghapps), click **Add new app** and enter:

* **GitHub Name**: the app slug followed by `[bot]`, such as `acme-aviator[bot]`
* **GitHub App ID**: the App ID from step 1
* **Private Key**: the full contents of the key file you downloaded

## 3. Connect the app

Back on the list of apps, click **Connect** and install the app on your organization. Choose **All repositories**.

{% hint style="warning" %}
Aviator uses the app for every repository in your workspace. If the app can't access one of them, MergeQueue can fail on that repository.
{% endhint %}

The app's status changes to **Connected** and Aviator starts using it right away. You can add more apps the same way.

## Removing an app

If something goes wrong after connecting, delete the app from the same page. Aviator goes back to using only the main app.
