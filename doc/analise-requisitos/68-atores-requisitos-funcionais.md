# 3.2 Atores e requisitos funcionais

- **Issue:** [#68](https://github.com/zLuuuck/mellyx/issues/68)
- **Grupo:** F3 Análise e requisitos
- **Situação:** parcial

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

Quem usa ou interage com o Mellyx (atores) e o que o sistema faz (RF01 a RF22), com prioridade e incremento.

## 6. Atores

| Ator | Tipo | Descrição |
|---|---|---|
| **Administrador** | Humano | Admin de TI da PME. Configura segmentos, sensores, honeypots e regras de alerta. O primeiro é criado na instalação. |
| **Analista** | Humano | Acompanha o painel e os eventos. Somente consulta. |
| **Agente** | Sistema | Serviço no host sensor. Faz enrollment, envia heartbeat, puxa o estado desejado e envia eventos. |
| **Agendador** | Sistema (interno) | Processo do manager que marca sensores offline (RN07) e envia alertas pendentes com retentativa (RN13, RN22). |
| **Serviço de Webhook** | Sistema externo | Recebe os alertas (ex.: Workflows do Teams). |
| **Atacante** | Externo (não usuário) | Interage com o honeypot. Não usa o sistema, mas origina os eventos. Aparece só nos diagramas de sequência. |

## 7. Requisitos funcionais (RF)

Prioridade: **E** = essencial (MVP), **I** = importante, **D** = desejável (trabalho futuro). A coluna **Inc.** indica o incremento em que o RF é entregue (seção 19.3).

| ID | Requisito | Prioridade | Inc. |
|---|---|---|---|
| RF01 | Autenticar o usuário (login e sessão), com limite de tentativas. | E | I1 |
| RF02 | Gerenciar usuários e seus perfis pela interface. | D | futuro |
| RF03 | Cadastrar, editar e remover segmentos (nome, VLAN ID, subrede, gateway, faixa de IPs reservada). | E | I2 |
| RF04 | Gerar token de enrollment de uso único e exibir o comando de instalação do agente, incluindo a impressão digital (fingerprint) do certificado do manager. | E | I1 |
| RF05 | Registrar o sensor a partir do token e emitir uma credencial própria para ele. | E | I1 |
| RF06 | Associar as interfaces do sensor aos segmentos (o sistema deriva a subinterface `eth0.<vlan>`). | E | I2 |
| RF07 | Revogar um sensor. | E | I2 |
| RF08 | Receber heartbeat e exibir o status do sensor (online, offline, revogado). | E | I1 |
| RF09 | Disponibilizar o catálogo **fixo** de perfis de honeypot, versionado no repositório. | E | I2 |
| RF10 | Implantar uma instância de honeypot definindo segmento, perfil e IP (estado desejado). | E | I2 |
| RF11 | O agente deve reconciliar o estado desejado (criar ou remover redes e containers) e reportar o estado atual. | E | I2 |
| RF12 | Listar e remover instâncias de honeypot. | E | I2 |
| RF13 | O agente deve coletar os logs dos honeypots e enviá-los ao manager em lotes curtos. | E | I3 |
| RF14 | Normalizar os eventos de diferentes motores em um esquema comum. | E | I3 (Cowrie), I5 (OpenCanary) |
| RF15 | Classificar cada evento como varredura ou exploração e atribuir severidade. | E | I3 |
| RF16 | Exibir painel e lista de eventos com filtros (período, origem, segmento, classificação, severidade). | E | I3 (lista), I5 (painel) |
| RF17 | Configurar regras de alerta (classificação, severidade mínima, segmento opcional, webhook). | E | I4 |
| RF18 | Enviar alerta por webhook HTTP com corpo JSON, com modelo pronto de Adaptive Card para o Workflows do Teams e retentativa. | E | I4 |
| RF19 | Registrar log de auditoria das ações administrativas e consultá-lo. | I | I5 |
| RF20 | Exportar eventos filtrados em CSV. | D | futuro |
| RF21 | Criar o Administrador inicial na primeira execução, com troca de senha obrigatória no primeiro acesso. | E | I1 |
| RF22 | Alertar quando um sensor ficar offline. | E | I4 |
