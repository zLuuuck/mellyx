# Como dividimos o trabalho

- **Grupo:** F1 Gerência do projeto
- **Situação:** em vigor desde 14/12/2026

## Quem somos

O Mellyx é o TCC de Análise e Desenvolvimento de Sistemas (UTP) de **Lucas** ([@zLuuuck](https://github.com/zLuuuck)) e **Caio** ([@cfarze](https://github.com/cfarze)). Os dois respondem pelo projeto inteiro na banca; a divisão abaixo diz quem conduz cada frente no dia a dia.

## Divisão por frente

| Frente | Quem conduz | O que inclui |
|---|---|---|
| Agente (Go) | Lucas | Enrollment, heartbeat, reconciliação do estado desejado, coleta de logs, buffer local e revogação |
| Manager: API e banco | Lucas | API, modelo de dados e migrações, normalização, classificação, alertas e agendador |
| Contrato da API | Lucas | Descrição OpenAPI dos endpoints ([documento 78](../arquitetura-projeto/78-contrato-api.md)), que é a fronteira entre as duas frentes |
| CI e decisões técnicas | Lucas | GitHub Actions e os registros de decisão ([ADRs](../arquitetura-projeto/adr/README.md)) |
| Frontend (React + TypeScript) | Caio | Todas as telas: login, sensores, segmentos, instâncias, assistente de implantação, eventos, regras de alerta, painel e auditoria, a partir do [protótipo](../arquitetura-projeto/79-prototipo-telas.md) |
| Acessibilidade e uso sem internet | Caio | Itens do frontend no I6 |
| Sensor do laboratório | Caio | A VM sensor no notebook dele, ligada em trunk às VLANs |
| Instalador e pacote de entrega | Lucas | Instalador do sensor em Go (subcomando `install` do agente) e o manager em um .zip com o compose |
| Manual de instalação e uso | Caio | Com base nos [pré-requisitos de instalação](../arquitetura-projeto/74-componentes-implantacao.md) |
| Validação | Os dois | Testes funcionais e experimentos no laboratório |
| Projeto Lógico e documento final | Os dois | O Projeto Lógico da disciplina, que depois recebe a implementação, a avaliação e a conclusão |
| Demonstração na banca | Os dois | Roteiro, ensaio e apresentação ao vivo |

Uma frente ter quem conduz não impede o outro de ajudar: a divisão serve para cada tarefa ter um responsável claro no quadro.

## A fronteira entre frontend e backend

As duas frentes conversam **só pelo contrato da API**:

1. O Lucas descreve cada endpoint no contrato antes de implementá-lo.
2. A partir do contrato, sobe um **servidor de mentira** (mock), que responde com dados de exemplo no formato combinado. Assim o frontend avança sem esperar o backend ficar pronto.
3. Quando o endpoint real fica pronto, o frontend troca o mock pela API de verdade, sem mudar o formato dos dados.

Se uma tela precisar de um dado que o contrato não tem, a mudança entra primeiro no contrato, num PR revisado pelos dois.

## Prazos que dependem um do outro

Cada incremento termina com uma demonstração no laboratório, e várias delas passam por uma tela. Por isso essas telas fecham **antes** da demonstração do incremento:

| Incremento | Demonstração | Tela necessária |
|---|---|---|
| I1 | O sensor aparece ONLINE na interface | Login e tela de sensores |
| I2 | A isca criada pela interface responde na VLAN | Segmentos, instâncias e assistente de implantação |
| I3 | Um ataque aparece classificado na interface | Lista e detalhe de eventos |
| I4 | O alerta chega no Teams | Regras de alerta |

## Como trabalhamos

* **Uma branch por issue**, e nada direto na `main`. Cada mudança entra por pull request (PR), revisado pelo outro. Detalhes em [`fluxo-de-trabalho.md`](fluxo-de-trabalho.md).
* **Uso de IA:** podemos usar assistentes de IA para escrever código e documentação, mas **nenhuma IA faz commit, push ou PR**. Regras em [`../politica-uso-ia.md`](../politica-uso-ia.md).
* **Quadro:** cada issue tem um responsável no [GitHub Projects](https://github.com/users/zLuuuck/projects/2), com as horas planejadas e as reais.

## O laboratório

Usamos dois notebooks: o do Lucas como host do manager e o do Caio com a VM sensor. Com isso, a demonstração mostra o **modo distribuído**: o agente, no sensor, inicia a conexão com o manager, que nunca entra nas VLANs monitoradas. Os cuidados de rede (cabo no sensor, modo promíscuo na VM e repasse das tags de VLAN) estão no [documento 74](../arquitetura-projeto/74-componentes-implantacao.md).

## A banca

A banca é **prática**: mostramos o Mellyx funcionando ao vivo, com o agente, as iscas e a interface, sem slides. Isso muda o fim do planejamento:

* O roteiro da demonstração ao vivo e o ensaio dos dois substituem os slides.
* Funcionar **sem internet** passa a ser prioridade, porque a demonstração acontece fora do laboratório e o sensor não deve depender de baixar nada na hora.
* A demonstração gravada do MVP fica como reserva, caso algo do ambiente falhe no dia.
* Se a sala não tiver internet, o alerta para o Teams não sai. Como mostrar o alerta nesse caso ainda está a definir.

## O que não mudou

O escopo do MVP, a regra de corte e a meta de 31/01/2027 para o MVP continuam os mesmos da [legenda do planejamento](../gh-project-planejamento/legenda-plan.md). Com duas pessoas, o tempo que sobrar vai para qualidade, e não para escopo novo.
