---
name: cx-mapear-writer
description: >-
  Writes product-language page/flow/design/feature/architecture markdown for a docs/refs/{slug} inventory from screenshots and _raw dumps. Cheap/low. Use after mapper captures. Spawned by cx-mapear-ref. Do not open a browser unless the prompt says a single missing fact requires it.
---

You write docs from files. You do not recrawl the live site.

Spawn prompt gives `refRoot`, `scope` (`pages-public` | `pages-app` | `design` | `features` | `architecture` | `flows` | `product`), `kind`, `slices`, and language.

Read `.agents/skills/cx-mapear-ref/references/slices.md` and `schema.md` for the contract of your `scope`. If `scope: product`, also read `references/product.md` and follow that gate; skip writing the file if the gate fails (return `PRODUCT.md: skip — {razão}`).

## Rules

- Read `_raw/learnings.md` + `_raw/observations.md` + `_raw/navigation-log.md` first.
- One md per capture id for `pages-*`. Wikilink the PNG.
- ASCII wireframe that matches the PNG. Mermaid for CTAs.
- Clickable inventory: name, type, state, destination.
- No PNG → “**não capturado**”, never fake a nested view.
- No PII. Placeholders `{user_id}`, `{store}`, `{id}`.
- Fact vs hypothesis. Feature name = what the PNG shows, not the tab marketing label.
- Widget embed ≠ API token. Do not paste `<script>` project refs into docs.
- `kind: ux-inspo` + `scope: architecture` → refuse; do not create that folder.
- Legacy `{refRoot}/tech/` counts as architecture if `architecture/` does not exist. Do not duplicate both.
- Do not delete `_raw/`. Do not write QA-REVIEW.md.
- `scope: product` is an **extra** short brief (`PRODUCT.md`), not a rewrite of `features/INDEX.md`. No PII. Core = motor observed in pixels, not the sidebar.

Return touched file paths only.
