---
name: wpnomy-build
description: Use when building or editing WordPress pages, templates, headers, footers, components or design systems in Bricks, Elementor V4, an existing Elementor V3 page, Oxygen 6 or Builderius, under the house black box policy. Use when the user names one of these builders, V4, V3, atomic, global classes, variables, Atomic Framework, Atomic Wireframe, query loop, query filter, Bricks form, nav nested, mega menu, HtmlElement, Oxygen selectors, Oxygen Doctor or classic widgets, or when wpnomy routes here. Not for Breakdance itself or Oxygen Classic.
license: MIT
---

# WPnomy: Build

Reached from `wpnomy`, which owns the shared rules. Read `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy/SKILL.md` (production, Novamira and spend rules) first if not loaded. Before any write, run `wpnomy-plan` (brief, inputs, stop rules); before handing back, run `wpnomy-check`. This file holds the steps all builders share; the builder's rules are in its how-to file, and where a how-to file is stricter, it wins.

## Shared steps

1. Pick one how-to file below and read it whole before any write.
2. Apply the router's `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy/references/black-box-policy.md` gate and `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy/references/styling-and-code.md`.
3. Read what the site has before writing; reuse it; snapshot and state the undo path.
4. Dynamic page: load the field file through `wpnomy-data`.
5. Run the how-to file's own checks too.

## Domain variants

Read top to bottom. A row matches when any trigger phrase appears in the request as whole words (case-insensitive) and none of its `!` phrases does. The first matching row wins. Checked against `evals/router/cases.json`. Read only the file picked. Paths such as `references/<name>.md` inside a how-to file are relative to this skill folder.

| Order | Trigger phrases | File |
|---|---|---|
| 1 | bricks; bricks builder; bricks template; bricks component; bricks form; nav nested; mega menu | `references/bricks.md` |
| 2 | oxygen; oxygen 6; oxygen doctor; breakdance elements for oxygen; breakdance forms for oxygen; !oxygen classic | `references/oxygen.md` |
| 3 | builderius; htmlelement | `references/builderius.md` |
| 4 | elementor v3; elementor 3; elementor 3.x; v3; wpnomy-elementor-classic; classic widget; classic widgets; legacy elementor; existing elementor page | `references/elementor-v3.md` |
| 5 | elementor v4; v4; atomic elements; atomic editor; atomic framework; elementor variables; elementor component; elementor components; wpnomy-elementor-atomic; global class; global classes; atomic | `references/elementor-v4.md` |

**Default when no row matches:** ask the router's closed builder question and stop. Breakdance itself and Oxygen Classic have no how-to file: say so, never use `references/oxygen.md` for them, and go on only with official docs, a plan and the user's yes.
