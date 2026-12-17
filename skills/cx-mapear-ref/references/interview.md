# Entrevista (grill-me + AskQuestion)

Work the tree in **rounds**. Frontier = perguntas cujos pré-requisitos já estão resolvidos. Um call AskQuestion por round. Esperar respostas antes do próximo.

Título do form: `Alinhar mapeamento`.

Se a mensagem do usuário já trouxe URL + modo + profundidade com confiança, **não** reperguntar esses campos — só o que falta.

## Round 1 — sempre (um único AskQuestion)

Pular uma Q só se o usuário já a respondeu de forma inequívoca nesta conversa.

### Q1 `intent`

- Prompt: `O que esta referência é para o teu produto?`
- Options:
  - `competitor` — Concorrente direto (mesmo mercado / mesmo JTBD) (Recommended se falou concorrente, teardown, copiar produto)
  - `feature-ref` — Referência de feature (mesmo padrão, mercado diferente)
  - `ux-inspo` — Inspo UX/UI (composição, tipo, motion — não o produto inteiro)
- `allow_multiple: false`

### Q2 `depth`

- Prompt: `Até onde o agente pode ir?`
- Options:
  - `public` — Só o que é público (landing, pricing, blog, login wall) (Recommended)
  - `auth-later` — Público agora; eu vou logar no Chrome headed se precisar do app
  - `auth-now` — Já estou (ou vou ficar) logado na janela headed — extrair o app
- `allow_multiple: false`

### Q3 `slices`

- Prompt: `O que extrair? (podes combinar)`
- Options:
  - `design` — Design (tipo, densidade, motion, wireframes, mood)
  - `features` — Features / JTBDs / estados da UI
  - `architecture` — Arquitetura visível (stack, hosts, APIs públicas, console)
  - `all` — As três (Recommended em competitor; em ux-inspo prefere só design)
- `allow_multiple: true`

### Q4 `tool`

- Prompt: `Como navegar?`
- Options:
  - `playwright` — Playwright MCP headed (Recommended para várias rotas + nested + network)
  - `browser-ide` — Browser do Cursor (IDE) se Playwright não estiver disponível
  - `none` — Sem browser (docs oficiais, ou reextrair de `_raw/` + PNG já no disco)
- `allow_multiple: false`

### Q5 `paper`

- Prompt: `Paper / moodboard nesta run?`
- Options:
  - `skip` — Não tocar no Paper (Recommended)
  - `stub-ok` — Registrar URL se existir, `paperAnchor: null` até haver frame por `id`
  - `populate` — Só se já existir artboard e o parent for popular frame por `id` nesta sessão
- `allow_multiple: false`

## Round 2 — só o que o Round 1 desbloquear

Novo AskQuestion. Máx 5 Q.

### Se `intent = feature-ref` → Q `pattern`

- Prompt: `Qual padrão/feature queres recortar? (o resto do site fica fora)`
- Options (adaptar labels ao domínio do projeto se já o conheces; senão estas):
  - `tracking-timeline` — Timeline / status de encomenda
  - `onboarding` — Onboarding / empty state / first-run
  - `settings` — Settings densos (tabs nested, integrações)
  - `checkout` — Checkout / créditos / paywall
  - `auth-gate` — Login / paywall / captcha
  - `other` — Outro (eu descrevo a seguir)
- `allow_multiple: true` se o usuário citou mais de um padrão

### Se `depth` começa com `auth` → Q `auth-areas`

- Prompt: `No app logado, quais áreas vale a pena clicar a fundo?`
- Options:
  - `happy-path` — Jornada principal (Recommended)
  - `settings` — Settings / integrações / nested tabs
  - `empty-error` — Empty, error, paywall, estados vazios
  - `external-hosts` — Superfícies fora do origin (widget, white-label, OAuth)
  - `all-clickable` — Tudo que for tab, dialog, stepper
- `allow_multiple: true`

### Se `tool = none` → Q `source`

- Prompt: `De onde vem o material?`
- Options:
  - `reextract` — Reextrair de `docs/refs/{slug}/` que já existe (Recommended se a pasta já está no INDEX)
  - `official-docs` — Docs / changelog / help center públicos
  - `user-shots` — Screenshots que eu vou apontar
- `allow_multiple: false`

### Se a URL ainda não foi dita

Pedir a URL em texto livre **depois** do Round 1. Não inventar host. Slug derivado do host (sem TLD) e confirmado numa linha, não numa pergunta extra se for óbvio.

## Brief de confirmação (parent, antes do map)

Cinco linhas, depois segue:

```
Modo: …
Profundidade: …
Fatias: …
Tool: …
Slug / URL: …
Workflow: wf-…
```

Se o usuário discordar, reabre só a Q em disputa — não o Round 1 inteiro.

## Nunca perguntar

- Senha, cookies, perfil Chrome pessoal, “cola a sessão”
- “Posso raspar a API interna / quebrar o paywall”
- Fatos lookupáveis (título do site, se `docs/refs/{slug}` já existe)
- A URL de novo se já veio na mensagem
