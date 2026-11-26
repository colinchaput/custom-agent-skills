# Write verifiable goal conditions

Turn an open-ended request into verifiable acceptance criteria, evidence requirements, scope boundaries, and explicit stopping limits. This skill drafts or audits the acceptance contract; it does not execute the underlying task, configure a scheduler, or install a goal loop.

The agent-facing procedure is in [SKILL.md](SKILL.md). For general installation and update instructions, see the [repository guide](../../README.md).

## Installation

Follow the repository installation guide using `write-goal-conditions` as the skill name. Copy this whole directory into your harness's supported skills location. No bundled scripts, packages, or credentials are required for drafting; inspecting a project's existing checks may require access to that project.

## Usage

Ask the agent:

```text
Use write-goal-conditions to turn this request into verifiable acceptance criteria: [your request]
```

Provide the desired outcome, permitted scope, available evidence sources, and any agreed iteration, time, or spending ceiling. The skill should identify material missing decisions instead of inventing requirements or verification commands.

### GitHub Copilot CLI

After installation:

```text
/skills reload
/skills info write-goal-conditions
```

Then invoke it:

```text
Use /write-goal-conditions to turn this request into verifiable acceptance criteria: [your request]
```

### Expected result

A paste-ready acceptance contract covering:

- The observable end state and explicit scope.
- Required checks, pass criteria, and evidence from the final artifact.
- Allowed changes, preserved behavior, and forbidden shortcuts.
- A stopping ceiling separate from success.
- A distinction between verified success, incomplete work, and blockers.

Unresolved assumptions and missing verification details should be identified. Drafting this contract does not authorize the agent to perform the underlying task.

## Compatibility

This version uses generic file-reading, search, and shell terminology rather than Hermes-specific tool names. Harnesses still differ in available tools and skill discovery.

The `/goal` template in `SKILL.md` is illustrative text, not a portable executable command. Verify the target agent's official command documentation before using it as a command. A written stopping ceiling is not evidence of a runtime-enforced budget.

## Provenance

This is a portability adaptation of the `write-goal-conditions` skill authored as Hermes in Colin's Hermes installation. The initial adaptation changed only the version and harness-specific tool references; it retained the original procedure, examples, safeguards, and source attribution. The local Hermes installation was not modified.

The skill credits Developers Digest, *The Definitive Guide to Loop Engineering in Claude Code and Codex*, especially “The goal-meta-skill,” “Warning one: cost,” and “Warning two: verification is the entire game”:

https://www.developersdigest.tech/blog/loop-engineering-definitive-guide

The checklist, template, verdict distinctions, and adversarial wording audit are practical synthesis, not verbatim reproductions of the article or claims about an installed runtime. Attribution does not itself grant rights to reproduce the original article. No repository-wide license has been selected.

## Verification limits

The initial publication checked the skill's required naming/frontmatter and confirmed that the portability substitutions were reversible to the original. Copilot CLI execution has not been tested on the publishing VPS.

After installing, verify discovery and try a representative drafting request. Check that the output rejects success for a broken result, missing evidence, or budget exhaustion, and that it does not execute the underlying task without authorization.
