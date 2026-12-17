# Mini-workflows por modo

Ler **só** a secção do `intent` (e o recorte de profundidade). Não misturar objetivos: concorrente mapeia JTBDs; feature-ref recorta um padrão; ux-inspo para no visual.

## `wf-competitor`

Objetivo: entender o produto como sistema (o que vende, como se usa, como se parece, como parece ser feito).

1. Entrevista + brief.
2. Mapper: rotas públicas (marketing, pricing, login, legal se for CTA).
3. Se `auth-*` e o usuário logou: app + nested das `auth-areas`.
4. Writers em paralelo, só fatias pedidas:
   - `pages-public` / `pages-app`
   - `design` (se on)
   - `features` + `flows`
   - `architecture` (se on; skip em dúvida → `UNKNOWN`)
5. INDEX + catalog `kind: competitor`.
6. QA full checklist (N/A nas fatias off).
7. Fix must → **se o gate de produto passar:** writer `scope: product` → learner. Skip o brief se não der para um one-liner a partir do pixel (ver [product.md](product.md)).

Não inventariar cada tooltip. Priorizar: FTUE, 1–3 JTBDs, empty/error, settings que revelam integrações, hosts externos.

## `wf-feature-ref`

Objetivo: roubar o **contrato de UI** de um padrão que queres no teu produto, mesmo que o alvo não seja concorrente (ex.: timeline de tracking noutro vertical, settings nested, checkout de créditos).

1. Entrevista: `pattern` no Round 2 é obrigatório. Tudo fora do recorte é ruído — não mapear o SaaS inteiro.
2. Mapper: entrada até o padrão + **estados** (default, empty, error, nested, dialog). Uma landing inteira só se o padrão começar lá.
3. Writers: `features` (contrato: estados, CTAs, copy de empty) + `flows` do recorte + `pages` só das capturas. `design` se a fatia estiver on (densidade/hierarquia do padrão, não o brand book). `architecture` só se o padrão **depende** de um host/API visível (widget, webhook, pixel) — senão skip.
4. INDEX curto: “padrão X em {slug}; fora de escopo: …”.
5. QA estreito: cobertura do padrão, não “faltou o blog”.
6. `PRODUCT.md` **só do padrão** (não o SaaS inteiro), se o gate passar.

## `wf-ux-inspo`

Objetivo: composição, tipo, cor, motion, densidade — para inspirar, não para clonar o backend.

1. Tool default pode ser `playwright` (uma página) ou `none` (shots do usuário).
2. Mapper: PNG da página / fold / estados visuais se clicáveis **e visuais**. Sem dump de HAR a menos que o usuário pediu architecture (raro; se pediu, não é mais ux-inspo puro).
3. Writers: `design/INDEX.md` + `pages/…` com wireframe ASCII. **Gate:** não criar `architecture/` nem tabelas de RPC. `features/` só se o usuário marcou a fatia — e mesmo assim no nível “esta secção faz X na UI”, sem inventar produto.
4. QA: pixels vs wireframe; sem check de API.

## `wf-publico`

Qualquer `intent` com `depth: public`. Mapper não tenta login. App folder não existe. INDEX diz o que fica atrás do muro.

## `wf-reextract`

`docs/refs/{slug}/` já tem PNG e `_raw/navigation-log.md` (ou observations).

1. Não abrir browser.
2. Writers relêem PNG + log. Corrigem docs drift.
3. QA. Se o gate de produto passar e `PRODUCT.md` faltar ou estiver stale: writer `scope: product`.
4. Learner só se houver regra nova.

Usar quando o humano quer “refaz os wireframes” ou “separa design vs features” sem recapturar.

## `wf-qa-fix`

Entrada: `QA-REVIEW.md` com must/should.

- Must: mapper recaptura ids listados **ou** writer corrige o md. Um de cada vez se precisar de browser.
- Should: só se o usuário pedir.
- Não reescrever INDEX inteiro por um PNG.

## Critério de done (todos os modos)

- Brief da entrevista refletido no `catalog.json` (`kind`, `depth`, `slices`).
- Cada id: PNG+doc **ou** `não capturado`.
- `_raw/navigation-log.md` descreve o que foi (ou não) feito.
- QA escrito. `_raw/` intacto.
- `PRODUCT.md` presente **ou** skip explícito quando o gate de [product.md](product.md) se aplica.
