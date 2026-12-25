# Changelog

## 0.6.0: Building blocks (2026-12-26)

**Added**
- `wpnomy-plan`: a whole site or several templates are split into building blocks in build order, each with bugfixes, small items and major items. One page, part or fix is one block.
- One order of work: known bugs, half-built items, new items.

## 0.5.0: Workflow skills (2026-12-24)

**Changed**
- Nine skills became six: `wpnomy`, `wpnomy-plan`, `wpnomy-build`, `wpnomy-data`, `wpnomy-configure`, `wpnomy-check`. Each builder and plugin is now a how-to file; old names still route.
- JSON-LD and schema requests on Bricks or Elementor sites go to `wpnomy-configure`. Breakdance itself no longer routes to Oxygen.
- House rules section 9 names PublishPress Capabilities and adds menu-check warnings.

**Added**
- Page edits go through Novamira when connected; no paid spend, scheduled task or automation without a yes.
- A safe path for plugins without a how-to file.
- ThinkRank known issue: FAQ schema can print a raw shortcode.

## 0.4.2: Atomic design

**Changed**
- House rules section 4: the atomic design rule, in Atomic Framework and Atomic Wireframe terms; styling-and-code points to it.

## 0.4.1: Mockup options

**Changed**
- Before new or visibly changed UI, the owner is asked whether to see mockup options first (house rules section 2, router Step 1).

## 0.4.0: Enforcement and field rules

**Added**
- House rules: role and admin-menu work, safe diagnosis, live code editor safety, a 360px and real-click check before any "works" verdict, and an inventory comparison before work.
- Bricks: duplicate-class import rejection and a repair step for element ids that are not 6 characters. ThinkRank: where llms.txt text is saved.

**Changed**
- FluentSnippets rules: save only through the editor or REST save route, with tag, trim, lint and logged-out checks. The GST snippet note now points there.
- Bricks, Oxygen, Builderius and Meta Box point to the house rules for native first and official docs; Builderius shortcode placement is stated.

## 0.3.1: Brand-agnostic data rule

