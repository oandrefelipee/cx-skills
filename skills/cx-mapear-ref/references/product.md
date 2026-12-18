# Brief de produto (`PRODUCT.md`) — extra, no fim

Não substitui INDEX, pages, features nem QA. É um **atalho para o próximo agente**: o que o alvo _é_, o que é **core**, o que é canal, o que **não** copiar — sem ler 40 ficheiros.

O parent decide **depois** do Index + QA (+ fix must). Writer `scope: product` (low) escreve o ficheiro. Não é fatia da entrevista.

## Quando escrever (dinâmico)

Escrever ou actualizar `{slug}/PRODUCT.md` **só se todas** forem verdade:

1. `kind` é `competitor` **ou** `feature-ref`.
2. Há PNG + page md suficientes para um one-liner **a partir do pixel**, não do slogan da landing.
3. Dá para nomear ≥ 2 peças de **motor** observadas (JTBD que, se tirasses, o produto deixava de ser este).

Também em `wf-reextract` / `wf-qa-fix` se o brief faltar e o disco já o justificaria.

## Quando **não** escrever

- `ux-inspo` (composição, não produto) — a menos que o utilizador peça explicitamente “o que é este site”.
- Só legal / login / uma landing sem job observável.
- One-liner só reproduziria o H1 de marketing.
- `wf-qa-fix` pontual noutro id — não gerar brief de passagem.

Se skip: uma linha no INDEX ou no QA (`PRODUCT.md: skip — {razão}`). Não inventar o ficheiro vazio.

## Contrato do ficheiro

`{refRoot}/PRODUCT.md`, idioma do inventário. Curto (cabe numa leitura). Sem PII.

```markdown
# {Nome visível} — o que é

**Ler este ficheiro primeiro.** O resto é evidência.

## Em uma frase

## Motor (core) — tabela: peça → o que o pixel mostra → wikilink

## Canais — opcional; o que rodeia o motor (omitir se não houver)

## O que um agente não deve copiar

## Onde aprofundar — INDEX, um flow, features, QA
```

`feature-ref`: o one-liner é **o padrão** (“timeline pública de tracking em {slug}”), não o SaaS inteiro. Fora de escopo fica numa linha.

Primeira linha útil do `{slug}/INDEX.md`: wikilink para [[PRODUCT]]. “Como usar” começa aí.

## catalog.json (opcional mas preferível)

Além do mínimo do schema:

```json
{
  "productBrief": "PRODUCT.md",
  "product": {
    "name": "…",
    "oneLiner": "…",
    "core": ["id-ou-slug-da-peça"],
    "channels": [],
    "not": ["o-que-nao-e"]
  }
}
```

`core` / `channels` são rótulos do brief, **não** a lista da sidebar. Agrupar features pela nav do app ≠ dizer o que é o produto.

## QA

- Ficheiro existe quando o gate acima pedia → se faltar: **should**, não FAIL de cobertura de PNG.
- Ficheiro existe: one-liner e core **batem nos PNG** (não no hero). “Não copiar” não contradiz o INDEX.
- `ux-inspo` com `PRODUCT.md` inchado de stack → drift.

## Spawn

Writer `scope: product`, `cursor-grok-4.6-low`. Lê `PRODUCT.md` deste reference, `INDEX`, `features/INDEX.md` se existir, `_raw/navigation-log.md`, pages **hub** (não cada nested). Não abre browser. Não reescreve QA-REVIEW.
