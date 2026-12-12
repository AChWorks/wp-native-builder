# Project Brief, Documentation and Multi-step Workflow

## 1. Establish project intent once

Before material design/build, reuse the established assignment and accepted project specification/Brief, then resolve **every materially applicable** brief domain still missing for the assigned outcome as **known, delegated, safely inferred or N/A**. Within another owner's workstream, return material out-of-assignment gaps to that owner; do not restart project intake. In the accepted Brief distinguish confirmed user requirements from explicitly delegated choices and provisional inferences; never attribute delegated or inferred decisions to the user. Ask gaps in short plain-language batches without an arbitrary question quota or WordPress jargon. Do not build a slice whose material purpose/architecture/constraints remain unresolved; continue independent work. Don't invent a new `DRAFT/READY` state.

Use the following headings for a new canonical Project Brief (combine adjacent headings only if meaning remains clear):

| Domain | Capture when material |
|---|---|
| Purpose & Outcomes | Why the site exists; desired changes |
| Audience | Users, needs, trust and key journeys |
| Scope & Non-goals | Deliverables, surfaces, exclusions, launch boundary |
| Content & Primary Actions | Messages, CTAs, content ownership, languages/RTL |
| Brand & Design | Identity, references, fidelity, constraints |
| Functional Requirements | Forms, search/filtering, booking, memberships/accounts, commerce, integrations and critical interactions when relevant |
| Site Architecture | Existing stack, content/data and global ownership |
| Technical Constraints | Hosting, runtime/browser/device compatibility, licensing/dependencies and applicable privacy/legal limits |
| Quality Constraints | Accessibility, responsive, SEO, relevant performance |
| Governance & Delivery | Reviewers, draft/live gates, ongoing maintenance |
| Success Criteria | Observable acceptance and completion signals |

Keep **one canonical Brief per distinct project**, not one for the entire WordPress site; an accepted specification with equivalent intent satisfies it. Reuse `Project Foundation` / `project-foundation` only for the **same bound project**. With an authorized Workspace or user-supplied durable project location, maintain the existing owner or create a Brief only for a distinct project that needs one; use the [storage procedure](workspace-memory.md) for identity, reuse and late persistence. Without durable storage, use session context without promising cross-chat recovery. The Brief is not a task log, inventory or live snapshot.

Keep a settled brief out of routine work. If a change would alter accepted purpose, audience, scope, non-goals or quality/success constraints and was not explicitly directed, explain its impact and consult the owner before updating the brief.

## 2. Documentation architecture: one owner per fact

Use a **small, navigable set of canonical documents**; reuse equivalents and create only for recurring decisions/recovery. Each owns one domain and links, rather than duplicates, others:

| Canonical document | Ownership and when useful |
|---|---|
| `Project Brief` | Stable project intent, scope, non-goals and success criteria (reuse the established equivalent) |
| `Site Architecture Profile` | Verified site ID and theme/editor/builder (classic/hybrid/block); real header/footer/navigation/template and page-content owners; reusable Patterns, forms/commerce/CPT/data/API and custom-code location/prefix; shared consumers and key dependencies, only when relevant (live state remains authoritative) |
| `Information Architecture` | Page hierarchy, navigation, URL strategy and content relationships across surfaces |
| `Design Direction` | Accepted reusable layout, typography, tokens, interaction, responsive and RTL principles |
| `Content/Data Model` | CPT, taxonomy, fields, relationships, editorial/data rules |
| Scoped decision/operational note | Only for lasting cross-task rationale or non-obvious maintenance/rollback procedures not owned above |
| Tasks | Current actionable goal, acceptance, owner/target, blocker, review and delivery state—not durable product doctrine |

For substantive docs record as relevant: **scope, accepted facts vs delegated/inferred decisions, evidence/verification freshness, exact site/surface, dependencies, intentional shared consumers, protected non-targets, links, edit owner and constraints**. Distinguish confirmed facts from proposals/unknowns; never copy live data, secrets or customer/payment records.

**Navigation:** Use stable names/keys and task-to-doc links. Add one Project Map/index only when discovery is otherwise hard; link owners, never mirror content/backlog. De-emphasize obsolete drafts safely without erasing accepted decisions.

**Update discipline:** Change only the owning artifact: scope -> Brief; technical ownership -> Architecture; shared tokens -> Design Direction; pending work -> task. Repair stale links/contradictions during recovery.

## 3. Task semantics and proportional execution

Reuse the established assigned Issue/task and its state contract. Create a task only when acceptance, dependency, delivery/review state or future continuation needs a distinct owner; not per block, trivial edit or chat. Give it a purpose/surface/outcome title. For fresh-chat continuation retain **only applicable**: explicit durable project/site identity (a site may host several projects); outcome/acceptance; exact target and protected non-targets; governing doc/live-object links and revision evidence; dependency/blocker; Progress/Review/Delivery; required approval; last verified evidence and **next safe action**.

When WP Native Builder owns the task model, use the following semantics; otherwise map evidence to the established owner's actual contract without adding parallel states.

| Dimension | Values |
|---|---|
| Progress | `todo`, `in_progress`, `blocked`, `done` |
| Review | `not_required`, `pending`, `changes_requested`, `approved` |
| Delivery | `not_applicable`, `draft_preview`, `live` |

Dimensions are independent: `done` is not `approved`, and `approved` is not `live`. Record the reviewed artifact and approved effect with the existing evidence. Design approval, a code review and authorization to publish can cover different effects. `not_applicable` means no established draft/live delivery state, **not** that publication is never intended. Capture intended delivery in the task's goal/acceptance. Set `draft_preview` only for a real preview and `live` only for established/verified delivery.

After brief readiness, choose enough architecture and a coherent high-value slice to build; do not over-plan. For material visual review, fix clear local implementation defects before presenting a preview and record review/delivery state on applicable evidence (using the owner's actual contract). Where the above semantics apply, set Review=`pending` if human review is needed and revise on `changes_requested`. Examples: implemented awaiting visual review = Progress=`done`, Review=`pending`, Delivery=`draft_preview` when a real preview exists; approval changes Review to `approved` but not Delivery to `live` until live delivery is verified. Don't force this cycle on a small edit or duplicate confirmation when exact authorization suffices. Specialist selection and return to a project owner follow `SKILL.md`, never a task-state transition.

## 4. Recovery, continuity and completion

Use [workspace-memory.md](workspace-memory.md) for discovery, progressive recovery, duplicate-safe creation and guarded writes. It owns the recovery procedure for Workspace and user-supplied durable project records.

After a meaningful step, ensure the task recovery facts above remain available from their owning records. Persist authorized changes only at those owners; otherwise return the missing evidence/decision to the established owner.

For full-site launch, verify only applicable end-to-end concerns (navigation/content, key flows/forms, links/assets, accessibility/RTL/responsive, indexing-facing setup, material performance, publication and live evidence); task completion alone does not prove launch. After delivery leave durable decisions and genuine open work discoverable, not a history dump.
