# 4.6 Contrato da API

- **Issue:** [#78](https://github.com/zLuuuck/mellyx/issues/78)
- **Grupo:** F4 Arquitetura e projeto
- **Situação:** aberta, acompanha a construção

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

Descrição de cada endpoint da API (OpenAPI), mantida a cada incremento a partir do I1.

4. Endpoints novos descritos no contrato da API.

## Rascunho dos endpoints

Primeira lista dos endpoints, tirada dos diagramas de sequência (§13.1 a §13.3) e dos casos de uso. **Não é o contrato:** o contrato é a especificação OpenAPI, versionada no repositório a partir do I1 e atualizada antes de cada merge. Esta lista serve para planejar o I1 e o I2.

| Quem chama | Método | Rota | Autenticação | UC | RF |
|---|---|---|---|---|---|
| Agente | POST | /api/v1/sensores/enroll | Token de enrollment | UC05 | RF05 |
| Agente | POST | /api/v1/sensores/{id}/heartbeat | Credencial do sensor | UC11 | RF08 |
| Agente | GET | /api/v1/sensores/{id}/estado-desejado | Credencial do sensor | UC10 | RF11 |
| Agente | POST | /api/v1/sensores/{id}/instancias/estado | Credencial do sensor | UC10 | RF11 |
| Agente | POST | /api/v1/eventos | Credencial do sensor | UC12 | RF13 |
| Painel | POST | /api/v1/sessao | Nenhuma (login) | UC01 | RF01 |
| Painel | DELETE | /api/v1/sessao | Sessão | UC01 | RF01 |
| Painel | POST | /api/v1/usuarios/eu/senha | Sessão | UC01 | RF21 |
| Painel | GET, POST | /api/v1/segmentos | Sessão (POST só Administrador) | UC03 | RF03 |
| Painel | PUT, DELETE | /api/v1/segmentos/{id} | Sessão, Administrador | UC03 | RF03 |
| Painel | POST | /api/v1/tokens | Sessão, Administrador | UC04 | RF04 |
| Painel | GET | /api/v1/sensores | Sessão | UC13 | RF08 |
| Painel | PUT | /api/v1/sensores/{id}/interfaces/{interface_id} | Sessão, Administrador | UC05 | RF06 |
| Painel | POST | /api/v1/sensores/{id}/revogar | Sessão, Administrador | UC06 | RF07 |
| Painel | GET | /api/v1/perfis | Sessão | UC07 | RF09 |
| Painel | GET, POST | /api/v1/instancias | Sessão (POST só Administrador) | UC08, UC09 | RF10, RF12 |
| Painel | DELETE | /api/v1/instancias/{id} | Sessão, Administrador | UC09 | RF12 |
| Painel | GET | /api/v1/eventos | Sessão | UC13 | RF16 |
| Painel | GET | /api/v1/eventos/{id} | Sessão | UC13 | RF16 |
| Painel | POST | /api/v1/eventos/{id}/revelar-credencial | Sessão, Administrador | UC13 | RF16 |
| Painel | GET, POST | /api/v1/regras | Sessão, Administrador | UC14 | RF17 |
| Painel | PUT, DELETE | /api/v1/regras/{id} | Sessão, Administrador | UC14 | RF17 |
| Painel | GET | /api/v1/auditoria | Sessão, Administrador | UC15 | RF19 |

**Decisões a tomar no I1:**

1. **Prefixo `/api/v1`:** proposta para poder evoluir a API sem quebrar agentes antigos.
2. **Relato do estado:** a especificação de origem usa `POST /instancias/estado` (§13.2); aqui vai sob o sensor, para ficar claro de quem é o relato.
3. **Eventos:** a especificação de origem e a PoC usam `POST /eventos`, com o sensor identificado pela credencial. Manter, ou passar para `/sensores/{id}/eventos` por coerência com o item 2.
4. **Respostas do agente:** `202 Accepted` no lote de eventos (§13.3) e `401` para credencial revogada (§13.1), que dispara a RN21 no agente.
5. **`revelar-credencial`:** existe para a RN19 gerar auditoria; não pode ser um simples GET.
