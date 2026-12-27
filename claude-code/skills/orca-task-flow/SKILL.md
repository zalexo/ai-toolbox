---
name: orca-task-flow
description: Give a task to an agent in Orca and see it through - one worktree, one branch and one agent chat per task, the diff shown to the owner before any commit, and, for an epic, one integration chat that takes the epic branch to the default branch. The task comes from the tracker or from the user's own words. Use when the user says "I take <task>", "start <task> in Orca", "open a task in Orca", "run this in Orca", "new chat in Orca", "create a worktree in Orca for <task>", "what can I take in parallel", "what is going on in Orca", "tell the agent in Orca ...", "close the task in Orca", or asks to follow, relaunch, integrate or clean up tasks that were opened this way. Not for a quick edit that needs no branch, not for a task the user wants in a new session of Claude Code itself, and not for work whose results several agents must bring back into this conversation.
---

# Orca task flow

Each task is built in a Git worktree of its own, made by Orca, by an agent that runs there as a chat. The session the
user talks to prepares the task, launches the agent and later integrates the result; it does not build the task.

## Before anything else

**Settings.** The values of the project are written below as `<...>`. Read them from the first of these that exists:

1. `.claude/orca-task-flow.md` in the folder this session was started in: the project's own settings;
2. [settings.md](settings.md) next to this file.

If the skill is installed for all projects and this project has no settings of its own, offer to create
`.claude/orca-task-flow.md` from `settings.md`. If a value you need is still a placeholder, ask the user for it and
offer to write it down. Never guess it.

The session belongs in a folder of the project on this machine that is neither a main clone nor a worktree, such as
the folder above the clones. If it was started in a clone or a worktree, do not create the settings there: ask the user
where they are. A task that is not in the tracker needs no settings of the project: see its section below.

**Orca.** The command is `orca`, or the value of `ORCA_CLI_COMMAND` when that is set. If `orca status --json` does
not show `result.runtime.state` as `ready`, start Orca with `orca open`. For a flag you are not sure of, read
`orca <command> --help`; do not guess flags.

**Machine.** The settings list the machines that hold clones of the project; a row whose machine is still a
placeholder is not one. If you need the clones folder of a row and it is missing, ask for it. A task goes to the
first machine, unless the user names another for it ("locally", "on <machine>"); `<clones folder>` below is the
folder of that row. Say in your answer on which machine the task was opened. A task stays on the machine where its
worktree is, so look on every machine of the settings when you check for an open worktree or follow the tasks, and
say which machines you looked on. If a machine does not answer, say which one: for "what is running", report the
others; before you take a task, ask whether to go on without that check. If a task the user speaks of is on none of
them, ask where it was opened.

On a machine other than `local`, the clones, the worktrees and the agents are on that machine. Add
`--environment <machine>` to every `orca` command, the status check included, and run every `git` and `gh` command
of this skill on that machine, as one quoted string, so that its own quotes arrive:
`ssh <SSH name> "git -C <path> ..."`. The prompt is written on this machine and then copied into the worktree
there. If Orca's runtime there is not ready, tell the user; do not try to start it. The paired runtime keeps its own
list of projects and its own agent sign-in: a project that was added in the Orca app on that machine can be missing
from `orca repo list --environment <machine>`. Tell the user, and on their yes add it from here:
`orca repo add --environment <machine> --path <clone there>`.

## Rules

1. **Never work in a main clone.** It only holds the Git data. Do not switch its branch and do not edit files there.
2. **Create worktrees with Orca**, never with `git worktree add`, or Orca does not track them.
3. **Ask for the name first.** Propose the worktree name, with the branch and base that follow from it, and create it
   only with the name the user gives or confirms.
4. **Always pass the model, the effort and the surface** in the command. Without them the agent takes the machine's
   defaults, which may differ. The one exception is a model that takes no effort.
5. **Nothing is committed before the user has seen the diff.** No commit, push or pull request until they say so. This
   goes into every agent's prompt.
6. **The user merges.** Never merge a pull request and never turn on auto-merge.
7. **Do not bypass a blocker.** If the task waits for another one, say which and offer a task that is free.

## What can be taken

A task is free when the tracker gives it the "free to start" status of the settings, nothing that blocks it is still
open, and no open worktree belongs to it. Two free tasks can run in parallel when they do not change the same files.
`orca worktree ps` lists the open worktrees of every project on one machine: read the rows of this project's
repositories, on each machine of the settings.

## Take a task

1. **Check that it can start.** Read it in the tracker: its status, what blocks it, its repository. If it already has
   a worktree, do not make a second: go to "Follow, relaunch, clean up". If an open task changes the same files, the
   two do not run together unless the user accepts it; if they do, name the shared files in both prompts.
