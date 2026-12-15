# ADR 0003: Varredura SYN e descoberta por ARP não geram evento

- **Situação:** Aceito (limitação declarada)
- **Data:** 20/11/2026 (PoC); registrado em 24/11/2026
- **Issue:** [#85](https://github.com/zLuuuck/mellyx/issues/85)

## Contexto

O argumento do "alerta ao primeiro toque" supõe que qualquer varredura gera evento. Cowrie e OpenCanary são aplicações e só veem conexões aceitas; a varredura SYN não completa o handshake.

## Decisão

Declarar como limitação: varredura SYN (`nmap -sS`) e descoberta por ARP (`nmap -sn`) não geram evento; o atacante só aparece ao conectar (`-sT`, `-sV`). Um sniffer de SYN e ARP no agente fica como trabalho futuro.

## Consequências

- Limitação 3 atualizada (documento 72); a antiga limitação 13, que repetia a 3, foi retirada.
- A matriz de detecção (E1) mede o que cada técnica gera.

## Evidência

PoC de 20/11/2026: `nmap -sS` gerou zero eventos; `nmap -sn` também não; `-sT` e `-sV` geraram.
