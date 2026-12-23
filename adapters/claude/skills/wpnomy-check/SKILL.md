---
name: wpnomy-check
description: Use when any WordPress build, data or configuration job is ending: the front-end and quality checks before handing back. Use when the user asks to check the build, run a front-end check or quality check, or run the hand-over checklist, or when wpnomy routes here. Not for speed audits.
license: MIT
---

# WPnomy: Check before handing back

Reached from `wpnomy`. Run these shared checks, then the builder-specific or plugin-specific checks in the how-to file used (`${CLAUDE_PLUGIN_ROOT}/skills/wpnomy-build/references/`, `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy-data/references/`, `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy-configure/references/`), and the hand-over checklist in `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy/references/house-rules.md` section 7. For Bricks also run the gate in `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy-build/references/verify.md`; for ThinkRank, `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy-configure/references/checks-and-known-issues.md`.

## Before handing back

- [ ] Black box gate passed: no banned element, every builder-bound element logged with its output markup.
- [ ] Only variables: literals limited to `0`, `1px`, `%`, unitless ratios and keywords; no inline styles, `!important` or bare tag selectors.
- [ ] BEM class names only, none counter-named.
- [ ] Snapshot taken before any write; undo path stated.
- [ ] `styling-and-code.md` followed, its promotion rules applied, element-level styles and snippets logged.
- [ ] Every colour, font and size resolves to a variable (V4, Bricks) or a global (V3 edits). Nothing hardcoded.
- [ ] Every ACF value is bound, never pasted as static text.
- [ ] Semantic HTML tags set. Heading outline valid. One H1 or none.
- [ ] Checked at every breakpoint the site defines, on the published URL, not the editor preview.
- [ ] Dynamic content tested on a complete record and on a sparse one.
- [ ] Display conditions set and written down in plain language.
- [ ] Every item in the brief is present. Diff the brief's headings against the build.
- [ ] Scratchpad complete and delivered.

Never report a build as done because it saved. Load the front end first.
