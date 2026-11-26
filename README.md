# Custom agent skills

A collection of reusable skills for AI agents and coding harnesses, maintained by Colin Chaput. Install individual skills into the agents you use; you do not need to install the entire collection.

## Browse the collection

Browse [skills/](skills/). Each skill has its own instructions, usage documentation, sources, and compatibility notes. Start with its `README.md`, then review `SKILL.md` and any bundled scripts before installing.

## Repository layout

```text
skills/
  <skill-name>/
    SKILL.md           # Agent instructions and skill metadata
    README.md          # Human-facing usage and compatibility notes
    references/        # Optional supporting material
    scripts/           # Optional executable tools
    assets/            # Optional templates or other resources
```

`SKILL.md` contains Markdown instructions with YAML frontmatter, including `name` and `description`. Keep each skill's supporting files together when installing it.

## Install a skill

1. Clone this repository:

   ```sh
   git clone https://github.com/colinchaput/custom-agent-skills.git
   cd custom-agent-skills
   ```

2. Choose a directory under `skills/` and read its documentation. Check required tools, dependencies, permissions, and harness-specific limitations.
3. Find your harness's supported skill directory or native skill installer in its official documentation. Choose a personal installation for use across projects, or a project installation for one repository.
4. Copy the **whole skill directory**, not just `SKILL.md`, into that location. Do not overwrite an existing skill without reviewing the differences.
5. Reload or restart the agent as required, confirm the skill is discovered, and try a small representative request.

A GitHub URL is a distribution source, not an installation: unless the harness supports remote skill installation explicitly, pointing an agent at this repository does not persistently register its skills.

### GitHub Copilot CLI example

Copilot CLI supports personal skills under `~/.copilot/skills/` and project skills under `.github/skills/`. From the root of this cloned repository, the following Linux/macOS shell example installs one personal skill:

```sh
# Replace <skill-name> with a directory name under skills/.
skill='<skill-name>'
source="skills/$skill"
target="$HOME/.copilot/skills/$skill"

if [ ! -f "$source/SKILL.md" ]; then
  printf '%s\n' 'Choose a skill directory containing SKILL.md.'
elif [ -e "$target" ] || [ -L "$target" ]; then
  printf '%s\n' 'Skill already exists; review it before replacing.'
else
  mkdir -p "$HOME/.copilot/skills" && cp -R "$source" "$target"
fi
```

In Copilot CLI, run `/skills reload`, then `/skills info <skill-name>` using the name declared in the skill's frontmatter. Invoke the skill by name or ask for a task matching its description.

See [GitHub's official skill documentation](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) for supported locations and invocation details.

### Other agents and harnesses

Use the target harness's documented skill mechanism. Do not assume its directories, reload commands, tool names, or slash commands match Copilot CLI or another agent.

For a harness without native skill support, you can supply a skill's instructions as task context and make its supporting files accessible. This is a manual fallback, not equivalent to native discovery, automatic activation, or installation. Check each skill's compatibility notes before using it this way.

## Updates and removal

Installed copies do not automatically track this repository. Run `git pull --ff-only` in your clone, review the changes, and deliberately replace only the installed skills you want to update. Preserve any local customizations first.

To remove a skill, use the harness's removal mechanism or remove only the installed skill directory, then reload or restart the agent and verify it is no longer discovered.

## Compatibility and safety

- A shared file format does not guarantee identical behavior across agents. Tools, permissions, model behavior, and runtime features differ.
- Skills can contain executable scripts or instructions that affect files and external services. Review them and grant only the access needed.
- Keep secrets out of skill files and repository commits.
- Example commands and prose limits do not establish runtime-enforced controls.
- Consult individual skill documentation for sources, licensing, and actual verification coverage. No repository-wide license has been selected.
