# Provenance and changes

This package is a modified, agent-neutral adaptation of the existing `skill-creator` procedure and its dependency-packaging and evaluation references supplied for this task. The source's Apache License 2.0 is retained unchanged in `LICENSE.txt`. The supplied license file contains no filled-in copyright-owner notice; none is invented here.

Adaptation changes:

- Replaced application-specific persistence tools, profile directories, command names and registration assumptions with capability discovery and verified host documentation.
- Made independent test contexts optional, with an explicit serial fallback and no assumed delegation or isolation API.
- Removed legacy generators, mandatory interpreter/validator assumptions and application-specific UI metadata.
- Preserved task scoping, reversible changes, complete local resource packaging, source attribution, security gates, evidence grading and exact-target readback.
- Separated native installation, manual context use, instruction-following, actual host loading and measured selection claims.
- Added an agent-neutral human-facing README and limited the package to directly used text resources.

The source evaluation procedure credits Anthropic's `skills/skill-creator` and its grading/comparison design in `https://github.com/anthropics/skills`. That design attribution is preserved here. The evaluation text is independently phrased; no prompts, scripts, templates or application code from that repository are bundled.

The common-format reference is `https://agentskills.io/specification`. External links are provenance and specification references, not runtime instruction downloads. Product names in source attribution do not imply a runtime dependency, affiliation or endorsement.
