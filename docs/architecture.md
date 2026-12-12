# WP Native Builder architecture

This is the concise runtime and rule-ownership overview. Stable product requirements live in [`MASTER-SPEC.md`](../MASTER-SPEC.md); persistent Workspace architecture lives in [`PROJECT-WORKSPACE-ARCHITECTURE.md`](PROJECT-WORKSPACE-ARCHITECTURE.md); regression scenarios live in [`BEHAVIOR-EVALS.md`](BEHAVIOR-EVALS.md).

## Runtime structure

The installable runtime is `SKILL.md`, `agents/openai.yaml` and five directly routed `references/` files, as shown in the [README](../README.md). Repository specifications, test scripts and scenarios remain outside the package. Routing is additive and decision-triggered; reuse current guidance and revisit only for a material gap or change. Assigned multi-surface work does not load project/storage procedures merely because of size.

## Rule ownership

| Runtime source | Owns |
|---|---|
| `SKILL.md` | trigger/routing, universal control loop, source authority, established project ownership, capability-based specialist selection/reuse/return, universal review/approval/safety and naming defaults |
| `references/project-workflow.md` | Project Brief, linked domain documents, navigation and task state |
| `references/implementation-decisions.md` | Mechanism and local/shared/global change boundaries, consumer isolation, detailed naming/URL migration, plugin i18n/author metadata, rollback |
| `references/gutenberg-safety.md` | Gutenberg serialization contract, invalid-block diagnosis, block-specific validation |
| `references/design-conventions.md` | WordPress-side interface realization quality and proportional standalone design fallback; it never becomes a competing interface-decision owner when a compatible specialist owns that judgment |
| `references/workspace-memory.md` | Backend-neutral project recovery (Workspace/repository), duplicate avoidance, guarded writes and fallback |
| `agents/openai.yaml` | ChatGPT-facing metadata |

References may state that another domain also applies, but they do not become a second owner of that domain's policy.

## Project truth model

A Project Brief or equivalent accepted specification is canonical **per distinct project**, even when multiple projects share a site. Assigned WordPress work reuses the established project and task owners. Linked domain records own long-lived architecture/IA/design/data decisions; a durable task owns progress, gates and next action; live WordPress owns actual current site objects. Never create duplicate truth owners just for navigation.

The exact architecture and storage limits are in [PROJECT-WORKSPACE-ARCHITECTURE.md](PROJECT-WORKSPACE-ARCHITECTURE.md).

## Mechanism-first architecture

Resolve the supported WordPress owner before selecting an execution route. `SKILL.md` owns target binding across routes and approval checks. `references/implementation-decisions.md` owns WordPress mechanism selection and shared impact.

## Review architecture

Proportionate static review precedes handoff of proposed or implemented WordPress work; applicable preview, editor/parser and live evidence are separate. The core owns consultation and role selection; design conventions owns WordPress-side visual realization, not a competing specialist decision.

## Local, reused and global change boundaries

The effect of saving a shared owner determines when preview and approval checks apply. `references/implementation-decisions.md` owns consumer isolation and verification.

## Workspace architecture

Durable source owners can be Workspace, a repository/Issue or a project folder. Bind exact project/site, use guarded writes, distinguish read-only recovery from new persistence and reverify relevant live WordPress. `references/workspace-memory.md` owns the operational procedure; [PROJECT-WORKSPACE-ARCHITECTURE.md](PROJECT-WORKSPACE-ARCHITECTURE.md) explains storage limits and data ownership.


## External practice evidence

These official references support **specific technical mechanisms**, not a fixed technology stack or a promise of model-level performance: WordPress [Site Editor template precedence](https://developer.wordpress.org/themes/templates/templates/) and [template parts](https://developer.wordpress.org/themes/templates/template-parts/), [Global Settings and Styles hierarchy](https://developer.wordpress.org/themes/core-concepts/global-settings-and-styles/), [block-type CSS scope](https://developer.wordpress.org/news/2023/04/per-block-css-with-theme-json/), [List View](https://wordpress.org/documentation/article/list-view/), [Gutenberg block validation](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-edit-save/), [block metadata](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-metadata/), [variations](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-variations/), [deprecations](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-deprecation/), [editor asset scope](https://developer.wordpress.org/block-editor/how-to-guides/enqueueing-assets-in-the-editor/), [Block Bindings/Pattern Overrides](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-bindings/), [plugin metadata](https://developer.wordpress.org/plugins/plugin-basics/header-requirements/) and [naming/architecture practices](https://developer.wordpress.org/plugins/plugin-basics/best-practices/), [REST permissions](https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/), WooCommerce [single product templates](https://woocommerce.com/document/woocommerce-store-editing/customizing-product-pages/), [shop/archive query and filters](https://developer.woocommerce.com/docs/theming/block-theme-development/shop-and-archive-page-theming/), [HPOS](https://developer.woocommerce.com/docs/features/orders/high-performance-order-storage/), [Cart/Checkout extensibility](https://developer.woocommerce.com/docs/block-development/extensible-blocks/cart-and-checkout-blocks/) and [hook alternatives](https://developer.woocommerce.com/docs/block-development/reference/hooks/hook-alternatives/), and OWASP [untrusted retrieved content](https://genai.owasp.org/llmrisk/llm01-prompt-injection/). Google's [URL language guidance](https://developers.google.com/search/docs/crawling-indexing/url-structure) does not require English slugs; that preference is a project convention. Verify current installed versions and supported features when these differences matter.

## Packaging boundary

Only the seven runtime files under `SKILL.md`, `agents/`, and `references/` are packaged as `skill.zip`. Repository docs remain outside the Skill package. The public release asset must correspond to the tagged/integrated runtime revision. CI may upload an exact seven-file `skill.zip` candidate for review, but that artifact is not a public Release.
