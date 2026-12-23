---
name: wpnomy-data
description: Use when planning or building ACF or Meta Box data models (post types, taxonomies, field groups, options and settings pages, relationships, custom tables, importable JSON) or binding their values into pages. Use when the user mentions ACF, Advanced Custom Fields, acf-json, repeater, flexible content, Meta Box, rwmb_meta, MB Builder, field group, CPT, custom taxonomy, options page, MB Views, MB Relationships, MB Blocks, MB Settings Page, MB Custom Table, custom fields, or a field that renders blank, or when wpnomy routes here.
license: MIT
---

# WPnomy: Data models

Reached from `wpnomy`. Read `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy/SKILL.md` (production, Novamira and spend rules) first if not loaded. Writing starts only after `wpnomy-plan` (brief, inputs, stop rules), and the job ends with `wpnomy-check`. Schema first, then the values onto the page; layout belongs to `wpnomy-build`.

## Shared steps

1. Read what is on the site before writing and reuse it.
2. Pick the how-to file below and read it whole before any write; its rules against destructive writes apply as written.
3. Snapshot and confirm before any destructive or renaming change.

## Domain variants

The first matching row wins, matched as in the router. Open that one file only; `references/` paths in it start at this skill folder.

| Order | Trigger phrases | File |
|---|---|---|
| 1 | meta box; metabox; rwmb; rwmb_meta; rwmb_meta_boxes; mb builder; mb views; mb relationships; mb custom table; mb blocks; mb settings page | `references/metabox.md` |
| 2 | acf; advanced custom fields; acf-json; acf fields; acf repeater; flexible content; options page | `references/acf.md` |

**Default when no row matches:** on a known site use the data plugin already active; otherwise ask "ACF or Meta Box?" and stop. To choose between them, use `wpnomy-plan`.
