# Rota a mais de CI (somar sem trocar)

Ligar um segundo CI rodando **os mesmos gates**, sem desmontar o primeiro, para poder voltar a qualquer momento. Serve para testar um provedor novo com tráfego real, tirar os PRs de uma fila apertada ou ter um caminho alternativo quando um provedor cai. Diferente de [trocar o provedor](../../workflows/08-trocar-ou-acrescentar-provedor.md#trocar-o-provedor-de-ci): aqui as duas rotas convivem e o dono decide se e quando uma sai.

## Regras

1. **Um script de gates, duas cascas.** Os passos vivem num script do repositório (`ci/steps/gates.sh` ou equivalente) e cada CI só prepara o ambiente e chama o script. Nunca duplique a lista de gates na config de cada provedor: elas divergem em semanas.
2. **Diferenças do runner ficam em ramos explícitos**, guardados por uma variável que só aquele CI define (`GITHUB_ACTIONS`, `BUILDKITE`), ou por uma variável de opt-in do próprio projeto (`CI_INSTALAR_POSTGRES=1`). Variável que só um provedor define não pode ser obrigatória sob `set -u` (ex.: `BUILDKITE_JOB_ID` num nome de arquivo: use `${BUILDKITE_JOB_ID:-${GITHUB_RUN_ID:-local}}`).
3. **Chave de rota sem código.** A rota nova liga e desliga por uma variável do repositório (no Actions: `if: vars.CI_ROTA_X != 'off'`) e o runner vem de outra (`runs-on: ${{ vars.CI_RUNNER || '<padrão>' }}`). A rota antiga se desliga pelo próprio provedor (ex.: parar os builds de PR no Buildkite, mantendo a branch principal), e **só depois** de trocar a proteção da branch e o `ci.requiredChecks` para os checks da nova: desligar antes deixa os PRs esperando um check que ninguém mais produz.
4. **O check exigido não muda no primeiro dia.** O adaptador lista as duas rotas em `ci.rotas` e mantém `ci.requiredChecks` na antiga até a nova ficar verde em vários PRs junto com ela (e vermelha num erro provocado). A troca é uma linha. Antes de desligar os PRs na rota antiga, confira que todo check exigido em algum tipo de PR (contêineres, migração, E2E afetado) tem produtor na rota nova: build na branch principal não substitui check antes do merge.
5. **Deploy fica numa rota só.** A rota nova faz só gates; quem implanta continua sendo a rota antiga até uma decisão à parte, que segue o [agente de deploy separado](runner-self-hosted-multiprojeto.md#agente-de-deploy-separado-regra-de-ouro-chave-de-deploy-nunca-no-agente-que-roda-pr).
6. **Volta escrita antes.** Um documento no repositório com a ordem exata para desligar a rota nova e, se houve mudança de casa do repositório, para voltar (ver abaixo). A volta termina com conferência: variáveis de ferramentas que guardam o slug (trem de merge, scripts) batendo com o `origin`, e cada ambiente no SHA que o gatilho dele espera: a ponta da branch principal para os de deploy automático, a tag ou o SHA aprovado para os de deploy por tag ou manual (um push no meio da troca de provedor pode ter se perdido).

## Runner de terceiro no Actions (Blacksmith e parecidos)

- Troca só o `runs-on` por um rótulo do provedor; o app dele é instalado na org do GitHub e só atende repositórios de **organização** (conta pessoal não serve). Dê ao app acesso a cada repositório que usa o runner (todos ou os selecionados): sem acesso, os jobs ficam pendentes e caem por tempo esgotado (cerca de 24 h), sem erro claro.
- Os minutos do GitHub não são gastos; o provedor tem cota grátis própria. Confira a cota e o preço por minuto antes e anote no documento da rota.
- O runner é descartável: o que o agente fixo já tinha (banco, navegador, cache quente) precisa ser instalado ou vir de cache. Instale sob demanda, só quando o diff pede.
- Repositório grande: `fetch-depth` limitado e a branch base buscada à parte, com o token só no passo do `fetch` (`persist-credentials: false`), nunca gravado no `.git/config` que o código do PR lê.
- Testes que barram um nome no caminho do checkout (privacidade, marca): o workspace do Actions repete o nome do repositório; rode numa `git worktree` em `$RUNNER_TEMP`.
- PR de fork: a regra vale na **configuração**, porque um fork pode editar o próprio workflow. Use repositório sem fork, org sem fork de privado e a política de PR de fork desligada (`gh api repos/<dono>/<repo>/actions/permissions/fork-pr-workflows-private-repos`). A condição no job é a segunda barreira, e precisa deixar passar os outros eventos, senão `push` e `merge_group` pulam o job e o check exigido fica pendente: `!startsWith(github.event_name, 'pull_request') || github.event.pull_request.head.repo.full_name == github.repository` (o `startsWith` cobre também `pull_request_target`, que roda com segredos e nunca deve passar livre); o script não serve, porque roda o código do PR e a guarda de origem dele só vê o checkout base.
- Desligar a rota não para o que já entrou: depois de virar a chave, espere ou cancele as execuções em andamento e na fila antes de considerar a rota parada.
- Cache de dependências com pacote que se reescreve no `postinstall`: tire o pacote do cache antes do salvamento, senão o próximo job recebe a versão alterada.

## Mudar o repositório de dono (conta pessoal para organização)

Pedido comum junto com a rota nova, porque runners de terceiros exigem org. A transferência leva webhooks, deploy keys, segredos, variáveis e ambientes, e o GitHub redireciona a URL antiga (git e API). Checklist:

| Antes | Depois |
|---|---|
| Retrato: id do repo, ponta da main, webhooks, deploy keys, segredos, variáveis, apps com acesso | Conferir o retrato item a item na casa nova |
| Escrever a volta (transferir de volta, reapontar CI e hospedagem, `git remote`) | Org nova vem com **deploy keys desligadas** por padrão: ligar a política da organização em *Organization → Settings → Member privileges → Deploy keys* (ou o campo `deploy_keys_enabled_for_repositories` da API da org), não na página de deploy keys do repositório, e testar cada chave transferida. A política vale para a org inteira e deixa membros criarem deploy keys em qualquer repositório dela: pede o sim do dono. Se a org pertence a um enterprise, a política do enterprise pode travar a opção; nesse caso, peça ao dono do enterprise |
| Combinar com o dono quais apps reinstalar (os da conta pessoal perdem acesso) | Reinstalar só nos repositórios necessários; cada app pode pedir login no site dele, que é passo do dono |
| | Reapontar o CI que guarda a URL (pipeline do Buildkite), aceitar as duas casas na guarda de origem dos scripts, novo app da hospedagem na org (o antigo fica para a volta) |

Na volta, desligue a rota nova pela variável **antes** de transferir e confira depois. Não conte com o runner de terceiro sumir fora da org: com o runner trocado para um do GitHub, o job roda em qualquer conta e recebe os segredos. Toda troca de provedor da hospedagem, na ida ou na volta, termina reconciliando o ambiente com a ponta da branch principal.

**Nunca** crie outro repositório com o nome antigo na conta antiga: isso quebra o redirecionamento e a volta.

## Use em

[08](../../workflows/08-trocar-ou-acrescentar-provedor.md) (acrescentar uma rota), fila de CI apertada, provedor fora do ar, teste de provedor novo.
