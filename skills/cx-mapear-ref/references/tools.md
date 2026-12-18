# Tools dinâmicas

Escolha vem da entrevista (`tool`). Descobrir o schema **depois** do brief, com `GetDynamicTools`. Não memorizar nomes de parâmetros — ler o descritor.

## Matriz

| `tool` | Namespace típico | Serve | Não serve |
| --- | --- | --- | --- |
| `playwright` | `plugin-playwright-playwright` | multi-rota, headed login, screenshot, network, evaluate | dois agentes ao mesmo tempo no mesmo MCP |
| `browser-ide` | `cursor-ide-browser` | inspeção na tab do Cursor, snapshot a11y, screenshot | assumir que é o mesmo perfil do Playwright |
| `none` | — | `wf-reextract`, docs oficiais, screenshots do usuário | inventar pixels que não estão no disco |

Se o usuário pediu `playwright` e o namespace não está autenticado/usable (`needsAuth` / `error`): **gate** — perguntar se cai para `browser-ide` ou `none`. Não improvisar um terceiro Chrome.

## Playwright

- Headed. Uma sessão. Parent **ou** mapper — nunca os dois em paralelo.
- Writers/learner: zero browser.
- QA: só se o spawn prompt disser `browserSession: live`.
- Perfil: fora do repo (`~/.playwright-profiles/…` ou tmp). Nunca `.browser-*` / `.chrome-*` / `.playwright-profile` na raiz do projeto.
- Login: usuário na janela. Nunca copiar cookies do Chrome pessoal.
- Screenshot `filename`: path **absoluto** sob `{refRoot}`. Relativo (`docs/refs/{slug}/…`) resolve contra `$HOME` neste MCP — os PNG caem em `~/docs/refs/{slug}/`. Copiar para o workspace **ou** confirmar um ficheiro no disco do repo antes de mapear o resto.
- Landing / documento que scrolla: rolar até o rodapé, esperar reveal, **depois** `fullPage: true` + PNG. Uma escala (CSS ou device) em todo o inventário; exceção anotada no INDEX.
- App shell (body `overflow: hidden`, scroller em `main` / `section.overflow-auto`): `fullPage: true` no `document` é viewport-only ou faixa vazia. Não unlock overflow por default (faixa escura). Viewport + scroll/click-into-view; confess clip no INDEX. Detectar o scroller **antes** de escolher fullPage.
- Nested: `click` em tab/dialog; não só `goto` da rota.
- Auto-review (host externo extra, fill de PII, alguns clicks): **não capturado** no log / INDEX / catalog. Não inventar a superfície.
- Network/console: dump em `_raw/`. Docs públicos usam placeholders.

`browser_run_code_unsafe` / evaluate: `setTimeout` pode não existir no VM. Esperar via `page.evaluate` / load state da tool, não `setTimeout` no harness Node.

## Browser IDE (Cursor)

- `browser_tabs` list **antes** de navegar.
- Lock → interagir → unlock no fim da run.
- Não usar CDP `Input.*`.
- Screenshot para verificação visual; snapshot para estrutura. Os dois não se substituem.
- Se o mapper já correu no Playwright, o IDE browser é **outra** sessão — não misturar cookies.

## `none` / reextract

Inputs: `{slug}/public|app/*.png`, `{slug}/_raw/navigation-log.md`, observations, fingerprint.

Writers descrevem o que o PNG mostra — não o snapshot a11y abaixo do fold. Se o log diz que um tab não foi clicado, o doc diz `não capturado` — não “provavelmente tem X”. Sem leftover de outro slug.

## Paper

Só se a entrevista `paper ≠ skip`. Stub de artboard vazio ≠ moodboard. `paperAnchor: null` até frame por `id`. Auto-review pode bloquear writes no Paper — não insistir em loop; anotar no INDEX e seguir.

## Outros MCPs

Inspo (`user-inspo`), Linear, etc. são **opcionais** e fora deste skill, a menos que o usuário peça moodboard de referências já arquivadas. Este skill mapeia um **alvo ao vivo** (ou um `_raw` já no disco).
