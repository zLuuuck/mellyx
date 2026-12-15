# Política de uso de IA no Mellyx

Nós, Lucas e Caio, usamos assistentes de IA (como o Claude Code) no desenvolvimento do Mellyx. Este documento diz o que a IA pode fazer, o que não pode e como declaramos esse uso. As mesmas regras, escritas para a própria IA ler, estão em [`AGENTS.md`](../AGENTS.md), na raiz do repositório.

## A regra principal

> **Nenhuma IA faz commit, push, pull request (PR) ou merge neste repositório.**

A IA ajuda a escrever. Quem decide o que entra no histórico do projeto somos nós, e por isso cada commit é feito à mão por um de nós dois. Assim, todo commit tem um autor humano que leu a mudança e consegue explicá-la.

## O que a IA pode fazer

| Pode | Exemplo |
|---|---|
| Escrever e alterar código, testes e documentação | Criar um componente da interface, um teste ou um trecho de documentação |
| Sugerir a mensagem de commit | Propor `feat(frontend): tela de sensores` no padrão do [`.gitmessage`](../.gitmessage), para um de nós copiar |
| Escrever changelog e texto de PR | Resumir o que mudou numa branch, para um de nós revisar e publicar |
| Revisar e explicar | Apontar erros, explicar um trecho de código, rodar testes e comandos de leitura |

## O que a IA não pode fazer

* Executar `git commit` ou qualquer comando que crie ou reescreva commits (`merge`, `rebase`, `cherry-pick`, `revert`, `am`, `tag`).
* Executar `git push`, em qualquer branch.
* Criar, aprovar ou fazer merge de PR.
* Alterar issues, milestones, releases ou configurações do repositório no GitHub.
* Tomar sozinha as decisões de arquitetura e de segurança. Ela pode sugerir; nós decidimos e registramos a decisão num ADR (registro de decisão de arquitetura).

## Como o trabalho chega na `main`

1. Um de nós cria uma branch para a issue, no formato `tipo/numero-assunto` (por exemplo, `feat/93-tela-sensores`).
2. O trabalho acontece nessa branch, com ou sem ajuda de IA.
3. Um de nós faz os commits à mão, usando ou não a mensagem sugerida pela IA.
4. Quem fez a mudança faz o push da branch e abre o PR.
5. O outro revisa. Com a revisão e a integração contínua (CI) aprovadas, um de nós faz o merge na `main`.

Ninguém faz commit direto na `main`.

## As travas

Uma regra escrita pode ser esquecida, então temos três travas que se somam:

| Trava | Onde | O que faz |
|---|---|---|
| Instruções para a IA | [`AGENTS.md`](../AGENTS.md) e [`CLAUDE.md`](../CLAUDE.md) | O assistente lê as regras ao abrir o repositório |
| Bloqueio no Claude Code | [`.claude/settings.json`](../.claude/settings.json) | O Claude Code recusa `git commit`, `git push`, `gh pr create` e comandos parecidos |
| Teste na CI | [`.github/workflows/sem-commit-de-ia.yml`](../.github/workflows/sem-commit-de-ia.yml) | Reprova o PR se algum commit tiver a assinatura de um assistente de IA (`Co-Authored-By`) ou se o texto do PR tiver o rodapé de um assistente |

Nenhuma trava é perfeita. A que de fato garante a regra é a revisão do PR por um de nós.

## Como declaramos o uso de IA

* **Em cada PR:** o template tem o campo "Uso de IA nesta mudança", onde dizemos o que a IA fez e onde.
* **Na monografia:** uma declaração de uso de IA, montada a partir desses registros.
* **Nos commits, não:** como o commit é feito por uma pessoa, ele não leva a assinatura `Co-Authored-By` de um assistente. A declaração fica no PR.

## Se uma IA fizer um commit por engano

Se o commit ainda não foi enviado (sem push), desfaça o commit mantendo as mudanças e refaça à mão:

```bash
git reset --soft HEAD~1   # desfaz o último commit; os arquivos continuam alterados
git commit                # commit feito por você, com a mensagem revisada
```

Se o commit já foi enviado, o teste da CI vai reprovar o PR. Nesse caso, combinamos entre nós como corrigir a branch antes do merge.
