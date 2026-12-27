# Settings of this project

Fill in every `<...>`. The skill reads its settings before it does anything. Keep passwords, tokens and customer data
out of them.

If the skill is installed for all your projects, leave this file as the template: copy it to
`.claude/orca-task-flow.md` in each project's folder and fill it in there. The skill reads that file first.

| Setting | Value | Example |
|---|---|---|
| Owner: who reviews every diff and merges | `<name>` | Sam |
| Language of the chat | `<language>` | English |
| Repositories, as `orca repo list` names them | `<repo>, <repo>` | `backend, frontend` |
| Default branch, per repository | `<branch>` | `main` |
| Branch prefix | `<prefix>` | `feature` |
| Epic branch, when there is one | `<branch>` | `feature/abc-100-search-epic` |
| Integration worktree: where the epic branch is checked out, and on which machine | `<path>`, on `<machine>` | `~/orca/workspaces/backend/abc-100-search-epic`, on `local` |
| Planning repository, when there is one | `<repo>` | `planning` |
| Model | `claude-opus-5-6` | |
| Effort | `high` | |
| Fallback model | `fable` | |

`orca agent models --agent claude` lists the model ids and the short names, such as `opus`, that Orca knows. An id that
is not in the list is passed to the agent as it is. Choose an effort that both models accept: Orca refuses a launch with
an effort that the model does not support.

## Machines

One row for each machine that holds clones of this project. The first row is the default. For one task you can name
another row: "take ABC-123 on buildbox", "open it locally". Keep one row for each machine you use: with one machine,
delete the other row.

| Machine | SSH name | Clones folder there: the main clones, registered in Orca |
|---|---|---|
| `local`: this machine | | `<path>`, such as `~/orca/projects` |
| `<name>` from `orca environment list`, such as `buildbox` | `<host>` | `<absolute path>`, such as `/Users/sam/orca/projects` |

## Tracker

- Where the tasks live, and the tool or skill that reads them: `<tracker, tool>`
- The status that means "free to start": `<status>`
- Fields to fill when a task is taken, and their values: `<status, assignee, team, sprint>`
- Where the current sprint is looked up (it changes, so do not write its number here): `<board or query>`
- The command or skill the agent starts with, if there is one: `</skill KEY>`

## Checks

- How the tests run in each repository: `<command>`
- The review bot on pull requests, and how to start it when it skips one: `<bot, comment>`
