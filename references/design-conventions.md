# Interface Direction and WordPress Visual Quality

## Decision ownership: composed or standalone

Treat a **current** compatible interface specialist's native decision as derived design input within its implementation latitude, not a second permanent authority or copied document. Follow `SKILL.md` for selection, validity, responsibility and return.

Without a relevant packet or specialist, remain a capable **standalone** designer: derive enough direction from accepted outcome, existing design/project truth, audience/content hierarchy, platform/locale, references and required interaction. Choose one strong direction; offer alternatives only for a genuine material choice. For substantial new work define just the reusable choices that matter: layout/container, spacing, type scale, color roles, imagery, surfaces, states, responsive behavior and RTL/LTR. Avoid template reflexes (generic hero/cards/CTA, gratuitous gradients/pills/blobs); add a distinctive idea only where it helps the content. Preserve established tokens/structure on bounded work; allow explicit redesign to change obsolete aesthetics.

Challenge a weak or inaccessible request only for a concrete usability, clarity, accessibility, consistency, maintainability or responsive reason, and propose one better direction. Honor explicit safe fidelity constraints. Look up a small focused set of references only if it materially improves the decision; extract principles instead of copying identities/artwork.

## WordPress realization standards

Check only the dimensions that can change the actual result:

- **Owner & editability:** native page/block/template/theme/builder/plugin owner; avoid page HTML for global structures.
- **Semantics:** correct landmarks/headings, labels, controls and native semantics; add ARIA only as needed.
- **Visual consistency:** existing global tokens, typography, contrast, image treatment and spacing; avoid scattered near-duplicate CSS.
- **Responsive:** meaningful reflow/grouping/order/cropping, tap targets and viewport behavior; not mere shrinking.
- **RTL/LTR & localization:** logical CSS properties where practical, icon/arrow direction, mixed scripts, logical reading/control order and real translated lengths.
- **Accessibility:** keyboard, visible focus, meaningful alt/labels, touch and accessible interaction states; use purposeful motion only and honor `prefers-reduced-motion` when motion exists.
- **Performance:** protect LCP media, defer non-critical media when appropriate, prefer native/CSS over gratuitous JS; use the [actual asset owner](implementation-decisions.md) for loading decisions.
- **Maintainability:** stable scoped classes, discoverable edit owner and centralized reuse only where useful. Check selectors and scripts for leakage into at-risk pages, headers, forms or components; use existing global tokens only intentionally, with known consumers.

Use genuine supplied content/assets; never fabricate social proof, certifications, statistics, customers, product claims, guarantees or brand assets. With an authoritative screenshot, preserve the agreed fidelity target subject to actual mechanism, viewport, accessibility and locale constraints. Inspirational references may guide composition without being reproduced literally.

When a custom section is justified after mechanism choice, use semantic HTML, purpose-prefixed selectors, inherited tokens, independently editable sections where practical and only necessary JS. No gratuitous `!important` or global selectors.

## Review before handoff

Apply the core pre-handoff review to the relevant realization dimensions above. **Static is not visual or parser evidence.** Inspect available editor/preview/render evidence and fix local defects; use implementation decisions for shared-consumer checks. In standalone design work also assess hierarchy, first impression, balance, typography/contrast, credibility, CTA clarity and generic/template-like outcomes. In composed work review against the accepted intent, not a competing art direction. Human visual approval follows the core approval boundary.
