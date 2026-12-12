# Gutenberg Serialization and Recovery

Saved block markup is a **serialization contract**. For static blocks the editor recreates expected saved output from attributes and may invalidate mismatches.

For justified custom blocks, prefer supported registration with `block.json` metadata and the actual server/client registration contract. Choose static saved content or dynamic rendering (or supported hybrid) by data freshness, editability and fallback needs; align attributes, supports, save/render and editor/frontend assets with the installed version. When changing existing saved output or attributes, retain a compatible upgrade path (e.g. supported block deprecations/migrations) and validate representative previously saved instances as well as new ones. Do not force a new block solely to work around an invalid serialization.

## Write-path preference

Use a registered block-aware editor/API operation -> supported Pattern/template operation -> raw serialization **only if no safer route exists and current block contract is known**. `core/html` is for intentionally freeform, page-local content when native/theme/builder/plugin blocks cannot express the need cleanly; never use it merely to bypass serialization problems.

Before writing, verify WordPress/the current editor or builder owns the surface, the block is registered/available when inspectable, and the needed structure fits supported attributes/inner blocks/settings. Global or reusable content belongs in Pattern/Synced Pattern/template mechanisms, not replicated Custom HTML.

If raw block markup is unavoidable:

- Match the **current registered block's** delimiters, attribute shape and saved HTML; balance nested `<!-- wp:... -->` / `<!-- /wp:... -->` comments.
- Preserve required wrappers, `wp-block-*` and support-generated classes; don't inject attributes, extra wrapper nodes or children that the save routine cannot recreate.
- Do not mix unsupported arbitrary HTML into static/hybrid saved output. Dynamic blocks may store attributes/delimiters without frontend HTML; don't invent placeholders.
- Treat third-party/custom block serialization as version-sensitive; inspect real behavior/docs rather than guessing.
- Apply the main Skill's overwrite safeguards to current `post_content`. Change the smallest block/attribute set and preserve unknown blocks and concurrent edits.

## Proportional mandatory self-review

Before user handoff inspect ownership, balanced delimiters, affected structure and adjacent edits **statically**. When available, parse -> reserialize and **compare affected block structure**. For save validity use the current registered block's save/validation behavior or editor verification. Resolve invalid/recovery warnings and material round-trip drift before claiming editor-validated readiness. Use rendering for appearance/interaction and readback for stored state. If no meaningful parser/editor validation route exists, report the limitation and prefer a safer block-aware/editor application path. A successful structural parse or frontend render alone cannot establish editor validity.

## Repair an invalid block narrowly

Find the exact block and expected-versus-stored difference using editor diagnostics where possible. Determine whether malformed attributes/source types, wrapper/class/style changes, manual markup changes, plugin/version drift or altered save behavior caused it. Preserve user data and unaffected blocks; repair using the current block contract, a supported recovery/conversion operation or a better true owner; then re-open/revalidate. Never flatten an entire page into Custom HTML for block repair unless the user explicitly accepts that ownership change **and** it is the better supported long-term mechanism; suppressing a warning is not a reason.

If freeform HTML remains the correct owner, scope selectors, use accessible semantics, ensure responsive/RTL behavior and keep genuinely reusable behavior out of page-local markup. Follow implementation/design references when their separate triggers apply.
