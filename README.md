# nelix

Organize your life into categories, projects and tasks, and track their status

Nelix is a command-line tool for capturing ideas, shaping them into plans, and picking work back up at the next action. Organize areas of life into categories, keep projects in groups, and break plans into nested items. Preserve the words you captured while tracking readiness, work status, open questions, and progress through slices of a plan.

This repository contains release builds only. Source code is not included here.

## Install

With [Homebrew](https://brew.sh/) installed:

```sh
brew install nikolainobadi/nn/nelix
```

After a successful interactive command, a Homebrew installation can prompt you to upgrade when a newer minor or major version is available. With `--yes`, Nelix prints the upgrade command for you to run.

## Get started

Run commands from any folder. Nelix stores your data locally in `~/nelix-data`.

Create a category and a project group, then capture your first idea:

```sh
nelix category create Personal
nelix group create "Weekend Plans" --category personal
nelix capture --group weekend-plans --title "Plan a day hike" --text "I want to find a nearby trail for a day hike." --capture-key first-day-hike --agent codex
nelix list --group weekend-plans --nature unclassified --agent codex
```

This example assumes `personal` and `weekend-plans` do not already exist. Category and group IDs come from their names, lowercased with words joined by hyphens. The capture goes into the new group's Unsorted epic. The final command uses `--nature unclassified` to list the idea you just captured. Commands return JSON.

On a new capture, use `--question` to record an open question or `--suggestion` to save a note attributed to the agent. You can repeat either flag without changing the original text.

Use a new `--capture-key` for each idea. Repeating a key returns the saved item without saving any new questions or suggestions. When running interactively in a terminal, you can omit `--agent` unless you use `--suggestion`; these runs skip friction logging. Outside a terminal, commands other than `category create` and `group create` require `--agent`, which identifies the agent running the command in Nelix's friction log; the example uses `codex`.

## Working with plans

- `apply` saves or updates an item tree from a JSON specification. Only epics and ongoing epics can hold child items. A new `description` replaces the entire saved description. Use `notes` to append dated notes as an array of strings. Nelix skips text already saved as a note on that item.
- Stories, tasks, and bugs can have a `checklist` of entries such as `{"text": "Check trail conditions", "done": true}`. Passing `checklist` to `apply` replaces the full list. Use `item show` to read the entries and `status` to mark the card done when its work is complete.
- Epics and ongoing epics get automatic colors on the board. Set a custom color with `color` in an apply spec. To return to automatic coloring, choose **Automatic** in the app.
- `item show` reads an item's details and direct children.
- `tree` shows a subtree with slice progress, next actions, and open questions.
- `status` changes an item's work status: `backlog`, `planned`, `inProgress`, `inReview`, `blocked`, `done`, or `dropped`. Use `inReview` for work handed off for review and `blocked` for work that cannot proceed.
- `list` filters items by category, group, status, readiness, or nature. By default it lists open stories, tasks, and bugs.
- `category list` and `group list` help you find existing homes for your work.
- `item delete <item-id>` moves an item to the trash. For items with children, choose `--with-children` to trash the subtree or `--release-children` to move the direct children to the group's Unsorted epic.
- `trash list` shows deletion batches; `trash empty` permanently deletes their contents. There is no restore command. Deleting items and emptying trash ask for confirmation; outside a terminal, pass `--yes` only after approving the operation.

If upgrading to 0.0.5, update scripts that read `nelix group list` JSON to use `unsortedID` in place of `inboxID`. Existing group files with `inboxID` still load. Pass `--nature action --nature problem` to `nelix list` to keep the previous default nature filter. In older apply specs, move independently tracked children of stories, tasks, or bugs under an epic, or turn steps on the same card into checklist entries.

If upgrading from 0.0.1, `waiting` has been replaced by `blocked`. Before upgrading, use the previous CLI to change stored `waiting` items to a retained status such as `planned`; after upgrading, set them to `blocked` as appropriate. There is no automatic migration, and stored `waiting` values no longer decode. Update scripts, apply specifications, and filters that use `waiting`.

Use built-in help for command arguments and options:

```sh
nelix --help
nelix capture --help
nelix apply --help
```

## Pick up work from a Git repository

Use `nelix group list` to find an existing group's ID and see its repository links. Run `nelix group update <group-id> --repo <owner/name>` to set the links, replacing the placeholders with your group ID and repository name. This replaces the group's full list of links. Repeat `--repo` for each repository you want to keep, or use `--clear-repos` to remove all of the group's links.

Run `nelix roadmap` from a linked checkout or worktree to see its open epics, recent progress, and next actions as JSON. Nelix uses the checkout's `origin` remote by default. Pass `--repo <owner/name>` to select the repository explicitly, including from outside a checkout.

To link an epic or card to a different repository, set `repos` to an array of `owner/name` strings in its `apply` spec. Nelix uses the item's own links when present, then the nearest ancestor's links, then the group's links. Omit `repos` to keep the item's saved links, or pass `"repos": []` to clear them and resume inheritance.

If you have the Nelix plugin installed in Claude Code, run `/nelix:continue` from a linked checkout to review progress and pick up the proposed next action after you approve it.

## Plan your day

Use `nelix day draft` to review suggested work. When viewing or drafting today's list, Nelix shows open cards from the most recent earlier list as leftovers. When drafting another date, those cards can still appear as regular suggestions if they qualify. Use `nelix day add` with existing story, task, or bug IDs, or use `nelix day capture` to create a task directly on the list. Adding a backlog card moves it to Planned. Use `nelix day show` to see the list and track completion, and `nelix day remove` to take cards off the list while keeping their work status. The commands default to today. Pass `--date YYYY-MM-DD` to use another date.

## Releases

Builds and release notes for every version are on the [releases page](https://github.com/nikolainobadi/nelix-releases/releases).