2. **Agree on the name.** `<key in lower case>-<two to four word slug>`, for example `abc-123-login-timeout`. The
   branch is `<branch prefix>/<that name>`. The base is the epic branch when the task belongs to an epic, otherwise the
   default branch. Then check that the branch is free:

   ```bash
   git -C <clones folder>/<repo> fetch --prune origin
   git -C <clones folder>/<repo> branch --all --list '*<branch prefix>/<name>'
   ```

   If this prints a branch, the name is taken: tell the user and agree on another name. Orca does not refuse a taken
   name. It reuses a branch that exists, or quietly adds `-2` to the folder and the branch.

3. **Update the tracker** as the settings say for a taken task. Set the status if they give one. Fill the other fields
   only when they are empty, and report a field that already holds something else.
4. **Write the prompt to a file** in a temporary folder, named after the worktree, `<name>.md`: the worktree does
   not exist yet. Step 7 moves the file into it. See "The prompt" below.
5. **Create the worktree and start the agent in one command:**

   ```bash
   orca worktree create --repo name:<repo> --name <name> --branch <branch prefix>/<name> \
     --base-branch origin/<base> --comment "<KEY> <task URL>" --no-parent \
     --agent claude --model <model> --effort <effort> --surface chat \
     --prompt "$(cat <prompt file>)" --json
   ```

   Add `--activate` to show the new worktree in the Orca app; with several tasks, on the last one only.

   If the user names another agent, a model or an effort, pass what they name and do not ask again.
   `orca agent installed` lists the agents Orca can start; `orca agent models --agent <agent> --json` lists the
   models of one, with the efforts of each, and marks the default. For another agent with no model named, take its
   default model. With no effort named, take the effort of the settings if the model lists it or is not in the
   list; if the model lists other efforts only, ask. Leave `--effort` out only for a model that lists no efforts.

6. **Check the answer**, not only `ok: true`:

   - `result.launch.outcome.kind` is `structured`: the agent runs as a chat. If it is `terminal`, the chat did not
     open; `result.launch.receipt.detail` says why. Tell the user.
   - `result.launch.prompt.outcome` is `journaled`: the prompt reached the chat. If it is anything else, read the chat
     (see "Follow") before you say that the agent is working.
   - `result.worktree.branch` is `refs/heads/<branch prefix>/<name>` and `result.worktree.baseRef` is
     `refs/remotes/origin/<base>`. A branch that ends in `-2` means the name was taken after all: stop and tell the
     user.
   - Keep `result.worktree.path`, the folder Orca made for the worktree (it is not in the clones folder), and
     `result.launch.outcome.sessionId`, the agent's id.
   - After a few seconds, read the chat: `orca agent read orca_session_id:<agent id>`. An `[error]` line, such as an
     agent that is not signed in on that machine, means that the task never started, although Orca lists the agent
     as `done`. Tell the user.
   - The answer does not name the model and the effort the agent runs with. Tell the user what you passed, not
     that it was checked.

   If the answer is an error that carries an `operationId`, repeat the same command from the same folder with
   `--retry-launch <operationId>` added. If the answer is lost and you have no id, look at
   `orca worktree list --repo name:<repo>` and `orca agent list` first. Never run the command a second time blind: it
   makes a second worktree and a second agent.

7. **Keep the task's notes in the worktree**, in a folder that Git ignores. Do this whenever the worktree was
   created, also when step 6 found a problem, and report after it:

   ```bash
   mkdir -p <worktree path>/.orca-task-flow
   printf '*\n' > <worktree path>/.orca-task-flow/.gitignore
   mv <prompt file> <worktree path>/.orca-task-flow/prompt.md
   ```

   Write `task.md` next to the prompt: the task, the machine, the branch and the base, and a table with one row for
   each launch: when, the agent, the model, the effort, the agent id if there is one, and the prompt's file. This
   `.gitignore` hides the whole folder from Git, itself included: nothing in it reaches a commit, and it goes with
   the worktree at cleanup. `git -C <worktree path> status --short .orca-task-flow` must print nothing. On another
   machine, do the same over ssh, and copy the prompt with
   `ssh <SSH name> "cat > <worktree path>/.orca-task-flow/prompt.md" < <prompt file>`.

8. **Tell the user** the worktree, the branch, the base, what the agent will ask them for, and what else can run in
   parallel.

## A task that is not in the tracker

The user gives the task in their own words: "open a task in Orca: ...". "Take a task" holds, with these differences:

