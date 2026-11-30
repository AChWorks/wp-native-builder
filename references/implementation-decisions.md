# WordPress Ownership, Dependencies, Naming and Custom Code

## 1. Inspect only relevant architecture

Discover current classic/hybrid/block theme, editor/builder, installed capabilities and exact target ownership (local, global, reusable, data, form/commerce or lifecycle). Save recurring architecture in `Site Architecture Profile`; avoid unrelated inventory or stack-forcing.

**Block-theme active precedence:** Site Editor customizations saved as `wp_template` / `wp_template_part` can override matching theme template/part files. Inspect the **active rendered version** and its edit owner/revision before modifying either; an overridden theme file edit may not change the live site.

| Surface | Prefer when fit | Avoid |
|---|---|---|
| Block theme's global shell | Site Editor, templates/parts, Global Styles | Page-local duplicated header/footer |
| Classic/theme-managed global shell | Edit the active header/footer builder, assigned template, or existing hook layout. For content that needs a separate theme placement, use a supported hook and verify its display scope. Use a child theme when justified. | Copying the shell into pages, editing an overridden footer, or adding a parallel snippet |
| Existing builder-owned global shell | Builder's global template/Theme Builder facility | Reimplementing builder shell without migration |
| Gutenberg content | Existing blocks and layout/style controls at the intended scope. Use Pattern or template controls where they own the change. | A snippet or hand-authored markup for a change the editor supports |
| Reusable section | Unsynced Pattern for independent copies; Synced Pattern for deliberately shared structure/changes. Supported Pattern Overrides can keep specific content/attributes instance-local. Check actual override support and consumers before editing; templates own real global structure. | Accidental cross-page updates or copied HTML/CSS |
| Navigation | Current theme/Site Editor/builder navigation owner | Static duplicated menus |
| Dynamic content listing | Query Loop or actual data/plugin owner | Hardcoded cards for dynamic data |
| Forms | Suitable installed form and its per-form validation, anti-spam, notifications, integrations and submission/storage owner | Reimplementing submissions or changing unrelated form instances |
| WooCommerce UI | Supported Woo blocks/templates/theme integration | Rebuilding commerce logic |
| CPT/taxonomy/ACF | Existing model and registered APIs | Parallel schemas |
| Media/content | Media Library and supported content APIs | Unmanaged duplicates or direct database edits |
| Presentation-only gap | Scoped CSS; HTML/JS only when needed | Plugin/PHP just for styling |
| Shared behavior, permissions, API or lifecycle | Suitable plugin/central capability or focused extension | Scattered snippets/inline scripts |

## 2. Choose native, plugin or custom by total cost

Before choosing Custom HTML, CSS/JS, a snippet or a new dependency, check the active owner's supported controls and placement options relevant to the change. Use those controls when they meet the accepted result and scope maintainably. If a gap remains, identify the unmet requirement and extend only that part with the smallest maintainable mechanism. Choose a focused extension for specialized lifecycle, data or permission needs.

For a material choice, discover viable routes from the active stack and relevant supported alternatives. Verify uncertain capabilities with site evidence, authoritative docs or a small safe test when it can settle the choice. Compare only material differences: outcome and scope, compatibility, security history/privacy, licensing and lifecycle cost, maintenance, performance, accessibility/editability, data export/ownership or reversibility. A maintained suitable plugin can beat slightly faster custom code.

Choose directly when evidence and accepted priorities resolve the choice, or when the choice is routine and reversible. If a material decision remains unresolved after those checks and user input is needed, explain the blocker or the viable options and their practical trade-offs. Recommend a route where supported and ask the specific question that resolves the choice. Continue authorized work independent of that decision.

Recommendations do not authorize plugin/theme **installation, activation, purchases, external-vendor commitments** or consequential global changes. Follow `SKILL.md` for authorization and execution routes.

## 3. Change boundaries, shared consumers and rollback

For any edit establish the **exact site/target and allowed change**, classify its owner as **local, reused/shared or global**, and identify **protected non-targets**. Shared technology is not shared authorization.

