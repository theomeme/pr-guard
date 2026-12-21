# PR Guard

Todo PR aberto ou atualizado num repositório monitorado roda uma revisão com Claude. Ela confere o diff contra as regras de arquitetura do repositório e procura brechas. Qualquer `blocker` reprova o check `guard / architecture-guard`. Com esse check obrigatório, o PR não mergeia.

## Como funciona

1. O repositório monitorado chama o workflow reutilizável deste repo em `opened`, `synchronize`, `reopened` e `ready_for_review`. Drafts são ignorados.
2. O job faz checkout da **branch base**, não do PR. Regras, `CLAUDE.md` e `.claude/` vêm do que já foi aprovado, então o PR não consegue afrouxar as regras que o julgam. O código do PR só é lido por `git diff` e `git show`.
3. Claude segue a skill `skill/pr-architecture-guard/SKILL.md` e só pode usar Read, Grep, Glob e git de leitura. Não escreve arquivos nem comenta.
4. O resultado sai como JSON validado por schema. O workflow, não o modelo, decide o veredito: algum `blocker` reprova. Sem resultado válido, reprova também.
5. Um único comentário no PR é criado e depois editado a cada push.

## Instalação

**Uma vez, no repo central** (`theomeme/pr-guard`):

1. Este repositório é público para que repositórios públicos possam chamar o workflow. Ele não guarda segredos.
2. Para usar outro dono, troque `theomeme/pr-guard` em `.github/workflows/architecture-guard.yml` e `templates/caller.yml`.

**Em cada repositório monitorado:**

1. Copie `templates/caller.yml` para `.github/workflows/pr-guard.yml`.
2. Copie `templates/ARCHITECTURE_RULES.md` para a raiz e escreva as regras reais. Faça merge disso antes de esperar que valha: a regra é lida da base.
3. Gere um token da sua assinatura Claude com `claude setup-token` e guarde como secret `CLAUDE_CODE_OAUTH_TOKEN` (`gh secret set CLAUDE_CODE_OAUTH_TOKEN -R dono/repo`). Cada revisão consome o limite da assinatura. Sem esse secret, o guard cai na regra de federação OIDC `github-theomeme`, que dispensa chave mas exige créditos de API.
4. Em Settings → Rules (ou Branch protection), torne obrigatório o check `guard / architecture-guard` na branch principal.

## Limites conhecidos

- PRs vindos de **fork** e do Dependabot não recebem token OIDC, então o job falha neles. Não troque para `pull_request_target`: isso daria secrets a código de terceiros.
- Pushes de cloud agents do Cursor chegam como o bot `cursor`. O workflow lista esse bot em `allowed_bots` da action do Claude, para a revisão rodar também nesses PRs.
- Custo: uma revisão por push. O `concurrency` cancela a anterior quando chega um push novo. O modelo padrão é `claude-sonnet-5-5`. Para trocar, passe `model:` no caller.
- O modelo pode errar. O check reprova, não aprova: um humano continua revisando o PR.
