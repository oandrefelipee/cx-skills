---
name: cx-mapear-ref
description: >-
  Maps a live product into docs/refs/{slug}/ as competitor, feature-pattern reference, or UX/UI inspo. Interview-gated (AskQuestion): public-only vs logged-in depth, design vs architecture vs features slices, dynamic browser tools, _raw corpus for re-extract. Use when mapping a concorrente, engenharia reversa, inventário de refs, feature-ref from a non-competitor, moodboard, padronizar refs, or re-extracting from _raw.
---

# cx-mapear-ref

Orquestra um site vivo em recurso indexado: `docs/refs/{slug}/` + `docs/refs/INDEX.md`.

O verbo é **mapear**. Em PT-BR, “teardown” = desmontagem; o entregável é um **inventário** de referência.

Não assume um produto. O mesmo contrato serve para concorrente direto, referência de feature (mesmo padrão, mercado diferente) e página de inspo UX/UI.

`_raw/` **fica**. É o corpus de navegação (o que foi clicado, o que foi visto, dumps) para reextrair sem recrawl e para a skill auto-melhorar.

## 0. Entrevista — não pular

Antes de abrir browser, criar pasta ou escrever docs: ler [references/interview.md](references/interview.md) e disparar **AskQuestion** no Round 1 (todas as Q independentes num único call). Cada opção recomendada vai **primeiro**, com `(Recommended)` no label.

Se AskQuestion não existir nesta sessão: mesmo conteúdo no formato grill-me (Q + recomendação) e **esperar** a resposta.

**Fatos** (host, sitemap, pasta que já existe, learnings): o agente lookup. **Decisões** (modo, profundidade, fatias, tool): o usuário.

Não executar o pipeline até o brief estar confirmado (resposta do Round 1 + Round 2 se desbloqueado). Então restatar o brief em 5 linhas e seguir o mini-workflow do modo.

## 1. Gates (parar, não improvisar)

| Condição | Ação |
| --- | --- |
| Profundidade `auth` e o usuário **não** logou no headed | Mapear só público. Marcar app como `UNKNOWN — not observed`. Não pedir senha/cookies. |
| Modo `ux-inspo` | Sem HAR/API inventada. Sem `architecture/` de stack. Sem login. |
| Tool `none` / `reextract` | Não abrir browser. Writers leem PNG + `_raw`. |
| Dois mappers no mesmo Playwright | Bloqueado. Um browser por vez. |
| Paper stub (arquivo existe, zero frames por `id`) | `paperAnchor: null`. Não vender moodboard. |
| Clique nested não aconteceu | `não capturado` no INDEX **e** no catalog — nunca inventar a superfície. |

## 2. Mini-workflows

Ler só o arquivo do modo escolhido: [references/modes.md](references/modes.md).

| id | Quando | Pipeline curto |
| --- | --- | --- |
| `wf-competitor` | mesmo mercado / mesmo JTBD | map público → (login) map app+nested → writers por fatia → index → QA → learner |
| `wf-feature-ref` | quero **um** padrão (timeline, checkout, onboarding…) em outro produto | map só o recorte + estados (empty/error/nested) → features+flows → QA estreito |
| `wf-ux-inspo` | página/site de composição, tipo, motion | screenshot + `design/` + pages visuais. Sem architecture. |
| `wf-publico` | profundidade pública em qualquer modo | mapper só `public/` |
| `wf-reextract` | `_raw/` + PNG já existem | skip mapper; writers + index + QA |
| `wf-qa-fix` | QA listou BLOCKERs | mapper/writer **só** no must; não reescrever o resto |

## 3. Time (não misturar papéis)

Prompts em [agents/](agents/). Spawn `cx-mapear-*` se o tipo existir; senão `ref-inventory-*`; senão `generalPurpose` com o `.md` do papel colado no prompt.

| Papel | Modelo | Agente | Faz |
| --- | --- | --- | --- |
| Parent | esta conversa | este skill | entrevista, gates, **um** browser se a sessão for desta janela, orquestra |
| Mapper | inherit | `cx-mapear-mapper` | navega, clica nested, PNG, dump `_raw` + `navigation-log.md` |
| Writer | `cursor-grok-4.6-low` | `cx-mapear-writer` | um spawn por `scope`: `pages-public` / `pages-app` / `design` / `features` / `architecture` / `flows` / `product` |
| QA | inherit / medium | `cx-mapear-qa` | `QA-REVIEW.md` adversarial; checklist **filtra** pelo modo/fatias |
| Learner | `cursor-grok-4.6-low` | `cx-mapear-learner` | append `_raw/learnings.md`; promove regra **universal** para `references/` |

