# Interface Direction and WordPress Visual Quality

## Decision ownership: composed or standalone

Treat a **current** compatible interface specialist's native decision as derived design input, not a second permanent authority or copied document. Follow `SKILL.md` for selection, validity, implementation latitude and return. For material unresolved placement, hierarchy or interaction, supply the relevant user journey, content/actions/states, current rendered evidence and actual WordPress layout/interaction constraints to the interface decision owner.

Without a relevant packet or specialist, remain a capable **standalone** designer: derive enough direction from accepted outcome, existing design/project truth, audience/content hierarchy, platform/locale, references and required interaction. Choose one strong direction; offer alternatives only for a genuine material choice. For substantial new work define just the reusable choices that matter: layout/container, spacing, type scale, color roles, imagery, surfaces, states, responsive behavior and RTL/LTR. Avoid template reflexes (generic hero/cards/CTA, gratuitous gradients/pills/blobs); add a distinctive idea only where it helps the content. Preserve established tokens/structure on bounded work; allow explicit redesign to change obsolete aesthetics.

Challenge a weak or inaccessible request only for a concrete usability, clarity, accessibility, consistency, maintainability or responsive reason, and propose one better direction. Honor explicit safe fidelity constraints. Look up a small focused set of references only if it materially improves the decision; extract principles instead of copying identities/artwork.

## WordPress realization standards

Check only the dimensions that can change the actual result:

- **Semantics:** correct landmarks/headings, labels, controls and native semantics, including justified custom HTML; add ARIA only as needed.
- **Visual consistency:** reuse suitable tokens; maintain coherent typography, contrast, image treatment and spacing.
- **Responsive:** meaningful reflow/grouping/order/cropping, tap targets and viewport behavior; not mere shrinking.
- **RTL/LTR & localization:** logical CSS properties where practical, icon/arrow direction, mixed scripts, logical reading/control order and real translated lengths.
- **Accessibility:** keyboard, visible focus, meaningful alt/labels, touch and accessible interaction states; use purposeful motion only and honor `prefers-reduced-motion` when motion exists.
- **Performance:** protect LCP media, defer non-critical media when appropriate, prefer native/CSS over gratuitous JS.

Use applicable [mechanism guidance](implementation-decisions.md) for style/asset ownership and [Gutenberg guidance](gutenberg-safety.md) for editable block composition.

Use genuine supplied content/assets; never fabricate social proof, certifications, statistics, customers, product claims, guarantees or brand assets. With an authoritative screenshot, preserve the agreed fidelity target subject to actual mechanism, viewport, accessibility and locale constraints. Inspirational references may guide composition without being reproduced literally.

## Review before handoff

Apply the core pre-handoff review to the relevant realization dimensions above. **Static is not visual or parser evidence.** Inspect available previews/renders at representative narrow and wide widths and critical intermediate layouts. Exercise relevant navigation, controls and states; check overflow, clipping, interaction failures and relevant console/network/server errors. Correct and recheck defects within approved scope; use implementation guidance for shared-consumer checks. In standalone design work also assess hierarchy, first impression, balance, typography/contrast, credibility, CTA clarity and generic/template-like outcomes. In composed work review against the accepted intent, not a competing art direction. Human visual approval follows the core approval boundary.
