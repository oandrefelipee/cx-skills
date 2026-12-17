# Fatias: design · features · architecture

A entrevista escolhe fatias. Writers **não** misturam os três no mesmo ficheiro de índice. Pages ainda existem: são o recorte **por ecrã**; as fatias são o recorte **por pergunta**.

## Pages (sempre que houver PNG)

Um md por captura. Prompt mínimo:

1. URL + wikilink do PNG + resumo (2 linhas)
2. ASCII wireframe que bate no **PNG** (não no snapshot YAML abaixo do fold; não um retângulo genérico)
3. Inventário clicável: nome, tipo, estado, destino
4. Mermaid da superfície (CTAs)
5. Hipótese vs pixel: sem PNG → `**não capturado**`. Campos só no snapshot (abaixo do fold) = nota, não wireframe da captura cortada.

Pages são UX daquele ecrã. Não substituem `design/` (sistema) nem `features/` (produto) nem `architecture/` (como parece ser feito). Não citar inventário irmão (“mesmo padrão do concorrente {slug}”).

## Design — `design/INDEX.md`

Pergunta: **como se parece e se move?**

Incluir só com evidência visual (PNG):

- Tipo (família visível, escala, pesos)
- Densidade e grid (sidebar, topbar, cards, tabelas)
- Cor / contraste / raios / elevação (o que o pixel mostra, não o tokens.json inventado)
- Motion (scroll-reveal, hover se observado)
- Componentes repetidos (input, tablist, dialog, empty)
- O que **não** copiar (brand específico, ilustração dona)

`ux-inspo`: esta fatia é o entregável principal.  
`feature-ref`: só a hierarquia do padrão.  
`competitor`: 1 INDEX, sem moodboard-essay.

## Features — `features/INDEX.md` + flows

Pergunta: **o que o produto deixa o usuário fazer?**

- JTBD / capacidades com id de captura que prova
- Estados: default, empty, error, paywall, nested. Empty ≠ tabela povoada; 500 de uma rota de lista ≠ a grid — cada estado = captura ou `não capturado`.
- Nome da feature = o que o PNG mostra, não o label marketing. Tab “Automações” pode ser webhooks de saída, não um toggle de hold — **não inferir**.
- Widget embed ≠ token de API. Copy de snippet **não** vai para o md (redigir).
- `flows/{nn}-{jornada}.md`: mermaid; nós = ids de página; gates (login, captcha, créditos) visíveis.
- Agrupar a lista de features pela sidebar **não** define o produto. O motor vs canais, se o gate passar, vive em `{slug}/PRODUCT.md` (ver [product.md](product.md)) — extra no fim da run, não nesta fatia.

`feature-ref`: um bloco fundo no padrão pedido; o resto em “fora de escopo”.  
`ux-inspo`: skip a menos que a fatia esteja on — e mesmo assim só “esta secção comunica X”.

## Architecture — `architecture/` (alias `tech/`)

Pergunta: **o que é observável publicamente sobre como é feito?**

Fontes: `_raw/tech-fingerprint.json`, network, console, view-source. Sem isso = `UNKNOWN — not observed`. Heurísticas de fingerprint dão falso positivo (ex. `firebase` só porque o HTML puxa `fonts.googleapis.com`) — escrever **falso positivo**, não stack. Público vs autenticado podem ser **duas stacks**; fingerprint de `/profile` não se aplica a `/login`.

Ficheiros típicos:

- `stack.md` — bundler, UI kit, fontes, analytics **vistos**
- `api.md` — hosts, formas (REST, RPC, supabase-like) **sem** query strings com user id
- `console.md` — erros/warnings úteis, não dump completo
- `hosts.md` — origin vs white-label vs widget vs pixel vs captcha

`ux-inspo`: **não escrever** esta pasta.  
Profundidade `public`: architecture só do que o marketing/login expõe (scripts no HTML, CDNs). Não chutar o backend.

## Como o parent fatia os writers

| Brief | Spawns writer (`scope`) |
| --- | --- |
| design | `pages-*` (os que existirem) + `design` |
| features | `pages-*` + `features` + `flows` |
| architecture | `architecture` |
| all | os seis scopes de fatia, em paralelo nos writers; mapper continua síncrono. `product` **não** entra aqui — só no passo final se o gate passar |

Pages geram-se uma vez mesmo se design+features estiverem on (não duplicar md).
