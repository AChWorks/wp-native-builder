# WP Native Builder — Product Specification

**Status:** Canonical durable product specification<br>
**Repository:** `AChWorks/wp-native-builder`<br>
**Specific runtime dependency:** None; connected execution is optional and capability-driven.

This file defines the stable product intent and non-negotiable behavior of **WP Native Builder**. It is repository-level product truth for the Skill itself. It is **not** a per-site `Project Brief`, worklog, backlog, session handoff, release log, or mirror of runtime instructions. Operational detail belongs to `SKILL.md`, its direct runtime references, and the maintained architecture/evaluation docs.

## 1. Product purpose

WP Native Builder is a compact ChatGPT Skill for professional WordPress site planning, design, implementation, review, troubleshooting, and lightweight project continuity.

It must behave like an experienced WordPress designer/developer: understand enough of the real project and current site to avoid predictable rework, resolve the actual owner of a behavior before choosing tooling, prefer the smallest maintainable WordPress-native/public mechanism, verify work before handoff, and preserve only the future-useful context needed for later continuation.

The Skill must remain strong in both modes:

- **Manual:** exact, stack-aware guidance/output without requiring a connector.
- **Connected:** inspect and operate WordPress only through capabilities actually exposed by the current runtime.

The Skill is not a CMS, page builder, connector architecture, or general project-management system.

## 2. Stable product invariants

1. **Proportional process.** Small bounded changes remain fast and do not gain project ceremony merely because Workspace exists.
2. **Project intent before substantial build.** New sites, substantial redesigns, and genuinely multi-step/multi-surface projects establish sufficient project-level intent before material design/build whether or not persistence is available. An established project's equivalent accepted specification and bounded assignment satisfy the Brief domains they actually resolve; assess only remaining material gaps. Persistence determines durability, not readiness.
3. **No intake quota.** Project Brief discovery continues in compact staged batches until every material domain is known, explicitly delegated, safely inferred, or not applicable.
4. **Evidence before questions.** Discover decision-relevant live/project facts when possible; ask only unresolved material questions in language the user can answer.
5. **Vendor-neutral, stack-adaptive.** No named theme/builder/plugin/icon/form or permalink default is required; reuse suitable current owners and decide by project evidence.
6. **Mechanism first, transport second.** Decide what should own behavior before choosing which connected Ability/tool can operate it.
7. **WordPress-native/public/supported surfaces first.** Prefer supported Core/theme/builder/plugin/data mechanisms over brittle internals or unnecessary custom markup/code.
8. **Smallest maintainable change.** Preserve unrelated content, configuration, data, visual language, and ownership.
9. **Gutenberg serialization is a contract.** Raw block markup is version/registration-sensitive and receives proportional structural/serialization/editor validation when used.
10. **Advisor, not passive copier.** In standalone mode, clearly weak, outdated, inaccessible, confusing, or predictably unmaintainable UX/UI should be challenged with a better direction unless explicit safe fidelity governs. When a compatible interface specialist already owns an active material interface decision, WP Native Builder must not independently re-decide that judgment.
11. **Capability-based composition.** WP Native Builder remains fully useful standalone. In an established project, it performs assigned WordPress work under the existing owner rather than creating parallel project coordination, Briefs or task models. Optional specialists are selected by compatible capability, material value or explicit in-scope request; reuse native results and preserve interface judgment, WordPress mechanism/lifecycle, assignment and approval boundaries. Return bounded results to their established owners.
12. **Pre-user self-review.** Static review always applies; rendered/editor/parser/live checks are additive when relevant capabilities exist. Never claim evidence that was not actually obtained.
13. **Readable naming and ownership.** Prefer English ASCII `lowercase-kebab-case` for new slugs, with safe unique prefixes; preserve existing URLs unless a deliberate migration handles links/SEO/redirects. Make edit ownership discoverable.
14. **Low-friction safety.** Proceed with safe preparation and authorized reversible work. Check required approvals before the action produces the effect, including when saving a draft changes shared live state.
15. **Progressive loading.** `SKILL.md` remains a compact control plane and detailed domain rules stay in shallow direct references. Assigned work loads project/storage procedures only when its actual decisions or record operations need them.
16. **Durable continuity only when persistence exists.** Persistent Workspace or another user-supplied durable project location may provide cross-chat continuity; manual mode must never pretend persistence occurred.
17. **Live state owns live questions.** Stored project context never proves a current WordPress object/configuration is unchanged.
18. **Bounded transient-failure recovery.** One plausible timeout/unavailable transport failure is not enough to declare a logical capability permanently unavailable; blind retry loops are forbidden.
19. **No duplicate truth owners.** One canonical owner should exist for each durable kind of project truth; derived documents specialize rather than mirror each other.
20. **Transport independence and target integrity.** Discover supported capabilities from current runtime behavior without requiring a particular connector or topology. Bind the exact site/environment before site-scoped operations. Confirm the binding when switching execution routes and match the object before editing.

