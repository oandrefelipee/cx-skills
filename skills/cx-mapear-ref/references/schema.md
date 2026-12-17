# Contrato de pastas e catalog

Lido pelo parent, mapper (nomes de ficheiro) e writers. Aprendeu regra **universal**? Append aqui **e** em `_raw/learnings.md` do slug.

## Árvore

```
docs/refs/INDEX.md                 # todos os slugs
docs/refs/catalog.json
docs/refs/{slug}/INDEX.md          # hub
docs/refs/{slug}/catalog.json
docs/refs/{slug}/public/{nn}-{name}.png
docs/refs/{slug}/app/{nn}-{name}.png          # omitir se só público
docs/refs/{slug}/pages/public/{nn}-{name}.md
docs/refs/{slug}/pages/app/{nn}-{name}.md
docs/refs/{slug}/design/INDEX.md              # omitir se fatia design off
docs/refs/{slug}/features/INDEX.md            # omitir se fatia features off
docs/refs/{slug}/architecture/{stack,api,console,hosts}.md
docs/refs/{slug}/tech/                        # ALIAS legado — equivalente a architecture/
docs/refs/{slug}/flows/{nn}-{jornada}.md
docs/refs/{slug}/PRODUCT.md          # extra no fim se o gate de produto passar
docs/refs/{slug}/_raw/
  README.md
  navigation-log.md      # timeline de cliques / URLs / o que foi visto
  observations.md
  learnings.md
  network-*.json
  snapshot-*.yml
  tech-fingerprint.json
  console-all.txt
docs/refs/{slug}/QA-REVIEW.md
```

Não criar pastas de fatias que o brief desligou (`ux-inspo` sem `architecture/`; `public` sem `app/`).

## Identificadores

- `pages[].id` = stem do PNG = wikilink no INDEX.
- Nested = `{nn}-{parent}-{nested}` (ex. `19-settings-whatsapp-conexao`).
- Um `id` está **done** com PNG + linha no INDEX/catalog, **ou** nota explícita `não capturado`.
- `catalog.unobserved[]` lista **todos** os bullets “não capturado” do INDEX, mesmo wording: logout não clicado, estado pago / saldo > 0, tabela povoada, 500 vs a grid, hosts ou cliques bloqueados.

## catalog.json do slug (mínimo)

```json
{
  "slug": "example-app",
  "site": "https://example.com",
  "kind": "competitor",
  "depth": "public",
  "slices": ["design", "features"],
  "paperAnchor": null,
  "paperStatus": "none",
  "pages": [],
  "unobserved": [],
  "features": [],
  "apis": [],
  "tech": []
}
```

`kind`: `competitor` | `feature-ref` | `ux-inspo`  
`depth`: `public` | `authenticated`  
`paperAnchor` só deixa de ser `null` quando existir **um frame por `id`**. URL de arquivo Paper sem frames = `paperStatus: "stub"`.

Pai `docs/refs/catalog.json`: lista `inventories[]` com `slug`, `site`, `kind`, contagens, `paperStatus`.

Opcional, **depois** do QA, se o gate de [product.md](product.md) passar: `{slug}/PRODUCT.md` + `catalog.product` / `productBrief`. Não faz parte do mínimo. Não confundir `features[]` (capacidades por captura) com `product.core` (motor do alvo).

## INDEX do slug

Hub em português (ou idioma do produto). Secções típicas:

1. Wikilink **[[PRODUCT]]** primeiro se o brief existir (agentes: ler aquilo, não o INDEX inteiro)
2. Meta (URL, kind, depth, slices, data)
3. Tabela de rotas / ids → PNG → page md
4. Nested / dialogs / hosts externos
5. O que **não** foi capturado (espelhado em `catalog.unobserved[]`)
6. Wikilinks para design / features / architecture / flows / `_raw/navigation-log` / QA

Idioma dos docs = idioma do produto. Placeholders `{user_id}`, `{store}`, `{id}` — nunca UUID/e-mail/token real fora de `_raw`.

Claims visuais descrevem o **PNG**. Snapshot/a11y abaixo do fold não autoriza “radios X / origem Y” no INDEX da captura cortada. Overflow CSS em `nav`/`aside` ≠ o grupo está cortado — conferir o pixel do viewport usado. Sem leftover de outro slug (“mesmo padrão do concorrente {x}”).

## `_raw/` — corpus, não lixo

- **Não apagar.** Gitignore de perfil de browser ≠ gitignore de `_raw`.
- PII e session ids podem existir no raw; **não** copiar para INDEX/pages/catalog.
- `navigation-log.md` é o diário da run: URL, ação (goto/click/scroll), superfície resultante, PNG id. Serve para `wf-reextract` e para um humano perceber o que foi analisado.
- `learnings.md`: `data — fato — regra para a próxima run`. Sem PII.

## Regras duras de captura (mapper)

- Playwright/IDE headed. Login: o **usuário** entra na janela que o agente abriu.
- Landing com scroll-reveal: rolar o documento **antes** do `fullPage`.
- Shell autenticado: overflow costuma ser num inner (`main` / `section.overflow-auto`), não no `document`. Detectar o scroller. `fullPage: true` no document = viewport. Não unlock overflow por default (faixa escura). Viewport + confess clip no INDEX.
- Screenshot `filename`: path absoluto sob `{refRoot}` (relativo cai em `$HOME`). Uma escala em todos os PNG; exceção anotada no INDEX.
- `screenshot({ type: 'png', scale: 'css' | 'device' })`; `fullPage: true` só quando o scroller é o `document`.
- Clicar: tabs, nested tabs, dialogs primários, stepper. Rota ≠ superfície.
- Hosts fora do origin: PNG ou linha `não capturado` + entrada em `architecture/hosts.md` (se a fatia architecture estiver on).
- Auto-review bloqueou clique / host extra / fill de PII → `não capturado`, não inventar.
- Assertar path/snapshot, **não** `document.title` (SPA mente).
- Não fechar o browser no meio; não clicar Sair / Logout.

## Alias `tech/`

Se `{slug}/tech/` já existir e `architecture/` não, writers/QA tratam `tech/` como architecture. Não duplicar os dois na mesma run.
