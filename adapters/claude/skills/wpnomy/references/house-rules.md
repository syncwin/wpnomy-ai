# House rules (every wpnomy skill)

Read this before any build, push or review. Each how-to file adds only what is specific to its plugin.

## Contents

1. Work types · 2. Fixed order · 3. Precedence · 4. Design system rules · 5. Black box policy and styling · 6. Missing or partial · 7. Hand-over checklist · 8. Cross-cutting rules · 9. Role and admin-menu work

## 1. Work types

Name the type first; it decides what changes and what is checked.

| Type | Changes | Check |
|---|---|---|
| New page, template or component | builder content only | front end at every breakpoint |
| Design system setup | variables, classes, fonts, breakpoints | every existing page still renders the same |
| Data model | field groups, post types, taxonomies | the edit screen and the front-end output |
| Migration between plugins | content plus design system | before/after render of each page |
| Review of existing work | nothing until the owner approves fixes | the hand-over checklist (§7) |

## 2. Fixed order (never skip or reorder)

1. **Plan.** A short checklist with context and examples goes to the owner; nothing starts until they approve. Approved plans run without asking again. For a new page, template or component, or any change that alters look or layout (not a fix that restores an approved look), the question round before the plan also asks whether the owner wants mockup options first; a mockup or screenshot they supplied already answers it. After a yes, show 2 to 3 options (Claude's design tool or images) with the plan; its approval picks one, and only that one is built. Build nothing before the answer and, after a yes, the choice.
2. **Snapshot.** Before any write to a live site, save what will change (the plugin's own revisions or an export) so it can be undone.
3. **Build** through the plugin's own save functions or UI, never raw database writes, so revisions, caches and validation stay in step.
4. **Check the live front end**, not the editor or the saved data. A write that saves fine can still render wrong.
5. **Review** against §7, then report: what changed, what was verified, what was not.

## 3. Precedence

1. The owner's explicit instruction for this job.
2. These house rules.
3. The plugin's behaviour **as checked on the site** (installed version).
4. The plugin's official docs.
5. General knowledge.

If the site and the docs disagree, the site wins; record the version. If the owner's instruction conflicts with a house rule, name the rule and ask once.

## 4. Design system rules

These apply to block and page content (not to the plugin's own admin screens).

- **Atomic design.** Build UI by atomic design: tokens, atoms, molecules, organisms, templates, pages. A part uses only lower levels. Before a new part, search the inventory: reuse it, else add a variant, else build it at the lowest level that fits. When a second project needs a part, move it to the shared library instead of copying it. In Atomic Framework and Atomic Wireframe terms: tokens are the framework's variables (its atom and molecule variable layers), a `btn` is an atom, and Atomic Wireframe library sections (`atomic-wireframe/get-block`) are organisms. In the builder, reuse means global variables, classes and components first.
- **Variables only.** Every value is a design-system variable: `var(--token)`, sub-steps as `calc(var(--token) * n)`. Allowed literals: `0`, `1px`, `%`, unitless ratios, keywords. When the site uses the Atomic Framework (from Atomic Wireframe), its variable names are the source; otherwise use the site's own framework (Automatic.css, Core Framework, the builder's variables).
- **BEM classes only.** `block`, `block__element`, `block--modifier`. Element and modifier names say what they are (role, then a token or keyword: `card__text-spaced`, `split__box-first`), never a counter (`-2`). Atomic Framework blocks use the `awf-` prefix.
- **No inline styles, no `!important`, no bare tag selectors** (scope one with `:where()` or give the element a class).
- **Desktop-first by default** (max-width, base 1440px). The owner may switch to mobile-first; on a site with content, warn that existing pages can break and get a second confirmation first.

## 5. Black box policy and styling

The black box policy is `black-box-policy.md` (what to use, what never to use, the decision flow) and styling placement is `styling-and-code.md`; both sit next to this file. Before placing any element, ask: can the exact output HTML be described, can our classes and variables style every part, would it survive a copy to another builder as HTML plus classes? Any no means skip it, or log it as builder-bound with its output markup. Custom features only where the plugin has nothing like it, checked in the plugin itself on the site.

## 6. Missing or partial

- **Add-on missing** (for example a forms add-on): use the documented fallback in the how-to file and say so in the report; never install a plugin without the owner's approval.
- **Feature only partly available** (for example site-wide only): use it only if it changes nothing beyond the work at hand; otherwise use the fallback and say why.
- **Version differs from the one the skill was checked on:** re-check the step on the site before writing, and note the new version in the report.
- **No site access:** produce the plan and the exact output (HTML, classes, variables, data), marked unverified.

## 7. Hand-over checklist

Use the "Before handing back" list in `${CLAUDE_PLUGIN_ROOT}/skills/wpnomy-check/SKILL.md`. Report each line PASS, FAIL or NOT RUN; a check that did not run is never PASS.

## 8. Cross-cutting rules (every skill)

- **Native first.** Use the plugin's own features first and check its official docs; write custom code only when nothing native exists.
- **Scratchpad after each task.** Close with a tight structured scratchpad (headings, lists, tables; nothing repeated) of what was done.
- **No bundled scripts.** The plugin ships no scripts or hooks. Repeatable checks and generators are recipes in a skill's `references/` folder, done with Read, Grep and Write. Never put a `/root/.claude` or `~/.claude` path in a shell command.
- **Novamira PHP and text edits.** Never `preg_replace` with replacement text containing `$` figures (prices, amounts, `$1`-like digits); they are read as backreferences. Use `str_replace` or `preg_replace_callback`, then re-read the figures.
- **Site SOP skill.** At intake, check for a site's own Novamira SOP skill (`<site>-sop`). If one exists, flag it and load it before any write.
- **WP-CLI through Novamira.** `run-wp-cli` takes `args` as an array, not a `command` string.
- **Plugin install on a live site.** Export the database to a file outside the web root first. Install with WP-CLI and activate one plugin at a time. After each, check the home page, an archive, the cart, the checkout and `wp-json` for 200 and no fatal.
- **Security plugins.** Right after activation, read the readme and the effective options. Keep the firewall in log-only mode first. Check that the Novamira REST connection and any payment or shipping webhooks still work, and switch to block only after reviewing the logs. Behind Cloudflare, enable the plugin's Cloudflare integration before anything else. Its XSS rules can match the PHP payloads Novamira sends, and that check can run before the user is known, so block mode can cut the connection.
- **DNS without zone scope.** When the Cloudflare MCP lacks the zone scope, use the owner's signed-in dashboard: DNS, Add record (the type list needs a scroll to TXT), then Verify in the mail provider.
- **Claude in Chrome profiles.** It only sees its own tab group in the connected profile. To use a signed-in profile, launch Chrome with `--profile-directory="Profile N"` (map the account to a profile through `Local State`, `profile.info_cache`), then `select_browser`.
- **`alert()` dialogs.** A JavaScript `alert()` blocks the Chrome extension and screenshots time out. Ask the owner to click OK, or avoid flows that alert.
- **File uploads.** Use Novamira `create-upload-link`, then `curl -X PUT --data-binary @file`. No base64 in chat and no wp-admin login. To replace media in place, back up the originals, then `copy()` and `wp_generate_attachment_metadata()`.
- **Learn the stack, tune the tools.** Before any build, read the site's theme, builder, frameworks, snippets and active plugins, and set the site-management tool's settings to match. Compare the plugin, page and settings inventory with the last recorded one (scratchpad) and report changes made by others.
- **Breakpoint strategy.** Read it from the site (base breakpoint, desktop-first or mobile-first); never assume mobile-first.
- **Finish a page build with a browser vision review.** Compare the rendered page with the design source section by section at desktop and phone widths, plus section heights. A save or render readback is not enough. Also check at 360px, write a numbered flow list for each control and run it with real clicks; never report "works" without these.
- **Live code editors.** Never send a synthetic paste or typing into a live code editor. Test the clean URL, with no cache-buster. Check that undo works before closing.
- **Diagnosis.** Never write to real posts to diagnose. `update_post_meta()` on a revision ID writes to the parent post; use `update_metadata( 'post', $revision_id, ... )` when the revision is meant. Never call `do_action( 'init' )` by hand in `execute-php`.
- **Figures come from the data source.** Any figure the site's data shortcode or dynamic tag prints goes through it, never typed by hand. If a widget cannot run it, mark the figure hand-written in the scratchpad.
- **Loopback checks.** `wp_remote_get( home_url() )` with a custom User-Agent can return an empty body; use the default User-Agent.

## 9. Role and admin-menu work

1. **List users first** with login, display name and role; display names can match.
2. **Order of tools:** the admin theme's or plugin's own per-role setting (for example [PublishPress Capabilities](https://wordpress.org/plugins/capability-manager-enhanced/): Admin Features hides admin area and toolbar items, Admin Menus restricts menu screens by role), then the builder's own capability for its screens, a snippet last. Pair every hidden menu with a capability trim, because hiding does not block the URL.
3. **Back up** the role capabilities to a non-autoloaded option before changing them.
4. **WooCommerce staff roles.** wp-admin access needs one of `edit_posts`, `manage_woocommerce` or `view_admin_dashboard`, so never remove `edit_posts` unless `view_admin_dashboard` is added (or the role keeps `manage_woocommerce`). Analytics pages default to `view_woocommerce_reports`. Product categories and tags use `manage_product_terms` and `edit_product_terms`. Keep `read_shop_coupon` so orders show coupons (unverified: the core order-items view does not check it).
5. **Verify** with `user_can()` on a real user of the role.
6. **Deny-list admin themes** (show everything not listed): after each plugin install, check for new menus shown to restricted roles. A theme that only hides listed items shows the menus of plugins installed later.
7. **Simulated menus.** A role menu built in `execute-php` is unreliable: use the theme's "View as role" or a logged-in check (a list simulated through PHP misses plugin menus), and label any simulated list "unverified".
