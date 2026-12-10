# Evaluating a skill

Modified agent-neutral adaptation. Source and changes: [NOTICE.md](../NOTICE.md).

## Define observable checks first

Choose a small set of realistic cases before inspecting outputs: an ordinary task, a meaningful edge case and a failure or boundary condition. Write what must be true in the actual result, what evidence is required and which operations are authorized. Prefer content checks, real artifact inspection and bounded read-only operations to a filename or generic success claim.

Keep synthetic fixtures labeled and free of private user data. Do not use fabricated API responses as proof of a live integration. Put test prompts, outputs and reports outside the installable skill folder.

## Match the available execution environment

Use tools the host actually exposes. If independent test contexts are available and authorized, give each explicit inputs, resources, output location and restrictions. Do not assume a delegation API, subagent, process-spawning feature or isolated sandbox exists. If fresh contexts are unavailable, test serially and disclose the shared-context limitation.

Check whether inherited skills, previous instructions or automatic loading expose a baseline trial to the candidate. Supplying the candidate's body explicitly tests instruction-following, not automatic selection. Do not edit live prompts, permissions, catalogs or unrelated installations to manufacture a cleaner comparison.

Test only permitted local or read-only actions by default. Tests must not send real messages, publish, change production or credentials, or exceed authorized spending. A separate agent context is not a security boundary. Stop unsafe tests when enforceable restrictions are absent.

## Separate the claims

- Structure: metadata parses and required files exist.
- Instruction-following: the provided procedure produces acceptable results on the test cases.
- Loading: a specific host demonstrably loads the intended installed skill.
- Selection: a specific host chooses it for relevant prompts and avoids it for irrelevant prompts.
- Improvement: comparable evidence supports a change in results, not just a nicer description.

Do not present one category as proof of another. If comparing versions, keep inputs, model, tool access, permissions and limits comparable and disclose differences. A no-skill baseline is optional when clean isolation is feasible, not something to simulate. Small trials establish smoke-test results, not statistical significance or a universal trigger rate.

## Inspect and grade evidence

Read produced files and relevant tool results yourself. For each criterion record pass, fail or unverified, with a concrete artifact or observation. An executor's success report alone cannot establish correctness. A successful write needs exact-target readback; an archive needs content inspection, not just an existing filename.

Separate a blocked operation from a measured failure and keep both in the report. A schema pass does not prove semantic correctness, a security scan does not guarantee safety, and a style diagnostic does not prove authorship or meaning. Review content and safeguards separately.

For subjective comparisons, a fresh reviewer may inspect anonymized outputs when available and authorized; allow ties and keep the rubric visible. Do not invent agreement, scores, timing or token measurements. Record actual conditions and measurement sources, otherwise mark them unavailable.

## Bound iteration and report limits

Default to one evaluation round and one targeted corrective round; ask before substantially more work or cost. Fix demonstrated defects and rerun affected checks while preserving regression coverage. Stop when the scoped criteria pass, or report remaining blockers rather than repeatedly tuning to a tiny fixture set.

Report case coverage, actual execution versus model assessment, unavailable checks, host/version identity when known and whether the candidate was explicitly supplied. Distinguish instruction review from tests that genuinely created or loaded artifacts. Do not claim an untested host is supported merely because its documentation accepts the file format.