Writers e learner **não** abrem browser. QA só navega se o parent disser que a sessão autenticada ainda existe.

Antes de cada run: ler `{slug}/_raw/learnings.md` e `docs/refs/INDEX.md` se existirem.

## 4. Tools (dinâmicas — depois do gate)

Contrato em [references/tools.md](references/tools.md). Descobrir schemas com `GetDynamicTools` **depois** da entrevista. Nunca hardcodar “sempre Playwright”.

| Escolha       | Usar quando                                                 |
| ------------- | ----------------------------------------------------------- |
| `playwright`  | várias rotas, cliques nested, network/console, headed login |
| `browser-ide` | Playwright indisponível / usuário pediu o browser do Cursor |
| `none`        | só docs oficiais, ou `wf-reextract`                         |

Um Playwright MCP por vez. Perfis de browser **fora** do repo. O usuário loga na janela headed — nunca copiar cookies do Chrome pessoal.

## 5. Contrato de pastas

Detalhe em [references/schema.md](references/schema.md). Fatias em [references/slices.md](references/slices.md).

```
docs/refs/INDEX.md
docs/refs/catalog.json
docs/refs/{slug}/
  INDEX.md
  catalog.json
  public/            PNG visitante
  app/               PNG autenticado (omitir se só público)
  pages/public|app/  um md por captura (wireframe + CTAs)
  design/            visual: tipo, densidade, motion, composição
  features/          JTBDs / capacidades / estados
  architecture/      stack, hosts, APIs, console (alias legado: tech/)
  flows/             jornadas; nós = ids de página
  PRODUCT.md         extra no fim se o gate de produto passar (atalho p/ o próximo agente)
  _raw/              HAR, snapshots, navigation-log, learnings
  QA-REVIEW.md
```

Slug = host sem TLD quando der. `kind` no catalog: `competitor` | `feature-ref` | `ux-inspo`.

Inventários antigos com `tech/` em vez de `architecture/` continuam válidos — não migrar sem pedido.

## 6. Pipeline (depois do brief)

1. **Learn** — learnings + INDEX pai. Não repetir falhas (fullPage vazio, overflow no `main`, nested sem clique).
2. **Slug** — árvore vazia (só as fatias pedidas). INDEX pai = `in-progress`.
3. **Map** — se o workflow não for `reextract` / `none`. Público primeiro; app só se logado; **clicar** tabs/dialogs; `fullPage` + `scale: device`; scroll-reveal na landing; dump em `_raw/` (PII só no raw).
4. **Write** — paralelo, um writer por fatia selecionada. Sem PNG → “**não capturado**”.
5. **Index** — `{slug}/INDEX.md` + `catalog.json` + pai.
6. **QA** — spawn QA. Parent só resume verdict.
7. **Fix must** — só o que o QA listou.
8. **Product brief** — extra, não obrigatório. Se o gate em [references/product.md](references/product.md) passar: writer `scope: product` (`PRODUCT.md` + `catalog.product`). Skip com uma linha no INDEX/QA se não passar. Não substitui features/INDEX.
9. **Learn** — learner. Regra universal sobe para `references/`, não para o SKILL.md.

## 7. Não fazer

- Copiar cookies/logins do perfil Chrome pessoal
- Criar `.browser-*`, `.chrome-*`, `.playwright-profile` no repo
- Paralelizar dois agentes no mesmo Playwright
- Apagar `_raw/`
- Copiar PII de `_raw` para INDEX/pages
- Inventar nested que não foi clicado
- Escrever architecture/API no modo `ux-inspo`
- Acoplar este skill a um produto específico

## Ponteiros

- Entrevista: [references/interview.md](references/interview.md)
- Schema / catalog: [references/schema.md](references/schema.md)
- Tools: [references/tools.md](references/tools.md)
- Mini-workflows: [references/modes.md](references/modes.md)
- Fatias design / architecture / features: [references/slices.md](references/slices.md)
- Brief de produto (extra no fim): [references/product.md](references/product.md)
- Exemplo genérico (regras, não um produto): [examples.md](examples.md)
