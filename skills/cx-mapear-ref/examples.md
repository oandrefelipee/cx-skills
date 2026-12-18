# Regras extraídas (genéricas)

Não acoplar o skill a um produto. Abaixo: falhas reais de mapeamento que viraram regra. Se `docs/refs/` no repo já tiver um slug, ele é só um inventário — não o nome deste workflow.

## Captura

- Landing com scroll-reveal: `fullPage` **antes** de rolar produz faixa vazia (hero só). Rolar até o rodapé, esperar a animação, capturar.
- Playwright MCP: `filename` relativo resolve em `$HOME`, não no repo. Path absoluto sob `{refRoot}`, ou copiar `~/docs/refs/{slug}/` para o workspace e confirmar um PNG no disco antes de mapear o resto.
- App shell: scroller interno (`main` / `section.overflow-auto`) ≠ `document`. `fullPage:true` no document = viewport ou faixa vazia; unlock overflow = faixa escura. Viewport + confess clip; detectar o scroller. Não unlock por default.
- Overflow CSS na `nav` ≠ o grupo está cortado no PNG. Conferir o pixel do viewport usado; não escrever “corta no viewport” a partir do CSS.
- Nested tabs/dialogs **não** mudam a rota. `goto /settings` tira o default. Clicar tablist / CTA / ⋯ / seletor de contexto. Um PNG por nested **ou** `não capturado`.
- Título da aba mente em SPA (“Entrar” no dashboard). Assertar path/snapshot.
- Hosts fora do origin (white-label, widget, OAuth, captcha, pixel): cada um vira linha em architecture/hosts **e** na page que abre, ou `não capturado`.
- Auto-review (host extra, fill de PII, alguns clicks) → `não capturado`. Não inventar a superfície.

## Docs vs pixels

- Writers cheap inventam nested (“toggles esperados”) mesmo com PNG no disco. QA **inherit/medium**. Não reescrever docs até o QA listar BLOCKERs.
- Snapshot/a11y abaixo do fold ≠ PNG. Não atribuir Origem/Ativo/Preview (ou similar) a uma captura que corta no heading.
- Leftover de inventário irmão (“mesmo padrão do concorrente {slug}”) é drift. Comparar sem nome de slug irmão.
- `catalog.unobserved[]` lista cada bullet “não capturado” do INDEX (logout, estado pago, tabela povoada, 500 vs grid) — mesmo wording.
- Label da tab ≠ mecânica. Inferir “pause” / “hold” / “token de API” sem o pixel é FAIL. Widget embed ≠ API token. Não copiar `<script>` com project ref para o md.
- `pages[]` tem de listar ids nested, não só as rotas 01–N.
- Depois do QA, se der para um one-liner **a partir do pixel**, escrever `{slug}/PRODUCT.md` (motor vs canais). Skip se for só inspo visual ou H1 de marketing. Features pela sidebar ≠ core do produto.

## Architecture (observável)

- Fingerprint: `firebase: [fonts.googleapis.com]` é falso positivo — o md nomeia o falso positivo, não o stack.
- Login público e app autenticado podem ser duas stacks. Não fingerprint só `/profile` e aplicar a `/login`.

## Sessão e repo

- Cookies do Chrome pessoal não entram no Playwright. Headed; o usuário loga; gravar **essa** sessão.
- Um browser Playwright por vez. Dois mappers = lock / captura no login.
- Não criar `.browser-*` / `.chrome-*` / `.playwright-profile` no repo.
- Paper: arquivo aberto sem frames por `id` é stub. `paperAnchor: null`.

## `_raw` e reextract

- HAR / snapshots / navigation-log ficam. Hygiene = placeholders nos docs públicos, não apagar raw.
- Para refazer wireframes: `wf-reextract` lê PNG + `navigation-log.md`. Não recrawl se o log já diz o que foi clicado.

## Três modos (quando não misturar)

- Concorrente de tracking vs **referência de feature** de tracking: o segundo recorta timeline/estados; não mapeia billing do alvo só porque existe.
- Página de awards / landing editorial: `ux-inspo`. Sem RPC, sem “eles usam Supabase porque o footer…”.
- Queres os dois: duas runs (ou Round 1 com intent claro + fatias), não um INDEX que é metade moodboard metade API dump.
