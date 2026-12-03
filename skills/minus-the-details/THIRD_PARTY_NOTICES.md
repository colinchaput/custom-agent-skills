# Third-party notices

Colin's original Minus the Details workflow and integration documentation are licensed under the root MIT `LICENSE`. That grant does not replace the source-specific notices below. This is not a declaration that every bundled historical text or credited adaptation originated under MIT.

## Writing Clearly and Concisely

Source: `https://github.com/softaworks/agent-toolkit/tree/3027f20f3181758385a1bb8c022d4041dfb4de84/skills/writing-clearly-and-concisely`.

Retained modern-contribution notices:

- MIT, Copyright (c) 2026 Leonardo Flores: `references/vendor/writing-clearly-and-concisely/LICENSE`.
- MIT, Copyright (c) 2025 Josh Thomas: `LICENSES/MIT-joshuadavidthomas-agent-skills.txt`.

Upstream credits `joshuadavidthomas/agent-skills` and `obra/the-elements-of-style`. The underlying historical work is by William Strunk Jr.; upstream identifies the 1918 Elements of Style and Project Gutenberg eBook #37134 as a digitized source. Official indexed evidence labels the eBook public domain in the USA. Modern contributions retain supplied notices; no worldwide public-domain status or exact digital edition is certified.

File-level source credits, evidence limits and adaptations are in `references/vendor/writing-clearly-and-concisely/ATTRIBUTION.md`. No obra MIT notice is invented where none was found.

The optional Wikipedia-derived research appendix and its linked screenshot are **excluded from this distribution**. Neither is a runtime dependency, and neither required writing pass is removed. The manifest records this exclusion rather than asserting unresolved quotation/image rights were cleared.

## Avoid AI Writing

Source: `https://github.com/conorbronsdon/avoid-ai-writing/tree/f9f626b74b64654788abed23823fb87b6980867d`, version 3.38.0.

Retained direct notice: MIT, Copyright (c) 2026 Conor Bronsdon. Original `LICENSE` and `NOTICE.md` remain under `references/vendor/avoid-ai-writing/`.

Full license copies are also retained for sources explicitly credited by that package:

- Siqi Chen, `blader/humanizer`: MIT.
- Timur Isachenko, `isatimur/de-slop`: MIT.
- Brandon Wise, `brandonwise/humanizer`: MIT.
- Contributors, `welttowelt/stop-slop-refined`: MIT.
- Adam Boudjemaa, `Aboudjem/humanizer-skill`: MIT.
- Simon Willison's LLM cliché highlighter in `simonw/tools`: Apache-2.0 source license retained.

See `LICENSES/README.md` and `DEPENDENCIES.json` for license paths, exact evidence commits, relationships and file hashes. Evidence snapshots are not asserted to be the historical revisions incorporated by upstream. Original in-file credits are preserved, and no additional implementations were copied merely to retain notices.

## Local integration changes

- Entry points renamed `guide.md`; local reference paths and bundled-use documentation adapted.
- Optional Wikipedia research appendix and linked image omitted from the package, with reader references updated to the included AI-writing guide.
- Two zero-width detector definitions use readable Unicode escapes, preserving their ranges and flags. Isolated exhaustive equivalence and JavaScript syntax checks passed; other detector/text-processing code is unchanged.
- Original digest workflow and integration documentation licensed MIT; vendor content retains its applicable notices and source-specific treatment.

These records preserve credits and distinguish license scopes. They do not imply endorsement, certify every underlying rights claim or jurisdiction, or guarantee security.