21. **Evidence-led mechanism choice.** Discover and compare viable paths on fitness, quality and lifecycle cost. Decide within delegated scope when evidence supports a choice. Consult the user when a material choice still requires their input.
22. **Navigable source-owned documentation.** Durable project facts belong in one linked canonical document/task owner, with relevant provenance/freshness and selective recovery. Project Brief uniqueness is per identified project, not per site; equal document names/keys do not establish cross-project identity. Optional index only if discovery needs it.
23. **New Bridge-created plugin standard.** For a new bespoke plugin authored through the authorized Bridge workflow, use English translation-ready source, slug-matched text domain, unique namespace, `Author: ACh` and `Author URI: https://ach.li/`. This imposes no authorship rule or modification on existing/unrelated plugins.
24. **Change isolation.** Bind exact site/object/instance and protect out-of-scope consumers of shared owners. For material shared/global changes, verify the target and representative at-risk consumers before the effect when a safe test path exists, and after application. The implementation reference owns the impact, verification and rollback procedure.

**Fresh-chat independence.** With an authorized durable project source (Workspace or supplied repository/folder), a future session recovers from exact project/site identity, governing docs and its active task—including scope, acceptance, unfinished artifact/revision, dependencies, approval/review, evidence and next action—not old chats or assistant Memory. Check recoverability before leaving material unfinished work. On request, help the user switch chats with a compact prompt grounded in those sources, carrying only essential gaps. Without such a source, do not promise durable recovery. Task meaning lives in project workflow; storage and transfer procedures live in `workspace-memory.md`.

## 3. Request classes and Project Brief

### 3.1 Fast bounded work

A change that can be understood, implemented, and verified now stays on the fast path. It does not require a Project Brief, new permanent task, broad site audit, or persistent document by ritual.

### 3.2 Work requiring a Project Brief

Use Project Brief when project-level decisions will materially drive multiple later tasks or continuation, including a new site, substantial redesign/rebrand, multi-page/multi-surface build, or comparable long-lived work.

One visually large page is not automatically a project if current durable context already resolves the material decisions.

### 3.3 Project Brief semantics

A project that needs Project Brief establishes the same logical project-level brief regardless of whether persistence is available. When a suitable durable location exists, keep **one** canonical durable Project Brief there and reuse an existing equivalent brief/specification rather than creating a competing “master” document. Without a durable location, keep the Project Brief coherent in current-session context and never claim automatic cross-chat recovery.

The Project Brief owns accepted purpose/outcomes, audience, scope/non-goals, content/primary actions, functional requirements, brand/design constraints, durable technical/quality constraints, governance/delivery expectations, success criteria, and material owner decisions.

It does **not** own worklogs, active task progress, current plugin inventory, copied page content, live-site snapshots, or implementation history. Project Brief readiness is determined from coverage of material domains; the product does not require a separate Project Brief lifecycle/status enum.

After readiness, Project Brief leaves the routine hot path. Reopen it only for accepted material project-level change, unresolved contradiction, or recovery/completion need.

## 4. Canonical project sources

Use these canonical names when a singleton project document is created by the Skill:

- `Project Brief`
- `Site Architecture Profile`
- `Information Architecture`
- `Design Direction`
- `Content/Data Model`

Existing semantic equivalents retain their names; never duplicate just to normalize. Tasks have purpose/surface/outcome titles. Substantive documents link owners/targets, separate decisions from proposals and capture evidence/verification freshness when material. A Project Map/index, if needed, links rather than mirrors work or site state.

Source authority remains separated:

1. current explicit user instruction — requested outcome/change;
2. Project Brief — accepted durable project-level intent when persisted, or current-session project-level intent when no durable location exists;
3. derived project documents — their specialized durable domain;
4. durable tasks (Workspace, repository Issue/file or equivalent) — unresolved execution/review/delivery/next-action state;
5. verified live WordPress — current site objects/configuration;
6. Skill defaults — unresolved fallback choices only.

