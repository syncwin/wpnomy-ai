# WPnomy

**Author:** @wasimness · **Company:** SyncWin · **Version:** 0.6.0 · **License:** MIT · **Home:** https://wpnomy.com/

**Download:** [wpnomy.plugin](https://github.com/syncwin/wpnomy-ai/releases/latest/download/wpnomy.plugin) (always the latest release)

Claude skills for building WordPress sites the right way from the start. Skills for planning, building, data, plugin setup and checking, all under one house black box policy: native elements, Atomic Framework variables, BEM classes, the plugin's own component mechanism, and a front-end check before anything is called done.

## Skills

| Skill | For |
|---|---|
| `wpnomy` | Router: shared rules, black box policy, styling placement |
| `wpnomy-plan` | Brief, site audit, choice of builder and field plugin |
| `wpnomy-build` | Bricks, Elementor V4, existing Elementor V3 pages (edits only), Oxygen 6, Builderius |
| `wpnomy-data` | ACF and Meta Box |
| `wpnomy-configure` | ThinkRank SEO; a safe path for plugins without a how-to file |
| `wpnomy-check` | Front-end and quality checks, hand-over checklist |

## Commands

Start with the router and describe the job; it sends the work to the right skill. Each skill can also be called directly.

| Command | Use it for |
|---|---|
| `/wpnomy:wpnomy` | Router: shared rules, black box policy, styling placement |
| `/wpnomy:wpnomy-plan` | Brief, site audit, choice of builder and field plugin |
| `/wpnomy:wpnomy-build` | Bricks, Elementor V4, existing Elementor V3 pages (edits only), Oxygen 6, Builderius |
| `/wpnomy:wpnomy-data` | ACF and Meta Box |
| `/wpnomy:wpnomy-configure` | ThinkRank SEO; a safe path for plugins without a how-to file |
| `/wpnomy:wpnomy-check` | Front-end and quality checks, hand-over checklist |

## Renamed in 0.5.0

| Old | New |
|---|---|
| `wpnomy-bricks` | `wpnomy-build` (`references/bricks.md`) |
| `wpnomy-elementor-atomic` | `wpnomy-build` (`references/elementor-v4.md`) |
| `wpnomy-elementor-classic` | `wpnomy-build` (`references/elementor-v3.md`) |
| `wpnomy-oxygen` | `wpnomy-build` (`references/oxygen.md`) |
| `wpnomy-builderius` | `wpnomy-build` (`references/builderius.md`) |
| `wpnomy-acf` | `wpnomy-data` (`references/acf.md`) |
| `wpnomy-metabox` | `wpnomy-data` (`references/metabox.md`) |
| `wpnomy-thinkrank` | `wpnomy-configure` (`references/thinkrank.md`) |

Example: `/wpnomy:wpnomy add an Event post type with date and venue using Meta Box and show it on the single event template in Bricks`

## Install

- **claude.ai, desktop app, mobile (auto-updates):** Settings → Customize → Plugins → Add → Add marketplace → `syncwin/wpnomy-ai`, then install WPnomy.
- **Claude Code terminal:** `claude plugin marketplace add syncwin/wpnomy-ai`, then `claude plugin install wpnomy@syncwin-wpnomy`.
- **Undo:** uninstall the plugin from the same place.

Site work runs through Novamira (MCP connector or CLI). Without site access the skills deliver the plan and exact output, marked unverified.

## House rules in one place

- `adapters/claude/skills/wpnomy/references/house-rules.md`: work types, fixed order, precedence, design-system values, missing add-ons.
- `adapters/claude/skills/wpnomy/references/black-box-policy.md`: what to use, what never to use.
- `adapters/claude/skills/wpnomy/references/styling-and-code.md`: where every style and piece of code lives.

Class names use your own prefix (`<prefix>-block__element`). WPnomy asks for it once per site (usually your company or brand code plus the site's short code, like `acme-md`), reads it from the Atomic Wireframe project's `classPrefix` when set, and falls back to the site's short code only when you leave it empty.

## Tests

Behavior tests live in `adapters/claude/evals/` (`claude plugin eval adapters/claude --judge-model sonnet`). Each run makes real model calls. Maintainer scripts live in `dev/` and are not part of the plugin; the plugin itself ships only Markdown and JSON, and each script has an equivalent recipe in the skill's `references/` folder.

## Support

Issues: https://github.com/syncwin/wpnomy-ai/issues · Email: support@syncwin.com
