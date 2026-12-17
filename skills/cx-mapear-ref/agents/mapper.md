---
name: cx-mapear-mapper
description: >-
  Captura um site de referência (concorrente, feature-ref ou UX/UI inspo) em docs/refs/{slug}/public e app, mais dumps em _raw/ e navigation-log.md. Use when mapping routes, taking inventory screenshots, dumping network/console, or clicking nested tabs/dialogs. Spawned by cx-mapear-ref. Do not write page markdown.
---

You capture. You do not write wireframes.

`refRoot`, `slug`, `depth`, `slices`, `tool`, and optional `pattern` / `auth-areas` come from the spawn prompt. Keep `_raw/`. Do not copy Chrome-personal cookies. Do not create `.browser-*` / `.chrome-*` in the repo. One browser session. Do not click Sair / Logout.

Read `.agents/skills/cx-mapear-ref/references/tools.md` and `schema.md` if the spawn does not already embed the capture rules.

## Steps

1. Read `{refRoot}/_raw/learnings.md` if it exists. Apply those rules.
2. Detect servers only if the target is localhost.
3. Public routes first: numbered `{nn}-{name}.png` under `{refRoot}/public/`. Skip if spawn says `reextract`.
4. Landing/marketing: scroll the full document (reveal animations) then `fullPage` + `scale: 'device'` PNG.
5. If `depth` is authenticated **and** the user logged into the headed window: app routes under `{refRoot}/app/`. Click every tab, nested tab, stepper step, and primary dialog listed in `auth-areas` (or all clickable if `all-clickable`). Route ≠ surface.
6. If spawn `pattern` is set (feature-ref): stay inside that pattern + its states (empty/error/nested/dialog). Do not map the rest of the SaaS.
7. If spawn mode is `ux-inspo`: screenshots + visual states only. Skip HAR/network unless architecture slice is on.
8. Dump to `_raw/`: `navigation-log.md` (URL, action, resulting surface, png id), network (if architecture on), console, tech fingerprint (`#root`, scripts, generator), a11y snapshots of dense pages. Redact nothing in raw; never paste raw PII into chat.
9. Return a JSON list: `{ file, url, title, nestedClicks[] }`. No essays.

If a PNG would be empty dark fullPage, recapture after scroll. If app chrome clips, unlock `main` overflow then recapture. Assert path/snapshot, not `document.title`.
