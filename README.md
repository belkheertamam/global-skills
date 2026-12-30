# Global Skills

Keep one local library of Markdown instructions for your coding agents. Each project gets a small path file, so you can update a debugging checklist once and use it across repositories.

[Browse the library](#library) · [Try it locally](#quick-start) · [Write a personal skill](#personal-skills)

## Library

| Directory | When to use it | Example |
| --- | --- | --- |
| [`core/`](core/) | Common practices you want an agent to consider by default | [Systematic debugging](core/systematic-debugging/SKILL.md) |
| [`on_demand/`](on_demand/) | Instructions for a particular task or stack | [Python patterns](on_demand/python-patterns/SKILL.md) |
| [`manual/`](manual/) | Only when you explicitly request a skill | Review the instructions and scope first |
| [`user_custom/`](user_custom/) | Your own local versions of these three categories | A team's code review checklist |

The two Bash scripts set up paths. Your agent needs permission to read those paths and instructions for when to use them. Linking a project by itself won't change your editor's behavior.

## Quick start

Use Git and Bash on Linux, macOS, or Windows with WSL or Git Bash. Run all commands in the same shell.

### 1. Clone the library once

```bash
git clone https://github.com/belkheertamam/global-skills.git "$HOME/.global-skills"
export GLOBAL_SKILLS_DIR="$HOME/.global-skills"
```

To keep the variable across sessions, add the `export` line to your shell profile. For Bash, the optional [installer](scripts/install.sh) can add or update it in `~/.bashrc` or `~/.bash_profile`. For Zsh, use `~/.zshrc`.

### 2. Try a disposable project

```bash
demo="$(mktemp -d)"
(
  cd "$demo" || exit 1
  bash "$GLOBAL_SKILLS_DIR/scripts/link-project-to-global-skills.sh" &&
  grep -Fx "GLOBAL_CORE=\"$GLOBAL_SKILLS_DIR/core\"" .global-skills.env &&
  test -d "$GLOBAL_SKILLS_DIR/user_custom/manual" &&
  echo "Link verified"
)
```

Look for `Link verified`. The [linker](scripts/link-project-to-global-skills.sh) writes one file in the demo directory, `.global-skills.env`. It contains absolute paths to the shared library and your personal folders. No skill files are copied into the project.

### 3. Link a real project

From the project root, add `.global-skills.env` to your project's `.gitignore` or local Git exclude file. The paths are specific to your machine. **Running the linker again replaces this file**, so review any existing copy first.

```bash
bash "$GLOBAL_SKILLS_DIR/scripts/link-project-to-global-skills.sh"
```

Give your agent a concrete first task. For example, in a tool that can read local files outside the workspace, try this prompt.

> Read `.global-skills.env` as a list of paths. Open `code-review-checklist/SKILL.md` under `GLOBAL_CORE` and use it to review my current diff. Report findings with file and line references. Leave files unchanged. Tell me if the checklist is inaccessible.

<details>
<summary>Reusable instructions for a project</summary>

> Read the paths in `.global-skills.env`. Consider core guidance by default. Load on-demand guidance when it fits the task. Use manual skills only when I explicitly ask. Respect project rules and ask before making changes outside the task. Tell me which files you actually consulted.

If you want a usage history, ask the agent to follow the [usage documenter](core/skills-usage-documenter/skill.md). It describes how to maintain `skills-usage-document.md` in the project root. Entries depend on what the agent observes and may include inferred usage.

</details>

## Personal skills

Add a Markdown file such as `user_custom/on_demand/release-review/SKILL.md` in the library. New files under `user_custom/` are ignored by Git. Keep a separate backup of anything you rely on.

```markdown
# Release review

Use when reviewing a proposed release.
- Find the change that would be hardest to roll back.
- Name one check that would catch a regression.
- Report missing evidence before recommending a rollout.
```

## Updates

```bash
git -C "$GLOBAL_SKILLS_DIR" pull --ff-only
```

Projects reference the same checkout, so review incoming changes before using updated instructions. Relink if you move the library. Check individual skill folders for attribution and license terms.

<details>
<summary>How the shared checkout fits together</summary>

![Several projects reading instructions from one local library](assets/global-skills-diagram.png)

</details>
