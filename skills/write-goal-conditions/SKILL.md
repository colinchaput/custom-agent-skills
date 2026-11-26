---
name: write-goal-conditions
description: Write measurable /goal conditions with proof and limits.
version: 0.1.1
author: Hermes
metadata:
  hermes:
    tags: [Goals, Verification, Agents, Automation]
---

# Write Verifiable Goal Conditions

Turn an open-ended request into a bounded acceptance contract a checker can evaluate. This skill drafts and audits conditions; it does not start a loop, configure a scheduler, or guarantee an agent's correctness. No packages, credentials, or scripts are required.

## When to Use

- "Write an objectively good /goal condition."
- "Turn this request into a verifiable goal."
- "Audit my agent's definition of done."
- "Make this loop stop reliably without false success."

## Prerequisites

- Obtain the requested outcome, permitted scope, and available evidence sources.
- Inspect relevant project instructions and existing checks before naming commands.
- Do not require runtime access merely to draft a condition.
- Before executing slash commands, verify the target agent's current official documentation; do not assume `/goal` works identically across products.

## How to Run

Load this skill using the harness's skill mechanism, then supply the request to rewrite. Use the harness's available file-reading and search tools for existing acceptance criteria and check commands. Return a paste-ready condition plus unresolved assumptions; do not execute the underlying task unless requested.

## Quick Reference

- End state: observable result, target, scope, threshold.
- Proof: evidence source, exact check, expected result.
- Constraints: allowed changes, forbidden actions, preserved behavior.
- Stop bound: explicit unit and ceiling; separate from success.
- Verdict: verified success, incomplete at limit, or blocked.

## Procedure

1. **Extract intent before prescribing implementation.** Identify the result the user needs and its boundary. Replace "improve," "production-ready," and "fix everything" with observable requirements. Ask only for missing decisions that materially change acceptance; mark other assumptions explicitly.
2. **Define the success predicate.** State what must be true, for which artifacts or population, and under what conditions. Multiple necessary checks form one conjunctive definition of done: all must hold. A performed action is not proof of its intended effect.
3. **Ground the verifier.** Discover actual test commands, fixtures, reports, or authoritative records using the harness's available file-reading and search tools. Run already-authorized checks using its shell tool when necessary to establish their behavior. Never invent paths, flags, endpoints, thresholds, or baseline results. Leave missing details as clearly marked placeholders.
4. **Specify evidence.** Pair each requirement with a check and its pass criterion. Require evidence from the final artifact or current state, not a worker's claim. Prefer deterministic checks when they measure the requirement; use an independent reviewer or explicit human acceptance for judgment-heavy work.
5. **Protect the contract.** Name scope boundaries and forbidden shortcuts. Prohibit weakening, skipping, or deleting acceptance checks to obtain a pass. Preserve unrelated work and require approval for changes outside the agreed scope. Do not let the worker silently redefine the target.
6. **Separate termination from achievement.** Set an agreed turn, iteration, time, or spend ceiling and define its unit. Stop at verified success or the ceiling, whichever occurs first; reaching the ceiling is incomplete, never successful. Report blockers rather than retrying indefinitely. A prose ceiling is not evidence of a runtime-enforced budget.
7. **Test the wording adversarially.** Imagine a broken artifact, an absent verifier, and a capped run. None may receive a success verdict. Check whether deleting tests, using stale results, or satisfying a proxy metric could pass while the requested outcome remains false; tighten the condition if so.
8. **Deliver the contract below.** Replace every placeholder with grounded details or label the draft incomplete. Confirm material acceptance decisions before execution. Preserve the user's requested scope; do not add a project or launch a loop just to demonstrate the draft.

Paste-ready authoring template (synthesized; placeholders are not executable syntax):

```text
/goal Achieve [observable end state] for [explicit scope].
Done only when [all required predicates] are true.
Verify using [existing checks / independent acceptance process]; pass means
[expected outputs / thresholds]. Report [evidence] for the final state.
Change only [permitted scope]. Preserve [invariants]. Never [forbidden actions],
and do not weaken or skip acceptance checks to obtain a pass.
Stop at verified success or after [agreed bound and unit], whichever comes first.
If capped or blocked, report incomplete, the remaining failed requirements,
and the evidence or access needed to continue. Do not claim success.
```

Illustrative rewrite, not a project-specific command:

- Weak: "Make authentication good and keep going until done."
- Stronger: "For the agreed authentication scenarios, the final implementation passes the existing acceptance checks and preserves unrelated behavior. Provide each check's actual result; do not weaken checks. Stop at the agreed iteration ceiling and report incomplete if any requirement remains unverified."
- Finish the stronger draft by naming the real scenarios, checks, and ceiling; until then it is not launch-ready.

## Pitfalls

- A green build, clean working tree, or empty queue may be a proxy, not the requested result.
- A missing check means unknown, not pass; a test suite may omit the behavior that matters.
- Model agreement is not objective proof. Give reviewers explicit criteria and inspectable evidence.
- Repeated clean runs may help expose flakiness but do not prove absence of defects; choose a justified streak and a separate cap.
- Do not turn a time limit into an alternative success predicate with ambiguous "or" wording.
- Do not copy platform limits or judge-model claims from a blog into runtime instructions without checking official documentation.

## Verification

Apply one acceptance-contract check: can another reviewer determine pass/fail for every requirement using only the specified evidence, while rejecting a broken result, missing evidence, and budget exhaustion? If not, revise the condition or report the missing decision; do not call it objectively verifiable.

Source: Developers Digest, *The Definitive Guide to Loop Engineering in Claude Code and Codex*, especially "The goal-meta-skill," "Warning one: cost," and "Warning two: verification is the entire game": `https://www.developersdigest.tech/blog/loop-engineering-definitive-guide`.
The guide supplies the four-part contract and bounded verification approach. The checklist, template, verdict distinctions, and adversarial wording audit above are practical synthesis, not quotations or claims about an installed runtime.