1. **Find the real owner:** page/template/block/form instance and ID, supported plugin setting, CSS/JS selector, PHP hook, option, API or data model. Inspect only relevant consumers/dependencies: Synced Patterns, shared headers/navigation/templates and forms, theme tokens, broad selectors/events, plugin-wide options, hooks and data users.
2. **Isolate first:** prefer instance-specific form settings, page/component-prefixed selectors, registered block styles and conditional hooks keyed to actual target IDs/context. Avoid broad CSS selectors, global handlers or plugin-wide configuration for a local request. Don't duplicate or fork healthy shared code needlessly; preserve deliberate reuse.
3. **For genuine shared/global changes:** enumerate consumers and their expected effects, distinguish intended from forbidden impact, check whether expanded scope needs approval, and capture current identity plus practical revision/rollback route **before** mutation when available. If an isolated change is impossible, surface the actual coupling/trade-off rather than silently changing extra surfaces.
4. **Verify before/after as applicable:** before a consequential shared/global effect, check the target and **representative at-risk non-target consumers** in a safe available draft/staging preview. Use isolation if saving from an editor would already affect live consumers. After applying, verify affected pages, shared components, forms or callers, including responsive/locale/cache variants where material. Repair or roll back unintended changes while preserving intervening work. Never claim a consumer was verified without evidence.
5. **Document only lasting coupling:** in the nearest `Site Architecture Profile` or active task, record real owner, intended shared consumers, protected targets, choice/rollback/verification evidence. Do not create a separate worklog for each edit.

## 4. Existing-site impact and code placement

Preserve existing owners, tokens, URLs and unrelated work. For an authorized migration inspect dependencies, compatibility and reversibility before switching ownership. Local styles stay local, intentionally shared design remains centrally owned, and behavior/data/API/permissions live in the narrowest suitable supported extension. Avoid duplicate libraries, broad selectors, raw SQL when WordPress APIs fit and Core/vendor edits. Do not assume inline `<script>` in page content is supported, retained or maintainable; use the actual supported script owner.

For WooCommerce presentation preserve existing product/order authority; do not infer refunds, payment or destructive customer/order actions from design tasks. For data extensions respect active storage/API contracts, including HPOS where applicable.

## 5. Names and localization

Use human-readable maintainer-facing titles, e.g. `Home — Hero`, `Header — Main`, `Site — Mobile Navigation`, rather than `Section 1`, random hashes, or tool defaults. Name *new* slug-bearing pages/posts/CPTs/taxonomies/patterns/custom extensions in concise, descriptive **English ASCII `lowercase-kebab-case`**, even on Persian or multilingual sites unless an explicit requirement dictates otherwise. Use project-appropriate unique prefixes/namespaces for CSS, IDs, code and blocks, not WordPress/vendor-reserved prefixes. Record edit ownership when non-obvious.

Don't silently change existing slugs, published URLs or permalinks: inspect inbound links, hierarchy, translation mapping and SEO; plan redirects and update references before an approved rename. Keep localized *display labels* free to use the site's language. English ASCII new slugs are a **maintainer naming default**, not a universal SEO rule; accepted audience-language/URL strategy can override that preference. Do not imply Google requires English URLs.

## 6. Custom plugin engineering contract

Only build a plugin when the decision above justifies it. Keep source, identifiers, filenames, comments and original translatable strings **English**, with WordPress i18n wrapping every user-facing string (including JavaScript where applicable). Use the exact plugin slug as `Text Domain` in code/header; provide `/languages` translations when needed, including Persian; implement locale/RTL behavior where relevant. Do not hardcode Persian into PHP as the sole UI language.

Only when an **authorized Bridge workflow creates a new purpose-built plugin**, use this header convention for that generated plugin. This does not direct changes to any existing or unrelated plugins:

```php
/**
 * Plugin Name: ACh Site Notices
 * Description: Manage site notices.
 * Version: 1.0.0
 * Author: ACh
 * Author URI: https://ach.li/
 * Text Domain: ach-site-notices
 * Domain Path: /languages
 */
```

Use an English readable plugin folder/slug and matching text domain; the example name/version are illustrative, not fixed defaults or compatibility claims; the author fields apply to the newly generated Bridge plugin. Add only accurate metadata (`Requires at least`, `Requires PHP`, `Requires Plugins`, `License`, `Plugin URI`) as applicable. For non-WordPress.org plugins, choose an appropriate documented `Update URI` to avoid unintended same-slug replacements when needed; don't invent an update server. Respect the distribution's licensing obligations.

Use plugin-specific namespaces or unique prefixes (at least four characters, preferably five; not generic `ach_`) for hooks, functions, classes, options, REST routes, assets, CSS and block identifiers. Design a modest, discoverable structure with clear responsibility; separate lifecycle/data/permissions from presentation where it matters, not through speculative frameworks. Cover activation/update/uninstall and safe data retention/removal only when relevant; make migrations backward-compatible and reversible when possible. Document setup, settings and recovery instructions proportionally.

Enforce validation, contextual sanitization/escaping, capability checks, nonce/CSRF vs authorization separation, REST `permission_callback`, prepared queries/WordPress APIs, and safe secrets handling. Test against actual supported PHP/WordPress versions; use focused automated/integration tests when behavior warrants them. Check translation extraction and representative RTL/Persian rendering when available. Never claim tests or compatibility not verified.