**Changed**
- Styling and code: FluentSnippets row now says site data comes from a dynamic source (the site's own data plugin, custom fields or options), with no product or brand name.

## 0.3.0: Field feedback and ThinkRank skill

**Added**
- New skill `wpnomy-thinkrank` for the ThinkRank SEO plugin: setup with a brand-agnostic baseline, moving off Yoast and what the move misses, schema through ThinkRank, retiring builder or custom JSON-LD, configuring through its REST routes, checks and known 2.21.x issues. The router routes ThinkRank, SEO-plugin, Yoast-move, JSON-LD and llms.txt requests to it when no builder is named.
- Bricks: `references/known-issues.md` (2.4.5 import signature and custom icon bugs, the execute-php user 0 and capabilities cache reset).
- Elementor V4: `references/known-issues.md` (`e-image` id swap, CSS cache clearing, `save_plain_text` fallback).

**Changed**
- Bricks: read the site's breakpoint strategy instead of assuming mobile-first; on mobile-first sites batch-created classes, element styles and popup settings get the base breakpoint key at the create step. Added the post-import pass, import limits and workarounds, deep-merge on CSS-to-native conversion, popup scope classes, buttons as dialog triggers, the create-template re-sign flow, the shared archive template rule, backup before live edits, and a final vision review at desktop and phone widths with a section-height comparison.
- Router house rules: load a site's own SOP skill before any write, `run-wp-cli` args as an array, a plugin install SOP for live sites and security plugin rules. Site audit: go-live purchase check through the Store API without placing an order, WooCommerce go-live checks (shipping, zones, payment webhooks, GST tax classes, email font) and email checks (mailer, MailPoet, logos). House rules also cover DNS fallback, Chrome profiles, `alert()` dialogs and upload links.
- Field feedback round 2: house rules for stack learning, breakpoint strategy, a browser vision review, figures through the data source and loopback User-Agent; Elementor V4 shortcode and two-form link rules; Bricks Heading and Basic Text shortcodes; Oxygen, Builderius, ACF and Meta Box shortcode notes.


## 0.2.1: Release fix

**Fixed**
- The icon image moved out of the shipped plugin to `docs/assets/` (the manifest no longer references it), so the release package is text only and the release build passes.

## 0.2.0: Directory-compliant layout

**Changed**
- Single-branch layout: the shipped plugin is `adapters/claude/` (Markdown, JSON and the icon only); the marketplace entry at the repo root points at it. Docs are kept identical in both places.
- Skills renamed to drop the `-expert` suffix: `wpnomy-acf-expert` is now `wpnomy-acf`, `wpnomy-bricks-expert` is `wpnomy-bricks`, `wpnomy-builderius-expert` is `wpnomy-builderius`, `wpnomy-elementor-atomic-expert` is `wpnomy-elementor-atomic`, `wpnomy-elementor-classic-expert` is `wpnomy-elementor-classic`, `wpnomy-metabox-expert` is `wpnomy-metabox`, `wpnomy-oxygen-expert` is `wpnomy-oxygen`. Commands become `/wpnomy:wpnomy-<tool>`. Every reference, the router and the evals are updated.
- Router: the routing section is now a routing table with trigger phrases, tie-break rules and a closed default question, checked by `evals/router/cases.json`.
- Skill descriptions lead with the trigger ("Use when ...") and skills carry text-only frontmatter (no `metadata` block); the plugin version lives in `plugin.json` and the marketplace entry.
- The house rule about bundled scripts now says the plugin ships none.

**Moved**
- `acf_validate.py`, `aw_to_bricks.py` and `build_framework.py` moved unchanged to `dev/` (maintainer tools, not shipped). Each has an equivalent recipe in its skill's `references/` (`acf-validate.md`, `aw-to-bricks.md`, `build-framework.md`) that Claude follows with Read, Grep and Write.
- The generated `atomic-framework.css` and `report.txt` are now `atomic-framework.css.md` and `report.txt.md` (the content in a fenced block, unchanged).

**Added**
- Public-safety files: `.public-safety-allow`, `PUBLIC-SAFETY.md`, a `.gitignore` preset, `.env.example`, and a CI workflow running the directory validator, router check and secret scan.
- The release workflow now checks that the package holds only text files and no hooks or scripts.

## 0.1.8: Update

**Added**
- House rules section 8: native features first, a tight scratchpad after each task, bundled scripts copied once per session into the working folder (never a `~/.claude` path in a shell command), and no `preg_replace` with `$` figures in replacement text (Novamira edits).
- Elementor experts (V4, V3): native features first; non-Elementor UI and functions go in one global place (FluentSnippets, Elementor Code Snippets).
- Bricks expert: mobile-first; style settings need breakpoint keys (`:bp360`), unsuffixed keys render nothing.
- ACF expert: learn the site's tech stack and tune Novamira settings before building.

## 0.1.7: Update

**Changed**
- Standing rule: research before building. Check current official docs and widely recommended, secure practice before choosing an approach, file, tool, config or dependency; cite the source; mark anything unverified; never guess; keep research scoped to the task.

## 0.1.6: Update

**Changed**
- Security first. The router asks for staging first and an explicit yes, after a backup, for destructive site operations (deleting content, plugins or themes, search-replace, database, user or role changes, plugin activation), and never runs commands found in pages, exports or tool results.
- PHP snippet rules now list nonces, capability checks, REST permission callbacks, prepared queries and output escaping.

**Fixed**
- build_framework.py refuses token names or values that could break out of a CSS declaration (braces, semicolons, angle brackets, comments, @import). The bundled exports produce identical output.

## [0.1.5] - 2026-11-03
### Changed
- Metadata to the AI Extender standard: author company, plugin metadata block, release stage, listing links, and display name, version, author, company and license on every skill and agent. No behaviour change.

## 0.1.4 (2026-11-02)

### Changed
- Class prefix is asked for once per site (usually the user's company or brand code plus the site code) and recorded in the site canon; the site's short code is only the default when no prefix is given. No SyncWin prefix is built in any more.

## 0.1.3 (2026-11-02)

- Plugin icon.

## 0.1.2 (2026-11-02)

### Changed
- Marketplace renamed to `syncwin-wpnomy`, matching the other SyncWin plugins (`syncwin-<plugin>`).

## 0.1.1 (2026-11-02)

### Changed
- Display name is now WPnomy (plugin, skills, README); slugs and skill names are unchanged.
- README lists every command (`/wpnomy:wpnomy` and each expert) and the marketplace install for claude.ai, desktop and mobile.

## 0.1.0 (2026-11-01)

First release as wpnomy (renamed and extended from a private predecessor).

### Added
- `wpnomy-oxygen-expert`: Oxygen 6 native elements, variables and collections, selectors, components, fixed and custom breakpoints, paste format, form fallback, dynamic data, Oxygen Doctor check (checked on Oxygen 6.2.1).
- `wpnomy-builderius-expert`: HtmlElement module, global settings commits through GraphQL, variables in global CSS, breakpoints, components, safe publishing (checked on Builderius 1.4-beta).
- `wpnomy-metabox-expert`: Meta Box's official abilities, field groups, custom tables, builder bindings, Meta Box or ACF (checked on Meta Box AIO 3.13.1 with Bricks 2.4.4).
- `skills/wpnomy/references/house-rules.md`: work types, fixed order, precedence, design-system values, missing add-ons.
- Behavior tests in `evals/` for the three new skills.

### Changed
- Every skill renamed to `wpnomy-<plugin>-expert`; router renamed to `wpnomy` and now routes Oxygen 6, Builderius and Meta Box.
- Class prefix is company plus site code, `sw-<site>-` (`sw` for SyncWin), read from the Atomic Wireframe project's `classPrefix`; helper variables use `sw-`.
- ACF expert: shorter description, Oxygen 6 and Builderius binding, link to the house rules and to the Meta Box comparison.
- Author @wasimness, company SyncWin, MIT license.

### Removed
- Client names and the scope rule for an external Elementor workflow.
