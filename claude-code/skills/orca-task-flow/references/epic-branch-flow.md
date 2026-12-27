# Tasks merge into the epic branch; one chat integrates it

For an epic whose tasks run in parallel. Each task has its own worktree in its repository and merges into the epic
branch. One chat, the integration session, reviews the epic branch and takes it to the default branch, so nobody has to
ask who merges what and from where. It works in the integration worktree of the settings, on the machine they name
for it, never in a main clone. If the settings name none, ask the user where the epic branch is checked out.

## Who does what

| | Task agent, in Orca | Integration session | Owner |
|---|---|---|---|
| Builds the task and opens its pull request into the epic branch | yes | no | says go |
| Edits the plan or the architecture | no, asks for the change | yes | reviews |
| Changes versions and logs, syncs the tracker | no | yes | reviews |
| Pulls the default branch into the epic branch | no | yes | says go |
| Opens the epic's pull request | no | yes | says go |
| Merges | no | no | yes |

## When the code contradicts the plan

1. The task agent stops that part and drafts a comment on its task. The first line is `Planning change needed:`, then
   what does not hold and the file and function that show it. It posts the comment on the owner's yes.
2. A task agent does not message the integration session, so the owner asks that session to read the requests.
3. The integration session makes a small fix, such as a criterion's wording, on the epic branch itself. A change that
   needs a review of its own, such as a decision or a new task, gets a worktree in the planning repository, made as in
   the skill's "Take a task", with two differences: it is named after the epic's key, and the tracker steps are skipped.
   Its base is the epic branch if the planning repository has one, otherwise that repository's default branch. Its
   prompt adds: "Content only: no version, no change log, no tracker."

## After each merge into the epic branch

1. Bring the integration worktree up to date and read what came in: `git -C <integration worktree> pull --ff-only`. If
   it cannot fast-forward, stop and tell the owner.
2. Run the plan's validators, if the project has them. They, not the commit messages, say whether the plan changed.
3. Raise the version once for everything that came in, then sync the tracker. Sync after the merge, never before.
4. Say which tasks are free now.
5. Remove the merged worktrees, as in the skill's "Follow, relaunch, clean up".

## Bringing in the default branch

1. Bring the integration worktree up to date, `git -C <integration worktree> pull --ff-only`, and stop and tell the
   owner if it cannot fast-forward. Then look for conflicts before merging:
   `git -C <integration worktree> merge-tree --write-tree origin/<default branch> origin/<epic branch>`.
2. Run the validators and tests.
3. Merge without committing: `git -C <integration worktree> merge --no-ff --no-commit origin/<default branch>`.
4. Run the validators and tests again and compare. A new failure is reported, not explained away.
5. Show the owner the result. Commit and push on their yes; on their no,
   `git -C <integration worktree> merge --abort`.

## When the epic branch starts again

After a squash merge into the default branch, the epic branch is deleted and started again from the default branch under
the same name. A task branch cut from the old one is rebased before its pull request. The task agent does it in its own
worktree. The commit it was cut from is the oldest entry of the task branch's reflog or, if the branch was rebased
this way before, the commit of its newest `rebase (finish): ... onto <commit>` entry:

```bash
git fetch origin
git reflog <task branch> | tail -1
git rebase --autostash --onto origin/<epic branch> <the commit it was cut from>
```

`--autostash` keeps the changes that are not committed yet. If they do not come back cleanly, the agent stops and tells
the owner.

The task agents do not know that the epic branch started again. The integration session sends these commands to each
open one, `orca agent send orca_session_id:<agent id> "<text>"`, or the owner pastes them into its chat.

A branch that was already pushed then needs `git push --force-with-lease`. That is done on the owner's yes only.