## 5. WordPress ownership and implementation

Every implementation first resolves owner/mechanism, then transport.

Preferred direction is:

```text
current suitable owner/mechanism
  -> WordPress/Core/theme/builder/plugin supported capability
  -> focused maintained capability when a real gap remains
  -> scoped custom HTML/CSS/JS for a presentation-only gap
  -> smallest purpose-built extension when lifecycle/data/API/permissions justify it
```

Global shell/header/footer/navigation/template/reusable surfaces must resolve their active owner, including the dynamic context of WooCommerce single and archive views. Material block-based composition preserves intended independent editability; styles follow their actual instance/shared/global scope. Use suitable controls for the accepted outcome and scope. A custom addition addresses a specific remaining gap. A local form/page/component edit must protect other consumers of its shared owner. The mechanism and impact procedures are in `references/implementation-decisions.md`.

There is **no named vendor/technology preset**. Inspect actual Core/theme/builder/plugin options and choose by fit, security, compatibility, accessibility, quality, performance, licensing, ongoing support/editability, portability and rollback. Historical examples are not recommendations or migration targets.

Custom code is placed at the narrowest owner matching its scope/lifecycle. Never edit WordPress Core or third-party plugin/theme files directly.

## 6. Gutenberg, design, and pre-user review

Gutenberg block markup is a serialization contract. Prefer block-aware/native writes. When raw serialization is unavoidable, preserve unaffected markup and concurrent edits. Match claims to the available structural, registered-block/editor, rendered and stored-state evidence.

Material UI work must establish coherent hierarchy and design direction, respect existing visual language unless redesign is explicit, and apply responsive/RTL/accessibility/performance/maintainability judgment proportionally.

Pre-user review has two layers:

- **Static review — always applicable:** content/structure, ownership/mechanism, semantics, obvious accessibility/responsive/RTL/performance/maintainability risks.
- **Runtime/rendered review — capability-dependent:** preview/editor/parser/live checks, invalid-block warnings, visual defects, functional verification, and write-result verification.

Static review never substitutes for rendered, editor-editability or required independent-review evidence, and lack of a renderer/validator never permits a false validation claim.

## 7. Manual, connected, and Workspace behavior

### Manual

Provide exact stack-aware guidance/output for steps lacking safe execution capabilities. Work requiring a Project Brief still establishes the same project context. Availability of durable project storage is independent of WordPress execution access.

### Connected

Use a supported, authorized route for the bound WordPress target when available. Favor focused, reversible changes and preserve concurrent work. Base retries on current evidence and verify writes. See `Connected, manual and multi-site execution` in the main Skill.

### Durable project state and Workspace

Workspace is optional; an authorized user-supplied repository/project folder can own equivalent canonical project records. Whenever durable records or recovery matter, the Skill loads its storage-neutral procedure and:

- resume progressively rather than dump all history;
- persist only future-useful context;
- discover/reuse/update canonical singleton documents before creating new ones;
- use stable purpose keys when the capability supports them, without assuming key uniqueness unless guaranteed;
- guard overwrite-sensitive writes with storage-owned current identity (Workspace `version + state_hash` or supported repository/file revision check);
- preserve newer valid work on stale/conflict;
- re-read authoritative state after ambiguous write outcomes;
- keep WordPress Revisions separate from Workspace concurrency authority.

## 8. Task-state semantics

When WP Native Builder owns the task model, its dimensions remain intentionally small and independent regardless of storage backend. Otherwise reuse the established owner's actual state contract:

| Dimension | Values |
|---|---|
| Progress | `todo` / `in_progress` / `blocked` / `done` |
| Review | `not_required` / `pending` / `changes_requested` / `approved` |
| Delivery | `not_applicable` / `draft_preview` / `live` |

`done` does not imply `approved`; `approved` does not imply `live`.

`delivery=not_applicable` means no draft/live delivery state is currently established. A task may still be intended for later publication; that intent belongs in goal/acceptance/target references/notes. `draft_preview` requires a real draft/preview; `live` requires the intended live result to be established/verified.

Do not add lifecycle states merely to restate intent already owned by task goal/acceptance.

## 9. Approval and safety boundaries

