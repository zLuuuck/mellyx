# ADR 0002: Cowrie na porta 22 pelo sysctl do container

- **Situação:** Aceito
- **Data:** 20/11/2026 (PoC); registrado em 24/11/2026
- **Issue:** [#85](https://github.com/zLuuuck/mellyx/issues/85)

## Contexto

O Cowrie escuta por padrão na porta 2222. Na macvlan não há mapeamento de portas, então a isca precisa escutar direto na 22. As opções eram dar a capability `NET_BIND_SERVICE` ou liberar portas baixas no namespace do container.

## Decisão

Usar o sysctl `net.ipv4.ip_unprivileged_port_start=0` no namespace do container, com `CapDrop: ALL` e nenhuma capability. A porta é configurada por `COWRIE_SSH_LISTEN_ENDPOINTS=tcp:22:interface=0.0.0.0`.

## Consequências

- O container não ganha privilégio (RNF03).
- O sysctl vale só para o namespace do container, não para o host.

## Evidência

PoC de 20/11/2026: SSH respondeu na porta 22 com o banner esperado (verificação 1.4 do relatório).