- **No tracker.** Nothing is read or updated there. If the task is not in the conversation, ask what to do.
- **Settings.** Only the model and the effort are needed, and the template has them: do not offer to create settings
  for the project. If the project has settings, its machines hold too. Leave out what is still a placeholder:
  without a branch prefix, drop `--branch`, and Orca names the branch `<its own prefix>/<name>`; without an owner,
  the prompt says "the user".
- **Machine.** With no machine named, the first machine of the project's settings, or this machine when the project
  has no settings. With a machine named, that one; if it is another machine that the settings do not have, ask for
  its SSH name.
- **Repository.** The one the user names, or the one this session is in.
- **On this machine,** look for a named one in `orca repo list --json`; if it is not there, ask for its folder. Orca
  needs the main clone, and this prints it from any worktree:
  `git -C <folder> worktree list --porcelain | sed -n '1s/^worktree //p'`. If the folder is not a Git repository,
  say so and stop. If Orca does not know the main clone yet, add it: `orca repo add --path <main clone>`. Write
  `--repo path:<main clone>` in the `orca` commands and `git -C <main clone>` in the `git` commands.
- **On another machine,** find the repository by its name in `orca repo list --environment <machine> --json`:
  `<main clone>` is the path given there, and the `git` commands of this section run on that machine. If this
  machine has a clone of the same repository, also run the checks of "Base" in it, here and not over ssh: work that
  is not pushed from here does not reach the other machine, so tell the user and ask before you create the worktree.
- **Already open?** `orca worktree list --repo path:<main clone> --limit 1000 --json` shows each worktree's
  `displayName`, `comment` and `branch`. Ask each machine of the settings, with the `<main clone>` of that machine.
  If one of them is this task, do not make a second: go to "Follow, relaunch, clean up". If you are not sure, ask.
- **Name.** A slug of two to four words; the comment says the task in a few words. Without a branch prefix, check the
  name with `--list '*<name>'`, and in the answer of the create expect a branch that ends in `/<name>`.
- **Base.** The default branch on the remote: `git -C <main clone> ls-remote --symref origin HEAD` names it. Work
  that was not pushed is then not in the new worktree, so look first:

  ```bash
  git -C <main clone> fetch origin
  git -C <main clone> status --short
  git -C <main clone> branch --show-current
  git -C <main clone> rev-list --left-right --count origin/<default branch>...<default branch>
  ```

  A second number above zero means commits that were not pushed; files in the status are not committed. If the task
  builds on them, or on another branch, ask the user before you create the worktree.
  `--base-branch <default branch>` starts from the local branch; changes that are not committed cannot be taken
  along. If the repository has no `origin`, skip these commands and leave out `--base-branch`: Orca starts from the
  local default branch. `result.worktree.baseRef` names what the worktree really started from: if that is not what
  was chosen, tell the user.
- **Prompt.** The task in the user's words, and from the conversation only what the agent cannot do without. Do not
  add work that the user did not ask for.
- **Tell the user** also what is not in the new worktree: work that is not committed or not pushed, other branches,
  and files that Git ignores, such as `.env`.

## The prompt

The agent sees only its prompt and the repository. Give it:

- first, the command or skill the settings name for an agent's start, if there is one;
- the task's key and link, and the base branch of its pull request;
- what was already found, with the file and the function or heading, and whether it was run or only read;
- what is out of scope, and the files another agent is changing;
- the checks that prove it is done, with the test command from the settings, and the review bot of the settings with
  how to start it once the pull request is open;
- when to stop and ask: the sources disagree, or the fix grows beyond the task;
- for a task of an epic: what a task agent does not do, from the table in
  [references/epic-branch-flow.md](references/epic-branch-flow.md), and its "When the code contradicts the plan";
- the language for its answers: the one of the settings, or without it the language the user writes in;
- always: "Show <owner> the diff before any commit. Do not commit, push or open a pull request until they say so.
  Never merge."

The command reads the prompt from its file, so quotes and apostrophes in it are safe. Never put a password, a token or
customer data in a prompt.

## Follow, relaunch, clean up

`<worktree path>` below is the folder of the task's worktree. `orca worktree list --repo name:<repo>` prints it next to
the branch. The task's notes are in `<worktree path>/.orca-task-flow`: `task.md` has a row for each launch, with the
agent id and the prompt's file, and `<prompt file>` below is the file of the agent concerned, `prompt.md` for the
first launch. Before you write into the notes, make the folder and its `.gitignore` as in step 7 of "Take a task" if
they are missing. If `task.md` has no row for an agent, ask the user for what you need of it. On another machine,
read and write these files over ssh: in the commands below, `$(cat <prompt file>)` becomes
`$(ssh <SSH name> "cat <prompt file>")`.

