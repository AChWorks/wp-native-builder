# WordPress Ownership, Dependencies, Naming and Custom Code

## 1. Inspect only relevant architecture

Discover current classic/hybrid/block theme, editor/builder, installed capabilities and exact target ownership (local, global, reusable, data, form/commerce or lifecycle). Record recurring architecture at the established architecture owner (e.g. `Site Architecture Profile`) when useful; avoid unrelated inventory or stack-forcing.

**Block-theme active precedence:** Site Editor customizations saved as `wp_template` / `wp_template_part` can override matching theme template/part files. Inspect the **active rendered version** and its edit owner/revision before modifying either; an overridden theme file edit may not change the live site.

**Style ownership:** Trace effective Global Styles and `theme.json` layers (Core, parent, child, user customizations and applicable filters) and actual block/builder settings and CSS cascade as relevant. Match intended scope: instance/component controls, shared block-type styles, template/pattern or site-wide styles. Inspect the supported style panels; a per-block CSS field may affect every block of that type. For a remaining CSS gap, choose a supported scoped CSS facility or a stable local class with a suitable stylesheet owner, preserving editability and reusing suitable shared styles. Avoid global token changes for local fixes or gratuitous specificity/`!important`. Check intended editor usability and frontend rendering; see §3 for shared consumers.

| Surface | Prefer when fit | Avoid |
|---|---|---|
| Block theme's global shell | Site Editor, templates/parts, Global Styles | Page-local duplicated header/footer |
| Classic/theme-managed global shell | Edit the active header/footer builder, assigned template, or existing hook layout. For content that needs a separate theme placement, use a supported hook and verify its display scope. Use a child theme when justified. | Copying the shell into pages, editing an overridden footer, or adding a parallel snippet |
| Existing builder-owned global shell | Builder's global template/Theme Builder facility | Reimplementing builder shell without migration |
| Gutenberg content | Existing blocks and layout/style controls at the intended scope. Use a block style for presentation, variation for initial attributes/inner blocks, Pattern/template for composition, supported Block Bindings for existing data when the source/attribute contract fits; verify frontend exposure and editor access. A custom block is justified for a real editor/behavior/data gap; follow [Gutenberg guidance](gutenberg-safety.md) for editable composition and registered contracts. | A snippet, parallel data model or custom block for a change the editor already supports |
| Reusable section | Unsynced Pattern for independent copies; Synced Pattern for deliberately shared structure/changes. Supported Pattern Overrides can keep specific content/attributes instance-local. Check actual override support and consumers before editing; templates own real global structure. | Accidental cross-page updates or copied HTML/CSS |
| Navigation | Current theme/Site Editor/builder navigation owner | Static duplicated menus |
| Dynamic content listing | Active query/data owner (e.g. Query Loop), reusable item layout and request context | Hardcoded cards for dynamic data |
| Forms | Suitable installed form and its per-form validation, anti-spam, notifications, integrations and submission/storage owner | Reimplementing submissions or changing unrelated form instances |
| WooCommerce storefront (single product, shop, archives/search) | Resolve active template hierarchy, theme/builder controls and display conditions. Prefer shared Single/Archive templates and conditional variants for distinct layout needs; preserve product/request context using context-aware WooCommerce blocks/queries or supported hooks. | Unnecessary per-product/category pages, replacing the intended catalog query with fixed content |
| Cart/Checkout | Identify the effective Cart/Checkout Blocks versus classic/shortcode flow; use the active implementation's supported extension points (including documented Blocks/Store API paths where applicable). Verify actual hook support; reuse existing product, checkout and order authority. | Assuming classic template overrides/hooks affect Blocks; changing checkout type just for tool convenience |
| CPT/taxonomy/ACF | Existing model and registered APIs | Parallel schemas |
| Media/content | Media Library and supported content APIs | Unmanaged duplicates or direct database edits |
| Presentation-only gap | Scoped styling at the appropriate owner; HTML/JS only for the residual need | Plugin/PHP just for styling |
| Shared behavior, permissions, API or lifecycle | Suitable plugin/central capability or focused extension | Scattered snippets/inline scripts |

## 2. Choose native, plugin or custom by total cost

Before choosing Custom HTML, CSS/JS, a snippet or a new dependency, check the active owner's supported controls and placement options relevant to the change. Use those controls when they meet the accepted result and scope maintainably. If a gap remains, identify the unmet requirement and extend only that part with the smallest maintainable mechanism. Choose a focused extension for specialized lifecycle, data or permission needs.

For a material choice, discover viable routes from the active stack and relevant supported alternatives. Resolve material capability uncertainty from installed-site evidence, current official documentation for the actual stack or a small safe test. Compare only material differences: outcome and scope, compatibility, security history/privacy, licensing and lifecycle cost, maintenance, performance, accessibility/editability, data export/ownership or reversibility. A maintained suitable plugin can beat slightly faster custom code.

Choose directly when evidence and accepted priorities resolve the choice, or when the choice is routine and reversible. If a requested mechanism is ill-suited, recommend a better-fit route for the accepted outcome with its practical trade-offs. Ask the specific question only when a material decision still needs user input; continue independent authorized work.

