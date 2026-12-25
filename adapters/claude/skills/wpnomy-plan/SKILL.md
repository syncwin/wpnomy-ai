---
name: wpnomy-plan
description: Use when planning WordPress build work under the house black box policy: the brief, the first-run site audit, and the choice of builder and field plugin. Use when the user asks to plan a build, audit a site, write a build brief, asks which builder to use or whether to use Meta Box or ACF, or when wpnomy routes here.
license: MIT
---

# WPnomy: Plan the work

Reached from `wpnomy`, whose production rule, black box policy and scratchpad apply. Plan here, then build with `wpnomy-build`, `wpnomy-data` or `wpnomy-configure`.

## Step 0. First run on a site

The first time any skill here touches a site, run the audit in `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy/references/site-audit.md` (Elementor sites) or `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy-build/references/verify.md` (Bricks sites). It is read-only, it fills the scratchpad's site canon, and it produces a list of recommended Elementor and backend optimizations.

Recommend only. Implement nothing without explicit approval, one item at a time. Record the result so later runs skip this step.

## Step 1. Define the build

Ask in one message and wait. Skip anything already answered.

1. **Builder: Bricks, Elementor V4, Oxygen 6, Builderius, or an edit to an existing Elementor V3 page?** New work is never V3. Confirm against the connector rather than the request: an active Bricks theme means Bricks; `BREAKDANCE_MODE === 'oxygen'` means Oxygen 6; active Builderius means Builderius. For Elementor, if unsure, ask them to check Elementor > Editor > Settings > Atomic Editor.
2. **Page type: static, or dynamic (ACF or Meta Box)?**
3. **Existing design?** If yes, ask for the mockup or screenshot. If no, ask concisely for required sections, components, layout and direction, and ask about mockup options in the same message (`${CLAUDE_PLUGIN_ROOT}/skills/wpnomy/references/house-rules.md` section 2).
4. **Build method: generate a file for manual import (Elementor JSON, or Bricks clipboard JSON or transfer package), or build directly on a named site through Novamira MCP?**

**Version lock.** When the user supplies an Elementor JSON and asks for changes, keep its version. V3 stays V3, V4 stays V4. Change only on an explicit instruction. A site never changes builder inside a build.

## Step 2. Gather inputs

| Always | When applicable |
|---|---|
| Design mockup or direction | ACF field names and types, and shortcodes already in use |
| Required sections, components, layout | Elementor Export Kit for the target site |
| Target site, staging or production | An existing export to pattern against |

**Inspect every supplied file before building.** Read the Export Kit and any export for global colours, global fonts, V4 Variables, existing Global Classes, breakpoints, container width and reusable components. Anything already on the site is reused, never re-created under a new name.

**Stop rules.** Never build on assumed globals, assumed variable names or assumed ACF field names. Ask.

## Step 3. Plan, then build

**Whole site or several templates:** first ask until you know exactly what the user wants to build, then split the work into building blocks in build order and show them in the plan. A plan without the table is not ready for agreement.

| Block | Holds | Depends on | The user can do when finished |
|---|---|---|---|
| 1. Foundation | design system, global classes and variables, data model | none | |
| 2. Most crucial | header, footer, main pages or templates | 1 | |
| 3. Next most crucial | | | |
| Last. Less crucial | | | |

Inside each block: bugfixes, small items, major items. The next block starts when the current one is built, checked (`wpnomy-check`) and reviewed; the user's own checks may follow. One page, part or fix is one block, with no table.

**Order of work, always:** known bugs in anything already built, then half-built items, then new items of the current block. A new item starts only when every bug and half-built item is done, or waits on the user or something out of reach (name it), or another agreed lane is already working on it. Never leave an item half-built; if it happens, write `[half-built: <exactly what is left>; waits on <who or what>]` in the scratchpad and in the project's backlog, if it has one, and read both before new work.

Write the section-by-section plan into the scratchpad and get agreement before generating JSON or writing to a site. Each section: layout, elements, content source, anything dynamic.

## Choosing the builder and field plugin

- Builder: Step 1, question 1. New pages and parts are built in Elementor V4 or Bricks; Elementor V3 is maintain-only.
- Meta Box or ACF: the table in `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy-data/references/metabox.md`, section 8. State the reason in one line.
