---
description: Set up Aviator Review in Cursor, and add the optional Aviator plugin.
---

# Cursor

## Set up the hooks

If your team has already committed the hooks, skip `init` and run `aviator login`. See [Who the setup covers](../reference/agent-hooks.md#who-the-setup-covers). 

Otherwise, install the Aviator CLI, then run `aviator init` in your repository:

```bash
brew trust aviator-co/tap
brew install aviator-co/tap/aviator
aviator init --scope self --agents=cursor
```

Without Homebrew, install it as in [Without Homebrew](../setting-up-your-machine.md#without-homebrew), then run just the `aviator init` line.

`--scope self` configures your agent in every repo on this machine. `--scope local` is not supported for Cursor.

Start a new chat so it picks up the hooks.

Cursor also runs Claude Code's hooks. When Cursor's hooks and Claude's hooks are installed, only the Cursor hooks run.

Cursor on Windows runs hooks through PowerShell. `aviator init --scope self` writes hooks PowerShell can run, but the hooks committed to a repo don't run there.

## Add the Aviator plugin (optional)

You don't need the plugin. Without it, the hooks have Cursor run `aviator skill verify-submit` and follow the skill it prints, and Cursor may suggest installing the plugin at the start of a chat.

The plugin adds slash commands: `/verify-submit`, `/verify-review`, `/decisions`, `/specbits` and `/verify-evidence`.

To install it, open **Customize**, go to **Plugins**, click **Add**, choose **From GitHub Repository** and enter `https://github.com/aviator-co/agent-plugins`. Then install **aviator**.

If you use Claude Code with the Aviator plugin installed, Cursor already picks up its skills.

## See also

* [Agent hooks](../reference/agent-hooks.md)
* [Setting up your machine](../setting-up-your-machine.md)
