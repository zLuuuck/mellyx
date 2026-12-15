# ADRs do Mellyx

ADR (Architecture Decision Record) é um registro curto de uma decisão técnica: o contexto, a decisão e as consequências. Cada bloqueador técnico (B) da PoC vira um ADR (issue #85, I0.5). Rascunhos de 24/11/2026, feitos a partir do relatório da PoC e da §11.4 da especificação de origem; ainda passam por revisão.

| ADR | Bloqueador | Situação |
|---|---|---|
| [0001](0001-b9-agente-em-go.md) | B9 Agente em Go ou Python | Aceito, com regra de saída |
| [0002](0002-b3-cowrie-porta-22.md) | B3 Cowrie na porta 22 dentro da macvlan | Aceito |
| [0003](0003-b1-varredura-syn.md) | B1 Varredura SYN e descoberta por ARP | Aceito (vira limitação) |
| [0004](0004-b7-userdb-do-cowrie.md) | B7 `userdb` do Cowrie | Proposto (decisão adiada) |
| [0005](0005-b8-flask-ou-fastapi.md) | B8 Flask ou FastAPI | Em aberto (início do I1) |

B2, B4, B5 e B6 ainda não foram testados ou ficaram parciais na PoC (relatório da PoC, seção 5) e ganham ADR quando forem respondidos.
