# nelix

Organize your life into categories, projects and tasks, and track their status

Nelix is a command-line tool for capturing ideas, shaping them into plans, and picking work back up at the next action. Organize areas of life into categories, keep projects in groups, and break plans into nested items. Preserve the words you captured while tracking readiness, work status, open questions, and progress through slices of a plan.

This repository contains release builds only. Source code is not included here.

## Install

With [Homebrew](https://brew.sh/) installed:

```sh
brew install nikolainobadi/nn/nelix
```

## Get started

Run commands from any folder. Nelix stores your data locally in `~/nelix-data`.

Create a category and a project group, then capture your first idea:

```sh
nelix category create Personal
nelix group create "Weekend Plans" --category personal
nelix capture --group weekend-plans --title "Plan a day hike" --text "I want to find a nearby trail for a day hike." --capture-key first-day-hike --agent codex
nelix list --group weekend-plans --agent codex
```

This example assumes `personal` and `weekend-plans` do not already exist. Category and group IDs come from their names, lowercased with words joined by hyphens. The capture goes into the new group's Inbox, and the final command lists its open actions and problems. Commands return JSON.

Use a new `--capture-key` for each idea. Repeating a key returns the saved item instead of creating a duplicate. Commands other than `category create` and `group create` require `--agent`, which identifies the agent running the command in Nelix's friction log; the example uses `codex`.

## Working with plans

- `apply` saves or updates an item tree from a JSON specification.
- `item show` reads an item's details and direct children.
- `tree` shows a subtree with slice progress, next actions, and open questions.
- `status` changes an item's work status: `backlog`, `planned`, `inProgress`, `waiting`, `done`, or `dropped`.
- `list` filters items by category, group, status, readiness, or nature.
- `category list` and `group list` help you find existing homes for your work.

Use built-in help for command arguments and options:

```sh
nelix --help
nelix capture --help
nelix apply --help
```

## Releases

Builds and release notes for every version are on the [releases page](https://github.com/nikolainobadi/nelix-releases/releases).
