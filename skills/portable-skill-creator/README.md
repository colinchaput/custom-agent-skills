# Portable Skill Creator

Create, improve and test reusable AI-agent skills. This agent-neutral workflow turns a task into a minimal skill package with clear instructions, required resources and practical verification.

## Use

Ask: "Use portable-skill-creator to create a skill for [task], using [example inputs] and producing [expected output]. Save it to [approved location]."

The workflow covers scope, dependency packaging, safety boundaries and testing. It reports completed checks separately from blocked or untested steps.

## Installation and requirements

Follow the [repository installation guide](../../README.md) and include this **whole folder**, not just `SKILL.md`: both files in `references/` are required.

Saving skills requires file access. No scripts, interpreter, external service or particular agent application is required by this package. Native loading depends on the host; agents without skill discovery can use the instructions and references as task context. Cross-agent runtime compatibility is not certified.

See [SKILL.md](SKILL.md) for the procedure, [LICENSE.txt](LICENSE.txt) for the retained Apache-2.0 license and [NOTICE.md](NOTICE.md) for attribution and adaptation details.
