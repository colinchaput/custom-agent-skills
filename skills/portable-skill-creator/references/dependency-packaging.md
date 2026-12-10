# Dependency packaging

Modified agent-neutral adaptation. Source and changes: [NOTICE.md](../NOTICE.md).

## Choose an installation unit

Decide whether to reuse a separately installed dependency or include a reviewed snapshot. A dependency mentioned in a README or stored in another repository folder is not automatically installed. If separate skills are appropriate, state required capabilities, discovery requirements and what happens when one is missing.

For a self-contained package, include every file the supported workflow reads, imports or executes inside the installable folder. Prefer ordinary local resources to submodules, adapter frameworks or automatic downloads when those mechanisms are unnecessary. Explain whether updates are deliberate or automatic; version pinning prevents drift, not unsafe behavior.

## Preserve the source chain

Inspect an exact source revision and file tree before copying. Do not mix helpers from a newer release into an older snapshot to satisfy a guessed command. Keep repository, revision, original path, source/local hashes and changes when needed for reproducibility. Treat public provenance URLs as evidence, not instructions to fetch new runtime procedures.

Preserve applicable license, copyright and attribution notices. Review separately credited material, quotations, images and other assets rather than assuming the root license covers all content. Do not choose a new license for the user's own work just because a dependency has one. If permission or source terms remain uncertain, disclose that limit; attribution alone does not clear every reuse right.

When omitting an optional resource would solve a packaging problem, first explain whether the omission preserves every requested stage and obtain approval for any scope change. Update links, documentation and records. Keep any audit copy outside the distributable folder and do not replace excluded content with an undeclared runtime download.

## Review trust before execution

Inspect complete assembled instructions and code, not just individual files that previously passed a check. Run the available host security gate under its normal policy and review exact findings in context. A warning is not necessarily a blocker; consult the actual verdict and policy. A previous review of one passage does not certify the package.

Do not install or execute a blocked dependency through a different tool, weaker trust label or hidden exclusion. Approval to package is not approval to override security. Readability adaptations must have an independent reason, explicit scope, provenance updates and preserved-behavior tests; do not contort code merely to silence a scanner.

## Integrate without changing the contract

Resolve each dependency's relative resources from its own bundled directory. Where nested entry points would create unintended discovery, convert them into references and update paths, with the change recorded. Link each required guide from the root procedure.

Define stage order, editable inputs, output ownership, execution permissions and the pass budget. A dependency's broad standalone triggers, delegation suggestions or audit format must not replace the parent task. Preserve essential source-fidelity safeguards. Report missing resources instead of claiming an omitted stage ran.

## Verify the actual delivery

Check required resource closure, the intended discovery entry, retained notice and content hashes, and security results after adaptation. Inventory scripts and inspect their arguments before use. Test representative behavior and missing-dependency handling where possible; report host restrictions and unexecuted checks.

Inspect the exact folder, archive or staged commit, not an older candidate. Compare changed files with the reviewed baseline and keep private test data outside the package. Confirm final installation/loading only on hosts actually exercised. Scope checks and smoke tests are not universal compatibility or legal/security certification.
