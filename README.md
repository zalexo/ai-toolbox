# AI Toolbox

Mods and skills for AI coding tools, free to use, maintained by [Alexei Yarilovets](https://github.com/zalexo).

[Website](https://www.mind-tech.info/ai-toolbox/) · [MIT license](LICENSE)

## What is here

| Name | For | What it does | Install |
| --- | --- | --- | --- |
| [🕐 Clock](claude-code/mods/clock/) | Claude Code | A mod: local time and the used share of the 5-hour and 7-day usage limits in the status line. | [Two commands](#install-clock) |
| [Orca task flow](claude-code/skills/orca-task-flow/) | Claude Code with Orca | A skill: one Orca worktree, branch and agent chat per task, with every diff shown to you before it is committed. | [Copy a folder](#install-orca-task-flow) |

A **mod** changes Claude Code's own interface, and Claude Code installs it as a plugin. A **skill** is a folder of instructions that Claude Code reads when your request fits it; you install it by copying the folder.

Nothing is published for Codex yet; [its section](codex/) is reserved.

## Install Clock

Clock adds one line under the prompt: the time, then how much of the 5-hour and of the 7-day usage limit is used.

```text
🕐: 14:31  23%  41%
```

Until the first reading of the limits arrives, the line shows only the time. Claude Code draws its own marker, `⚠`, in front of the line; it does not mean a problem.

**You need** a Claude Code build with early-access TypeScript module hooks. Clock was validated and tested with **2.1.358**; older builds such as 2.1.143 do not support this mod format. `claude --version` prints yours.

In a Claude Code session:

```text
/plugin marketplace add zalexo/ai-toolbox
/plugin install clock@ai-toolbox
```

Then reload plugins or start a new session.

To update Clock later, run in a terminal:

```sh
claude plugin marketplace update ai-toolbox
claude plugin update clock@ai-toolbox
```

Then start a new session.

To remove Clock, run `/plugin uninstall clock@ai-toolbox` in a session and start a new one.

The [Clock README](claude-code/mods/clock/README.md) has the display format, loading from a folder, and the tests.

## Install Orca task flow

With this skill you tell Claude Code "open a task in Orca: make the export button work", or "I take ABC-123" for a task from your tracker. It opens a worktree and a branch for the task in [Orca](https://github.com/stablyai/orca), an app that runs coding agents in Git worktrees, and starts an agent there. The agent shows you the diff before it commits anything, and you merge.

**You need** Orca with its `orca` command line (the commands were checked against Orca 1.4.310 and 1.4.322 on macOS), Claude Code, and Git 2.38 or later. For tasks from a tracker you also need the tracker, and a tool or skill with which Claude Code reads and updates it.

In a terminal:

```sh
git clone https://github.com/zalexo/ai-toolbox.git
mkdir -p ~/.claude/skills
cp -R ai-toolbox/claude-code/skills/orca-task-flow ~/.claude/skills/
```

Then:

1. Keep the clones of your project's repositories in one folder, the clones folder, and register each of them in Orca: `orca repo add --path <absolute path of the clone>`.
2. Settings. The commands above install the skill for all your projects, so leave `settings.md` in the installed folder as the template. For each project, copy it to `.claude/orca-task-flow.md` in the project's folder and fill it in there. The project's folder is the one you start Claude Code in for that project: not a clone and not a worktree, for example the clones folder. A task you give in your own words needs no settings of the project: the model and the effort of the template are enough.
3. Start a new Claude Code session in the project's folder and say what to do: "open a task in Orca: ...".

To update the skill, run this in the folder where you cloned `ai-toolbox`:

```sh
git -C ai-toolbox pull
cp -R ai-toolbox/claude-code/skills/orca-task-flow ~/.claude/skills/
```

The copy replaces `settings.md` in the installed folder; the settings in your projects' folders stay.

The [Orca task flow README](claude-code/skills/orca-task-flow/README.md) has installing for one project, two machines, what the skill leaves in a worktree, its known limits, and how to remove it.

## Support

Everything here is free to use under MIT. Donations are optional.

Support this project on [GitHub Sponsors](https://github.com/sponsors/zalexo) with a one-time donation or a monthly sponsorship, or on [Buy Me a Coffee](https://buymeacoffee.com/alexeyarilovets). See [donation details](docs/donations.md).

## Contribute

Suggestions, bug reports, and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before adding a configuration.

## License

[MIT](LICENSE): use, modify, and redistribute these files, including for commercial purposes, while keeping the copyright and license notice. Third-party AI tools retain their own licenses and terms. This is an independent community project.
