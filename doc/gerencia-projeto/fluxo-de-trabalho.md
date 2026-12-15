# Como trabalhamos no repositório

- **Grupo:** F1 Gerência do projeto (gerência de configuração)
- **Situação:** em vigor; atualizado em 14/12/2026 para o trabalho em dupla

## O que é

As regras de como o código e a documentação entram no repositório `zLuuuck/mellyx`, que nós dois (Lucas e Caio) seguimos. É a gerência de configuração do projeto.

## Branches

| Branch | Uso |
|---|---|
| `main` | Sempre funcionando. **Ninguém faz commit direto nela**: só recebe mudanças por pull request (PR) |
| `tipo/numero-assunto` | Uma branch por issue, por exemplo `feat/91-token-enrollment` ou `docs/68-requisitos-funcionais` |

A `main` fica protegida no GitHub: exige PR, revisão do outro e a CI (integração contínua) verde.

## Commits

* Padrão Conventional Commits, com o modelo em [`.gitmessage`](../../.gitmessage) (ativar com `git config commit.template .gitmessage`).
* Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `ci`, `build`, `chore`.
* Todo commit aponta para a sua issue no rodapé: `Refs #N` enquanto a issue continua aberta, `Closes #N` quando o commit a conclui.
* **Os commits são feitos por um de nós, à mão.** Uma IA pode sugerir a mensagem, mas nunca executa o commit (ver [`../politica-uso-ia.md`](../politica-uso-ia.md)).

## Pull requests

1. Quem fez a mudança faz o push da branch e abre o PR. O template em [`.github/pull_request_template.md`](../../.github/pull_request_template.md) pede: o que muda, como testamos, o checklist (CI, testes das regras, migração, contrato da API, horas reais) e o uso de IA.
2. **O outro revisa.** O PR do Lucas é revisado pelo Caio, e o do Caio pelo Lucas. Quem revisa precisa entender a mudança, porque os dois respondem por todo o projeto na banca.
3. Com a revisão e a CI aprovadas, um de nós faz o merge. O PR fecha a issue com `Closes #N`.

## Documentação

* A documentação pública fica em [`doc/`](../README.md).
* Rascunhos, referências e anotações pessoais ficam numa pasta interna, fora do git. Quando um documento amadurece, a versão publicável vem para `doc/`.
* Referências bibliográficas e PDFs nunca vão para o git, por direitos autorais.

## Versões

* Proposta: versionamento semântico (`MAJOR.MINOR.PATCH`) para o agente e o manager, com uma tag por incremento demonstrado (por exemplo, `v0.1.0` no fim do I1). A decidir.

## Labels e quadro

Os códigos, as labels e as colunas do Kanban estão na [legenda do planejamento](../gh-project-planejamento/legenda-plan.md). A divisão de trabalho está em [`trabalho-em-dupla.md`](trabalho-em-dupla.md).
