# 4.7 Protótipo das telas

- **Issue:** [#79](https://github.com/zLuuuck/mellyx/issues/79)
- **Grupo:** F4 Arquitetura e projeto
- **Situação:** parcial

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

Protótipo navegável da interface, num único arquivo HTML: [`79-prototipo-telas.html`](79-prototipo-telas.html) (abre direto no navegador, com dados fictícios).

## Telas do protótipo

Levantadas no arquivo em 24/11/2026 (rotas do HTML):

| Rota | Tela |
|---|---|
| `#/painel` | Painel (eventos por severidade, origens mais ativas, últimos eventos, sensores, primeiros passos) |
| `#/eventos` | Lista de eventos |
| `#/evento` | Detalhe do evento (resumo, linha do tempo da sessão, dados brutos, por que é suspeito, alerta) |
| `#/sensores` | Sensores (adicionar sensor) |
| `#/honeypots` | Iscas implantadas |
| `#/implantar` | Assistente de implantação (segmento, sensor, perfil, revisão) |
| `#/segmentos` | Segmentos (novo segmento) |
| `#/regras` | Regras de alerta |
| `#/excecoes` | Exceções (nova exceção); fora do MVP |
| `#/auditoria` | Auditoria (só Administrador) |

Arquivo: `79-prototipo-telas.html`, 73.390 bytes, data no disco 24/11/2026 00:20, SHA-256 `de12159d75fc7fd0a8867f4b7885e206317d555ba51003616d079caaa584dd9d`.

| 8 Mapeamento de telas (código, tela, perfil, objetivo, rastreabilidade) e regras de navegação | Protótipo, 12.12 | **Falta** | 4 |
| 9 Banco de dados (convenções, DER, regras de integridade, dicionário, rastreabilidade RF × tabelas) e arquitetura | 15, 11 | Faltam dicionário, integridade e rastreabilidade | 6 |
| 10 Telas: critérios de implementação; o protótipo entra rotulado como protótipo | Protótipo de três telas | Existe | 1 |

5c. **Provar a independência do protótipo:** guardar a data de criação das três telas (commit ou arquivo), porque o painel do HoneyWire é parecido e a banca pode perguntar.

## Mapeamento de telas

| Código | Tela | Perfil | Objetivo | UC | RF | No protótipo |
|---|---|---|---|---|---|---|
| TL01 | Login | Todos | Entrar no sistema | UC01 | RF01 | **Falta no protótipo** |
| TL02 | Troca de senha inicial | Administrador | Trocar a senha no primeiro acesso | UC01 | RF21 | **Falta no protótipo** |
| TL03 | Painel | Todos | Visão geral: eventos por severidade, origens, sensores | UC13 | RF16 | `#/painel` |
| TL04 | Lista de eventos | Todos | Filtrar eventos por período, origem, segmento, classificação e severidade | UC13 | RF16 | `#/eventos` |
| TL05 | Detalhe do evento | Todos | Ver sessão, dados normalizados e por que é suspeito | UC13 | RF14, RF15, RF16 | `#/evento` |
| TL06 | Sensores | Administrador (Analista consulta) | Gerar token, ver status, associar interfaces e revogar | UC04, UC05, UC06 | RF04, RF06, RF07, RF08 | `#/sensores` |
| TL07 | Honeypots | Administrador (Analista consulta) | Listar e remover iscas | UC09 | RF12 | `#/honeypots` |
| TL08 | Implantar honeypot | Administrador | Assistente: segmento, sensor, perfil e revisão | UC07, UC08 | RF09, RF10 | `#/implantar` |
| TL09 | Segmentos | Administrador (Analista consulta) | Cadastrar, editar e remover segmentos | UC03 | RF03 | `#/segmentos` |
| TL10 | Regras de alerta | Administrador | Configurar quando alertar e para qual webhook | UC14 | RF17 | `#/regras` |
| TL11 | Auditoria | Administrador | Consultar as ações registradas | UC15 | RF19 | `#/auditoria` |
| TL12 | Exceções | Administrador | Lista de exceções | n/a | n/a (fora do MVP) | `#/excecoes` |

### Regras de navegação e segurança

| Código | Regra | Origem |
|---|---|---|
| RNV01 | Toda tela, menos o login, exige sessão autenticada; sem sessão, volta ao login | RF01 |
| RNV02 | Com troca de senha pendente, o único destino possível é a troca de senha | RF21 |
| RNV03 | Auditoria, implantar e as ações de criar, editar, remover e revogar só aparecem para o Administrador; o servidor confere de novo (a interface não é a única barreira) | RN14 |
| RNV04 | A senha capturada aparece mascarada; mostrar o valor exige ação do Administrador e gera auditoria | RN19 |
| RNV05 | A URL do webhook não aparece para o Analista | §15.2 |
| RNV06 | Remover segmento com instâncias ativas é bloqueado com explicação | RN16 |
| RNV07 | Todo texto que veio da isca é mostrado como texto, nunca como HTML | Modelo de ameaças, P1 |
| RNV08 | Severidade nunca indicada só por cor | RNF13 |

**Diferenças entre o protótipo e o MVP:** faltam o login (TL01) e a troca de senha inicial (TL02). Sobram a tela de exceções (TL12) e a triagem de eventos com estados (NOVO, TRATADO, EXCECAO), que estão fora do MVP (§5.1). O protótipo troca de perfil por um seletor, só para demonstração.
