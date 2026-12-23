---
name: wpnomy-configure
description: Use when setting up or configuring a WordPress plugin under the house black box policy, above all the ThinkRank SEO plugin: moving off Yoast, schema and JSON-LD on any builder, meta titles, robots, sitemaps, llms.txt and IndexNow. Use when the user says ThinkRank, SEO plugin, move off Yoast, moving from Yoast, breadcrumb schema, schema, JSON-LD, sitemap, or configure this plugin, or when wpnomy routes here.
license: MIT
---

# WPnomy: Configure a plugin

Reached from `wpnomy`. Read `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy/SKILL.md` (production, Novamira and spend rules) first if not loaded. `wpnomy-plan` (brief, inputs, stop rules) comes before any write here, and `wpnomy-check` before the handover.

## Domain variants

Matching works as in the router table: first matching row wins. Read only the file picked; its `references/` paths are relative to this skill folder.

| Order | Trigger phrases | File |
|---|---|---|
| 1 | thinkrank; seo plugin; yoast; json-ld; schema; schema markup; faq schema; breadcrumb schema; structured data; llms.txt; sitemap; robots; meta titles; indexnow | `references/thinkrank.md` |

## A plugin without a how-to file

1. Read the plugin's official documentation and the site's current settings; name the source. Mark what you cannot confirm as unverified.
2. Write the plan: each change, the backup and the undo path.
3. Get the user's yes.
4. Do the work one change at a time and verify on the rendered page.
5. Offer to save what was learned as a how-to file. Save it only on a yes.
