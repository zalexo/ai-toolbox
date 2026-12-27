# Orca task flow

A Claude Code skill for running tasks in parallel with Orca: one worktree, one branch and one agent chat per task, with
every diff reviewed before it is committed. The session you talk to prepares each task, starts an agent for it in Orca
and later cleans up; you review the diffs and merge. A task comes from your tracker or from your own words.

## Requirements

- Orca with its `orca` command line. The commands were checked against Orca 1.4.310 and 1.4.322 on macOS.
- Claude Code, and Git 2.38 or later with access to the repositories.
- For tracker tasks: a task tracker, and a tool or skill with which Claude Code reads and updates it.

## Install

1. Copy this folder to `~/.claude/skills/orca-task-flow/` for all your projects, or to
   `<your project>/.claude/skills/orca-task-flow/` for one project.
2. Clone each repository into the clones folder and register it: `orca repo add --path <absolute path of the clone>`.
   With two machines, clone on each one you use, and register the other machine's clones from this one:
   `orca repo add --environment <machine> --path <absolute path on that machine>`.
3. Fill in the settings. For one project, edit `settings.md` in the installed folder. For several projects, copy
   `settings.md` to `.claude/orca-task-flow.md` in each project's folder and fill it in there; that file wins. The
   project's folder is the one you start Claude Code in: not a clone and not a worktree, for example the folder above
   the clones.
4. Start a new Claude Code session and say "I take <task>".

## Remove

Delete the installed folder and, in each project's folder, the `.claude/orca-task-flow.md` you created. Worktrees
that are still open stay in Orca, each with its notes in `.orca-task-flow/`. Before you remove one, look for work
that is not merged. Then run `orca worktree rm --worktree path:<worktree path>`; files that Git ignores, such as `.env`,
go with the worktree.

## Two machines

Orca on one machine can drive Orca on another one that is paired with it (`orca environment list`). List both
machines in the settings, each with its clones folder, and the other one with its SSH name. A task opens on the first
machine of the list, or on the one you name: "take ABC-123 on buildbox", "open it locally". The Git host and the
tracker stay the shared truth: each machine has its own clones. The paired server keeps its own list of projects and
its own agent sign-in, apart from the Orca app that runs on that machine.

## What the skill leaves in a worktree

Each worktree gets a folder `.orca-task-flow/` with the prompt the agent was given (`prompt.md`) and the launches of
the task with their agent ids (`task.md`). The folder hides itself from Git with its own `.gitignore`, so it never
reaches a commit, and it is deleted with the worktree.

## Known limits

- Orca's command line does not report which model and effort an agent really runs with. The skill passes them in
  the command and cannot check them.
- An agent in Orca does not report back to the session that started it: ask "what is running in Orca?".

## Example

```text
You:    I take ABC-123.
Claude: ABC-123 is free and nothing open touches its files. I propose the worktree abc-123-login-timeout,
        branch feature/abc-123-login-timeout, from main. Go?
You:    Go.
Claude: Started. The agent is working in Orca. It will show you the diff before it commits.
        ABC-130 can run in parallel.
```

Later: "what is running in Orca?", "tell the ABC-123 agent to add a test", "relaunch ABC-123", "ABC-123 is merged,
clean it up". Without a tracker: "open a task in Orca: make the export button work".

## Files

- `SKILL.md`: the rules, taking a task, a task without the tracker, the prompt, following and cleaning up.
- `settings.md`: the values of your project, or the template for them.
- `references/epic-branch-flow.md`: for an epic whose tasks merge into one branch.