Follow `SKILL.md` for authorization before acting on the selected route.

## 3. Change boundaries, shared consumers and rollback

Apply the core target/effect boundary: classify the owner as **local, reused/shared or global** and identify **protected non-targets**.

1. **Find the real owner:** page/template/block/form instance and ID, supported plugin setting, CSS/JS selector, PHP hook, option, API or data model. Inspect only relevant consumers/dependencies: Synced Patterns, shared headers/navigation/templates and forms, theme tokens, broad selectors/events, plugin-wide options, hooks and data users.
2. **Isolate first:** prefer instance-specific form settings, page/component-prefixed selectors, registered block styles and conditional hooks keyed to actual target IDs/context. Avoid broad CSS selectors, global handlers or plugin-wide configuration for a local request. Don't duplicate or fork healthy shared code needlessly; preserve deliberate reuse.
3. **For genuine shared/global changes:** enumerate consumers and their expected effects, distinguish intended from forbidden impact, check whether expanded scope needs approval, and capture current identity plus practical revision/rollback route **before** mutation when available. If an isolated change is impossible, surface the actual coupling/trade-off rather than silently changing extra surfaces.
4. **Verify before/after as applicable:** before a consequential shared/global effect, check the target and **representative at-risk non-target consumers** in a safe available draft/staging preview. Use isolation if saving from an editor would already affect live consumers. After applying, verify affected pages, shared components, forms or callers, including responsive/locale/cache variants where material. Repair or roll back unintended changes while preserving intervening work. Never claim a consumer was verified without evidence.
5. **Document only lasting coupling:** in the established architecture record (e.g. `Site Architecture Profile`) or active task, record real owner, intended shared consumers, protected targets, choice/rollback/verification evidence. Do not create a separate worklog for each edit.

## 4. Existing-site impact and code placement

For an authorized ownership migration inspect dependencies, compatibility and reversibility before switching. Prefer WordPress data APIs over raw SQL where fit.

**Assets:** distinguish Editor UI, editable block content and frontend. Use the active owner: block metadata for block-specific assets, `enqueue_block_editor_assets` for editor controls, `enqueue_block_assets` for block content in editor/frontend, or supported theme/per-block styles (`wp_enqueue_block_style`) and frontend-only loading (`wp_enqueue_scripts`) as appropriate. Verify the installed editor/iframe behavior. Reuse handles/dependencies; avoid duplicate fonts/icons/libraries and unintended global loading. Do not assume inline `<script>` survives content handling. Check affected editor/frontend output, asset requests and relevant cache/minification variants. Measure before claiming a speed gain.

For storefront templates verify applicable product/variation and archive/search contexts: dynamic data, filters, sorting, pagination and empty/unavailable states. Preserve catalog/query and purchase semantics. For WooCommerce extensions keep cart/price/stock/tax/shipping/order/payment rules server-authoritative and preserve accepted commerce behavior except authorized changes; validate changed checkout interactions and relevant server effects using safe available tests. For data extensions respect active storage/API contracts, including HPOS where applicable. Follow the core approval boundary for commerce operations.

## 5. Names and localization

Apply core naming defaults to pages/posts/CPTs/taxonomies/patterns/extensions. Use purpose-bearing maintainer titles (e.g. `Home — Hero`, not `Section 1`) and project-specific prefixes/namespaces, not WordPress/vendor-reserved prefixes.

For an approved URL/slug migration inspect inbound links, hierarchy, translation mapping and SEO; plan redirects and reference updates before renaming. Keep display labels localized. The English slug preference is a **maintainer naming default**, not a universal SEO rule; do not imply Google requires English URLs.

## 6. Custom plugin engineering contract

Only build a plugin when the decision above justifies it. Keep source, identifiers, filenames, comments and original translatable strings **English**, with WordPress i18n wrapping every user-facing string (including JavaScript where applicable). Use a readable English plugin slug as the exact `Text Domain` in code/header; provide `/languages` translations when needed, including Persian; implement locale/RTL behavior where relevant. Do not hardcode Persian into PHP as the sole UI language.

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

The example name/version are illustrative, not fixed defaults or compatibility claims. Add only accurate metadata (`Requires at least`, `Requires PHP`, `Requires Plugins`, `License`, `Plugin URI`) as applicable. For non-WordPress.org plugins, choose an appropriate documented `Update URI` to avoid unintended same-slug replacements when needed; don't invent an update server. Respect the distribution's licensing obligations.

Use plugin-specific namespaces or distinctive prefixes (for plain prefixes WordPress recommends four or more letters, preferably five; not generic `ach_`) for hooks, functions, classes, options, REST routes, assets, CSS and block identifiers. Design a modest, discoverable structure with clear responsibility; separate lifecycle/data/permissions from presentation where it matters, not through speculative frameworks. Cover activation/update/uninstall and safe data retention/removal only when relevant; make migrations backward-compatible and reversible when possible. Document setup, settings and recovery instructions proportionally.

Apply the core custom PHP/REST safety contract to the actual implementation and verify it. Test against actual supported PHP/WordPress versions; use focused automated/integration tests when behavior warrants them. Check translation extraction and representative RTL/Persian rendering when available. Never claim tests or compatibility not verified.