- **Follow.** `orca worktree ps` shows each worktree with its agent, `working` or `idle`, and what it was last asked and
  last said. `orca agent list --worktree path:<worktree path>` gives the state of its agents: `working`, `blocked`,
  `waiting` or `done`. `blocked` and `waiting` both mean that the agent needs a person.
  `orca agent read orca_session_id:<agent id>` prints its last messages; in a later session, take the id from
  the newest row of `task.md`; if `orca agent list` shows several chats of the task and it is not clear which one
  is meant, ask. If the notes are not there, `orca agent list --json` gives the id as `orcaSessionId`, and if several
  agents fit, ask which. An Orca agent does
  not report back to the session that started it, so look when the user asks. An agent's "done" is its own report:
  read the diff in the worktree before you pass it on. `orca worktree activate --worktree path:<worktree path>`
  shows the worktree in the Orca app.
- **Pass a message to the agent** when the user asks. Write it to a file and send it:

  ```bash
  orca agent send orca_session_id:<agent id> "$(cat <message file>)" --json
  ```

  `status: accepted` means that the chat took the message, not that the agent answered; a busy agent takes it after
  its current turn. Send the user's words, not decisions of your own. If the agent waits for the user's permission or
  answer, tell the user; do not answer for them. Only when the user wants the answer here, wait for it in the
  background with `orca agent wait <result.receipt.requestId of the send> --timeout 600 --json` and read the chat;
  `timed_out` means that the agent is still working. An agent that runs in a terminal refuses `agent send`: the
  user writes to it in Orca.
- **The agent stopped on a model error that has nothing to do with the task**, such as a false safety block: relaunch
  it in the same worktree on the fallback model with the same prompt. First append one line to the prompt file: the
  worktree may already hold changes of the agent before it. If the prompt file is gone, write it again from the task
  and from what the agent was asked; never launch with an empty prompt. If the agent stops twice, tell the user
  instead of trying a third time.

  ```bash
  orca agent launch --agent claude --worktree path:<worktree path> --model <fallback model> --effort <effort> \
    --surface chat --prompt "$(cat <prompt file>)" --json
  ```

  Check `result.outcome.kind` and `result.prompt.outcome` and read the chat, as after a create, and add a row for
  the new agent to `task.md`. The effort is the one of the agent's row in `task.md`; if the fallback model does not
  list it, ask. A task that runs with another agent is relaunched with that agent, on the model of its row: the
  fallback model belongs to the agent of the settings. A lost answer is handled the same way:
  `--retry-launch <operationId>`, or look at `orca agent list` first; never launch a second time blind.

  The same command starts one more chat in the worktree when the user asks for it, with the prompt
  the user wants and with the agent, the model and the effort they name, chosen as in step 5 of "Take a task";
  without a name, those of the settings. Write that prompt to a new file in the notes, such as `prompt-2.md`,
  never over `prompt.md`.

- **After the merge**, clean up. First make sure that the pull request really is merged, by asking the Git host (for
  example `gh pr view --json state`, run in the worktree). Do not conclude it from `git branch --merged`: a branch
  with no commits looks merged. Then fetch, so that Orca sees the merge, and look at the agents:

  ```bash
  git -C <worktree path> fetch origin
  orca agent list --worktree path:<worktree path>
  ```

  If an agent there is `working`, `blocked` or `waiting`, ask the user before you go on. Then remove the worktree:

  ```bash
  orca worktree rm --worktree path:<worktree path> --delete-branch --json
  ```

  Orca refuses while uncommitted or untracked files are there: the answer is `ok: false` and names the files. Do not
  add `--force` without the user's yes: it discards them. Files that Git ignores, such as `.env`, go with the worktree
  without a question. Orca deletes the local branch only when it can prove that it
  is merged: `result.branchDeleteOutcome` says what happened. If the branch stayed, tell the user. The branch on the
  remote is not touched. The task's notes go with the worktree.
- **A task without a merged pull request**, dropped or never meant to have one, is closed only when the user asks.
  Look at what would go:

  ```bash
  git -C <worktree path> fetch origin
  git -C <worktree path> log --oneline origin/<base>..HEAD
  orca agent list --worktree path:<worktree path>
  ```

  Without an `origin`, compare with the local base: `<base>..HEAD`.

  Tell the user which commits are not merged and whether an agent still works, and ask. Then remove the worktree
  with the same command. Orca keeps a branch that holds commits which are not merged
  (`result.branchDeleteOutcome: preserved`): say that the branch stayed.

## Epics

When several tasks merge into one long-lived epic branch, read
[references/epic-branch-flow.md](references/epic-branch-flow.md) too.
