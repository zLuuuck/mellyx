# 2.5 Metodologia de desenvolvimento

- **Issue:** [#65](https://github.com/zLuuuck/mellyx/issues/65)
- **Grupo:** F2 Fundamentação teórica
- **Situação:** fechada

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

Como o Mellyx é desenvolvido: especificação sequencial (F1 a F4) e construção iterativa e incremental com fluxo Kanban, com os marcos do Processo Unificado só como datas de controle.

### 19.1 Metodologia

**Descrição honesta (é assim que vai na monografia):** a especificação foi feita de forma sequencial (requisitos, regras, casos de uso, UML e modelo de dados antes do código, fases 1 a 4 da EAP v2). A construção segue **desenvolvimento iterativo e incremental, com fluxo Kanban** (Sommerville, 2018; Anderson, 2010). Os quatro marcos do Processo Unificado (concepção, elaboração, construção e transição; Kruchten, 2003) são usados só como **datas de controle**, sem os artefatos extras do processo. Sem cerimônias de Scrum: não há equipe que as justifique.

**Quadro Kanban (GitHub Projects):** Backlog > Pronto para fazer > Fazendo (**limite de 2 itens**) > Revisão e teste > Feito. Cada item pertence a um incremento (I0 a I6).

**Cadência:** revisão curta ao fim de cada incremento (o que ficou pronto, o que mudou, o que foi cortado), registrada no repositório. Incrementos de **uma a duas semanas** no recesso.

**Definição de pronto:**
1. O fluxo do incremento funciona no lab e pode ser demonstrado.
2. Regras determinísticas tocadas pelo incremento têm teste automatizado passando.
3. Migração do banco aplicada e versionada.
4. Endpoints novos descritos no contrato da API.

**Qualidade:** pytest para unidade e para integração da API com PostgreSQL real em container; integração contínua no GitHub Actions (lint, testes, build das imagens); registro de decisão de arquitetura (ADR) curto para cada decisão do I0 (seção 11.4).

## Decisão (24/11/2026)

Mantemos a metodologia como está escrita: iterativa e incremental, com Kanban e marcos do Processo Unificado. Consideramos outros enquadramentos (OpenUP com Kanban, espiral, Scrum adaptado, Scrumban, modelo V e PSP como complemento) e decidimos não mudar agora, porque o processo real seria o mesmo e só o nome mudaria.