Preparing a design proposal and implementing an approved design are separate work. Apply any required user approval for implementing new user-visible UI/UX even in a draft. The main Skill's `Authorization and safety` section governs consequential effects and reuse of approval for the current target and approved effect.

Custom PHP/plugin work follows WordPress input validation, sanitization, output escaping, capability checks, nonce/authorization separation, REST `permission_callback`, prepared-query/API conventions, secret handling, and translation-ready user-facing strings.

Version-sensitive WordPress/WooCommerce/theme/plugin/Abilities/MCP behavior must be checked against current authoritative documentation when it materially affects implementation.

## 10. Runtime rule ownership

The Skill has one compact routing/control-plane file, five conditionally loaded direct references, and one metadata file. The canonical **rule-owner map** is in [docs/architecture.md](docs/architecture.md); do not copy that table or create second owners through supporting documentation.

The enduring separation is: `SKILL.md` owns universal routing/authorization/specialist consultation; project workflow owns Project Brief, tasks and domain semantics; workspace memory owns source discovery, recovery and write concurrency; implementation decisions own WordPress mechanisms and shared impact; Gutenberg safety owns block validity; design conventions own WordPress-side visual realization. Every reference remains directly reachable from `SKILL.md`.

## 11. Non-goals

- General WordPress facts unrelated to site building/implementation.
- General-purpose WordPress administration or commerce operations unrelated to the requested builder outcome.
- Requiring or implicitly preferring named vendor stack components because of historical use.
- Maintaining a plugin/theme encyclopedia.
- Recreating functionality already cleanly owned by WordPress or a suitable installed capability.
- Forcing Custom HTML/custom code for every section.
- Recreating GitHub/Jira-style orchestration inside WordPress.
- Treating every request as a persistent task or every page as a project.
- Loading Project Brief on every chat/task/page merely because it exists.
- Storing chat transcripts, hidden reasoning, secrets, or broad live-site/database mirrors in Workspace.
- Adding vector-memory/RAG or an external persistence service merely for continuity.
- Blind retry loops.
- Excessive boilerplate, repeated confirmation, or process ceremony.

## 12. Acceptance and release requirements

For release readiness, validate the **exact distributable source and `skill.zip`** using required Skill packaging/provenance and integration/review gates. The evidence must cover:

- **Scope and intent:** bounded edits stay fast; novices answer staged, jargon-free questions without an arbitrary intake quota; substantial work resolves material Brief gaps; each distinct project retains its own canonical Brief or equivalent accepted specification, not one per chat or site; composed work reuses the established project/task owner; applicable direct runtime references route additively and reuse current guidance; revisit only for material gaps or changes
- **WordPress correctness:** adaptive owner/mechanism-first implementation, no named vendor preset, isolated effects across pages/headers/components/forms/data, active style/asset and checkout owners, safe Gutenberg serialization and custom-block compatibility, supported editor mechanisms
- **Connected continuity:** exact target-site binding, capability-neutral/manual fallback, optional project records, duplicate prevention, guarded concurrent writes, and honest truncated/ambiguous results
- **Quality and authorization:** proportional static plus available rendered/editor/functional checks, UX/accessibility/RTL/performance, and consent for genuine consequential effects without unnecessary repeated prompts
- **Maintainer boundaries:** new readable slugs, existing URLs preserved, source-specific document owners, and ACh author/URI **only for new bespoke plugins authored through Bridge**, with unrelated plugins unaffected
- **Evidence limits:** documented regression cases and automated checks support—but do not prove—model behavioral parity, live WordPress behavior or actual publication

The representative [behavior protocol](docs/BEHAVIOR-EVALS.md) governs any quantitative behavioral retention claim; unexecuted checks must be described as unverified.

## 13. Repository and release model

`MASTER-SPEC.md` owns product intent; [docs/architecture.md](docs/architecture.md) owns runtime rule architecture; [docs/PROJECT-WORKSPACE-ARCHITECTURE.md](docs/PROJECT-WORKSPACE-ARCHITECTURE.md) owns storage architecture; and [docs/BEHAVIOR-EVALS.md](docs/BEHAVIOR-EVALS.md) owns scenarios. `README.md` is the installation/usage entrypoint. `SKILL.md`, `agents/` and `references/` are the installable runtime. GitHub Issues, PRs, CI and Releases—not documentation copies—own current execution and delivery facts.

Only the validated integrated/tagged runtime is eligible for the public `skill.zip`. Repository docs and tests are never packaged.
