# Custom agent skills

Reusable agent skills maintained by Colin Chaput. Each skill lives in `skills/<name>/SKILL.md`, with Markdown instructions and YAML frontmatter containing `name` and `description`. Any future supporting files belong alongside that skill.

## Included skill

**write-goal-conditions** turns an open-ended request into verifiable acceptance criteria, evidence requirements, scope boundaries, and explicit stopping limits. It drafts the contract; it does not execute the task or install a goal loop.

## Install in GitHub Copilot CLI

Clone this repository, then copy the skill into Copilot's personal skills directory (Linux/macOS shell):

```sh
git clone https://github.com/colinchaput/custom-agent-skills.git
mkdir -p ~/.copilot/skills
# Stop rather than overwrite an existing installation.
if [ -e ~/.copilot/skills/write-goal-conditions ]; then
  printf '%s\n' 'Skill already exists; review it before replacing.'
else
  cp -R custom-agent-skills/skills/write-goal-conditions ~/.copilot/skills/
fi
```

For a project-only installation, place the `write-goal-conditions` directory inside that project's `.github/skills/` instead.

Inside Copilot CLI:

```text
/skills reload
/skills info write-goal-conditions
```

Then ask:

```text
Use /write-goal-conditions to turn this request into verifiable acceptance criteria: [your request]
```

An installed copy does not update when this repository changes. Pull updates, review the diff, then replace your installed copy deliberately.

Official installation and invocation documentation: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills

## Other harnesses

Install the skill folder using the target harness's supported skill mechanism. The skill uses generic file-reading, search, and shell terminology rather than Hermes-specific tool names. Its `/goal` example is illustrative text, not a portable executable command or a runtime-enforced budget.

## Provenance

This is a portability adaptation of the `write-goal-conditions` skill authored as Hermes in Colin's Hermes installation. Only its version and harness-specific tool references were changed; the original goal-writing procedure, examples, safeguards, and source attribution were retained. The local Hermes installation was not modified.

The skill credits Developers Digest, *The Definitive Guide to Loop Engineering in Claude Code and Codex*: https://www.developersdigest.tech/blog/loop-engineering-definitive-guide

The checklist and template are synthesis, not verbatim reproductions of the article. Attribution does not itself grant rights to reproduce the original article. No repository-wide license has been selected.

## Verification limits

The initial publication checks the skill's required naming/frontmatter and confirms that the portability substitutions are reversible to the original. Copilot CLI execution has not been tested on the publishing VPS. After installing, verify discovery with `/skills info` and try a representative drafting request.
