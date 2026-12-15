# Documentação do Mellyx

Aqui está a especificação pública do Mellyx: requisitos, regras de negócio, casos de uso, arquitetura, decisões técnicas e a forma como trabalhamos. O que é o projeto, em poucas linhas, está no [README do repositório](../README.md).

## Por onde começar

Para quem está chegando ao projeto, esta ordem de leitura dá uma visão completa em pouco tempo:

1. [Legenda do planejamento](gh-project-planejamento/legenda-plan.md): o que significa cada código (F1, I2, RF05, RN04, UC08 e outros) e como o trabalho está organizado.
2. [Como dividimos o trabalho](gerencia-projeto/trabalho-em-dupla.md) e [como trabalhamos no repositório](gerencia-projeto/fluxo-de-trabalho.md).
3. [Política de uso de IA](politica-uso-ia.md): nenhuma IA faz commit, push ou PR.
4. [Cenário e lacuna](analise-requisitos/67-cenario-lacuna.md): o problema que o Mellyx resolve.
5. [Arquitetura cliente e servidor](arquitetura-projeto/73-arquitetura-cliente-servidor.md) e [componentes e implantação](arquitetura-projeto/74-componentes-implantacao.md).
6. Para o frontend: [protótipo das telas](arquitetura-projeto/79-prototipo-telas.md) (abra o [HTML](arquitetura-projeto/79-prototipo-telas.html) no navegador), [casos de uso](analise-requisitos/71-casos-de-uso.md) e [contrato da API](arquitetura-projeto/78-contrato-api.md).
7. [Glossário](glossario.md), sempre que aparecer um termo desconhecido.

## Pastas

| Pasta | Grupo do planejamento | O que tem |
|---|---|---|
| [`gh-project-planejamento/`](gh-project-planejamento/legenda-plan.md) | | Legenda dos códigos do planejamento no GitHub |
| [`gerencia-projeto/`](gerencia-projeto/) | F1 Gerência do projeto | Divisão do trabalho e fluxo de trabalho no repositório |
| [`fundamentacao-teorica/`](fundamentacao-teorica/) | F2 Fundamentação teórica | Cowrie e OpenCanary, soluções existentes, trabalhos relacionados e metodologia |
| [`analise-requisitos/`](analise-requisitos/) | F3 Análise e requisitos | Cenário, atores, requisitos funcionais e não funcionais, regras de negócio, casos de uso e escopo do MVP |
| [`arquitetura-projeto/`](arquitetura-projeto/) | F4 Arquitetura e projeto | Arquitetura, implantação, modelo de dados, UML, stack, contrato da API, protótipo e [ADRs](arquitetura-projeto/adr/README.md) |

Cada documento começa com a issue correspondente e a sua situação (parcial, pronta, falta revisão). Muitos ainda são rascunhos e vão mudar.

## O que não está publicado

Alguns materiais ficam fora do repositório: as referências bibliográficas e os PDFs (por direitos autorais), o texto da monografia em andamento, rascunhos ainda não revisados e anotações pessoais. Os documentos daqui citam as fontes da web por link.

## Mapa das seções

Os documentos citam números de seção (por exemplo, §11.3) do nosso documento de especificação de origem, que não é publicado. Esta tabela mostra onde cada seção está agora:

