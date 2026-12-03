# Minus the Details

Read a complete article, post, document or set of defined sources and return an overview of roughly 100 words in one paragraph. Preserve the main point, the author's stance and the caveat most likely to change the reader's interpretation, without adding the assistant's opinions.

The agent-facing procedure is in [SKILL.md](SKILL.md). For general installation and updates, see the [repository guide](../../README.md).

## Installation

Follow the repository installation guide using `minus-the-details` as the skill name. Copy this **whole directory**, including `references/`, `LICENSES/` and the dependency manifest, into your harness's supported skill location. Installing only `SKILL.md` omits required resources.

The host needs tools to read the supplied sources and bundled local files. Node is optional for the included mechanical writing checks. The skill does not install packages, grant access or bypass host security controls.

## Usage

Ask the agent:

```text
Use minus-the-details to summarize this article: [article URL or pasted text]
```

Several supplied sources become one coherent paragraph, with meaningful disagreements attributed. Short sources get shorter summaries. An explicit request for a different length or format overrides the default.

A bare topic is not enough: provide source text or a specific URL. If a source cannot be read completely, the skill asks for the missing text or permission to summarize the accessible excerpt rather than pretending to have read it all.

### Expected result

A single paragraph that leads with the source's main point, includes only the context needed to understand it, and preserves essential attribution and uncertainty. A compact source reference and any material coverage or verification limitation may accompany it. Summarization is not independent fact-checking.

## Bundled writing passes

Every digest applies these local resources in order:

1. Writing Clearly and Concisely, including its composition principles.
2. Avoid AI Writing, including its full pattern catalog and applicable bundled checks.

These are reviewed, frozen snapshots, not separate installations or live runtime downloads. Their upstream revisions, original paths, hashes and adaptations are recorded in [DEPENDENCIES.json](DEPENDENCIES.json). Updates require deliberate review; upstream fixes do not arrive automatically. The optional Wikipedia research appendix and linked image are excluded; both required writing stages remain.

The bundle is a selected resource set, not either upstream's complete development checkout. Vendor examples may mention omitted tests or tooling; they do not authorize fetching or installing those resources.

## Compatibility

The workflow uses source reading, local file access and optional Node checks available through the host. Skill discovery, permissions and tool interfaces vary across harnesses. An illustrative invocation does not establish support for a particular slash command.

The output contract belongs to this skill: the bundled guides edit the generated digest internally rather than returning separate audit reports. Host controls may block a mechanical check; any unavailable required check must be disclosed, not treated as a pass.

## Provenance and license

The original digest workflow and integration documentation are licensed under [MIT](LICENSE). Bundled material retains its own source-specific notices and terms; the root license does not replace them. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), [LICENSES/README.md](LICENSES/README.md) and the clarity resource's [attribution record](references/vendor/writing-clearly-and-concisely/ATTRIBUTION.md).

The composition material derives from the historical Elements of Style through the credited upstream sources. Edition and jurisdictional evidence limits are documented in the attribution records; no worldwide rights clearance is claimed. No repository-wide license is selected by adding this skill.

## Verification limits

Hermes installation and explicit skill loading were tested. A full-article smoke test exercised both writing stages; the final example was shortened to one paragraph of 90 words. Bundled quote normalization and preservation/residual checks ran successfully. A separate full detector diagnostic was blocked by host policy; no standalone detector score is claimed. Semantic fidelity was reviewed by the model, not independently fact-checked.

The bundled JavaScript passed syntax checks, and a two-line Unicode-escape readability adaptation passed isolated regex-equivalence checks. These are scoped checks, not a security guarantee, authorship verdict, automatic-selection benchmark or exhaustive reliability test. Other harnesses, including Copilot CLI, have not been runtime-tested for this skill.

After installing, confirm discovery and try a representative request. Check that the agent reads the whole source, keeps the necessary caveat, uses both writing guides and reports missing access or required checks.
