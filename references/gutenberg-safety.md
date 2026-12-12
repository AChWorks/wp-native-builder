# Gutenberg Composition, Serialization and Recovery

## Editable composition

For block-based pages/templates, preserve a meaningful block tree: use supported containers and descriptive labels in List View; keep independently maintained content and controls individually editable within the intended template/lock contract. Use Custom HTML only for justified gaps in supported blocks, not as a whole-page shortcut or serialization workaround. Group or split custom sections at meaningful edit boundaries, avoiding arbitrary fragments and unnecessary nesting. Use the [implementation reference](implementation-decisions.md) for reusable structure and style placement.

## Registered block contracts

Saved block markup is a **serialization contract**. For static blocks the editor recreates expected saved output from attributes and may invalidate mismatches.

For justified custom blocks, prefer `block.json` metadata and server registration with client registration as required by the supported editor contract. Choose static saved content or dynamic rendering (or supported hybrid) by data freshness, editability and fallback needs; align attributes, supports, save/render and editor/frontend assets with the installed version. When changing existing saved output or attributes, retain a compatible upgrade path (e.g. supported block deprecations/migrations; deprecations are not a sequential chain) and validate representative previously saved instances as well as new ones. Do not force a new block solely to work around an invalid serialization.

## Write-path preference

Use a registered block-aware editor/API operation -> supported Pattern/template operation -> raw serialization **only if no safer route exists and current block contract is known**.

Before writing, verify WordPress/the current editor or builder owns the surface, the block is registered/available when inspectable, and the needed structure fits supported attributes/inner blocks/settings.

If raw block markup is unavoidable:

- Match the **current registered block's** delimiters, attribute shape and saved HTML; balance nested `<!-- wp:... -->` / `<!-- /wp:... -->` comments.
- Preserve required wrappers, `wp-block-*` and support-generated classes; don't inject attributes, extra wrapper nodes or children that the save routine cannot recreate.
- Do not mix unsupported arbitrary HTML into static/hybrid saved output. Dynamic blocks may store attributes/delimiters without frontend HTML; don't invent placeholders.
- Treat third-party/custom block serialization as version-sensitive; inspect real behavior/docs rather than guessing.
- Apply the main Skill's overwrite safeguards to current `post_content`. Change the smallest block/attribute set and preserve unknown blocks and concurrent edits.

## Proportional mandatory self-review

In the core pre-handoff static review check balanced delimiters, affected block structure and adjacent edits. For material composition, inspect the saved block tree and exercise representative intended editor operations (select, edit, move as applicable) when available; frontend fidelity alone does not establish editability. When available, parse -> reserialize and **compare affected block structure**. For save validity use the current registered block's save/validation behavior or editor verification. Resolve invalid/recovery warnings and material round-trip drift before claiming editor-validated readiness. Use rendering for appearance/interaction and readback for stored state. If no meaningful parser/editor validation route exists, report the limitation and prefer a safer block-aware/editor application path. A successful structural parse or frontend render alone cannot establish editor validity.

## Repair an invalid block narrowly

Find the exact block and expected-versus-stored difference using editor diagnostics where possible. Determine whether malformed attributes/source types, wrapper/class/style changes, manual markup changes, plugin/version drift or altered save behavior caused it. Preserve user data and unaffected blocks; repair using the current block contract, a supported recovery/conversion operation or a better true owner; then re-open/revalidate. Never flatten an entire page into Custom HTML for block repair unless the user explicitly accepts that ownership change **and** it is the better supported long-term mechanism; suppressing a warning is not a reason.