| Seção da especificação | Onde está |
|---|---|
| §1 O que é o Mellyx | [`analise-requisitos/67-cenario-lacuna.md`](analise-requisitos/67-cenario-lacuna.md) |
| §2.1 e §2.2 Problema | [`analise-requisitos/67-cenario-lacuna.md`](analise-requisitos/67-cenario-lacuna.md) |
| §3.1 Lacuna que o Mellyx ocupa | [`analise-requisitos/67-cenario-lacuna.md`](analise-requisitos/67-cenario-lacuna.md) |
| §6 Atores | [`analise-requisitos/68-atores-requisitos-funcionais.md`](analise-requisitos/68-atores-requisitos-funcionais.md) |
| §7 Requisitos funcionais | [`analise-requisitos/68-atores-requisitos-funcionais.md`](analise-requisitos/68-atores-requisitos-funcionais.md) |
| §8 Requisitos não funcionais | [`analise-requisitos/69-requisitos-nao-funcionais.md`](analise-requisitos/69-requisitos-nao-funcionais.md) |
| §25.1 nota sobre LGPD | [`analise-requisitos/69-requisitos-nao-funcionais.md`](analise-requisitos/69-requisitos-nao-funcionais.md) |
| §9 Regras de negócio | [`analise-requisitos/70-regras-negocio.md`](analise-requisitos/70-regras-negocio.md) |
| §10 Casos de uso | [`analise-requisitos/71-casos-de-uso.md`](analise-requisitos/71-casos-de-uso.md) |
| §5 Escopo e delimitação | [`analise-requisitos/72-mvp-trabalhos-futuros.md`](analise-requisitos/72-mvp-trabalhos-futuros.md) |
| §14 Limitações | [`analise-requisitos/72-mvp-trabalhos-futuros.md`](analise-requisitos/72-mvp-trabalhos-futuros.md) |
| §20 Trabalhos futuros | [`analise-requisitos/72-mvp-trabalhos-futuros.md`](analise-requisitos/72-mvp-trabalhos-futuros.md) |
| §11.1 Componentes e decisões de arquitetura | [`arquitetura-projeto/73-arquitetura-cliente-servidor.md`](arquitetura-projeto/73-arquitetura-cliente-servidor.md) |
| §11.2 Modos de rede | [`arquitetura-projeto/74-componentes-implantacao.md`](arquitetura-projeto/74-componentes-implantacao.md) |
| §11.3 Modos de implantação | [`arquitetura-projeto/74-componentes-implantacao.md`](arquitetura-projeto/74-componentes-implantacao.md) |
| §15 Modelo de dados | [`arquitetura-projeto/75-modelo-dados.md`](arquitetura-projeto/75-modelo-dados.md) |
| §13 Diagramas UML | [`arquitetura-projeto/76-diagramas-uml.md`](arquitetura-projeto/76-diagramas-uml.md) |
| §11.4 Bloqueadores técnicos | [`arquitetura-projeto/77-stack.md`](arquitetura-projeto/77-stack.md) |
| §12 Tecnologias e justificativas | [`arquitetura-projeto/77-stack.md`](arquitetura-projeto/77-stack.md) |
| §19.1 Definição de pronto | [`arquitetura-projeto/78-contrato-api.md`](arquitetura-projeto/78-contrato-api.md) |
| §25.1 capítulos 8 e 10 do Projeto Lógico | [`arquitetura-projeto/79-prototipo-telas.md`](arquitetura-projeto/79-prototipo-telas.md) |
| §27 passo 5c | [`arquitetura-projeto/79-prototipo-telas.md`](arquitetura-projeto/79-prototipo-telas.md) |
| §9.1 Mapeamento de classificação | [`fundamentacao-teorica/62-cowrie-opencanary.md`](fundamentacao-teorica/62-cowrie-opencanary.md) |
| §12.16 Motores de isca | [`fundamentacao-teorica/62-cowrie-opencanary.md`](fundamentacao-teorica/62-cowrie-opencanary.md) |
| §3.1 Como é feito hoje | [`fundamentacao-teorica/63-solucoes-existentes.md`](fundamentacao-teorica/63-solucoes-existentes.md) |
| §3.2 e §3.2.1 Plataformas de gestão centralizada | [`fundamentacao-teorica/63-solucoes-existentes.md`](fundamentacao-teorica/63-solucoes-existentes.md) |
| §3.2.6 Quadro comparativo | [`fundamentacao-teorica/63-solucoes-existentes.md`](fundamentacao-teorica/63-solucoes-existentes.md) |
| §3.2.2 Precursor conceitual | [`fundamentacao-teorica/64-trabalhos-relacionados.md`](fundamentacao-teorica/64-trabalhos-relacionados.md) |
| §3.2.3 Movimentação lateral | [`fundamentacao-teorica/64-trabalhos-relacionados.md`](fundamentacao-teorica/64-trabalhos-relacionados.md) |
| §3.2.4 Honeypots em containers | [`fundamentacao-teorica/64-trabalhos-relacionados.md`](fundamentacao-teorica/64-trabalhos-relacionados.md) |
| §3.2.5 TCCs e dissertações no Brasil | [`fundamentacao-teorica/64-trabalhos-relacionados.md`](fundamentacao-teorica/64-trabalhos-relacionados.md) |
| §3.2.7 Protocolo de busca | [`fundamentacao-teorica/64-trabalhos-relacionados.md`](fundamentacao-teorica/64-trabalhos-relacionados.md) |
| §19.1 Metodologia | [`fundamentacao-teorica/65-metodologia.md`](fundamentacao-teorica/65-metodologia.md) |
