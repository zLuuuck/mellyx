# ADR 0001: Agente em Go

- **Situação:** Aceito, com regra de saída
- **Data:** 20/11/2026 (PoC); registrado em 24/11/2026
- **Issue:** [#85](https://github.com/zLuuuck/mellyx/issues/85)

## Contexto

O agente roda no sensor e fala com o Docker. Em Python, o sensor precisaria do interpretador e das dependências; em Go, vira um binário único, sem dependências. A comparação com o HoneyWire (E7), feito em Go, também pesa.

## Decisão

O agente é escrito em Go. O manager continua em Python. **Regra de saída:** a PoC foi feita com apoio de IA e não mede o esforço de escrever o código à mão; se a reescrita do agente feita pelo Lucas estourar as horas reservadas no I0, o agente volta para Python, sem retrabalho no manager.

## Consequências

- Binário estático executado como serviço do sistema (RNF04; B6).
- Duas linguagens no projeto; o contrato da API entre agente e manager precisa ser explícito (#78).
- Cerca de 15 h para aprender Go, dentro do I0.
- Falta registrar as horas da reescrita: _preencher_.

## Evidência

PoC de 20/11/2026: o agente em Go cumpriu o escopo do I0, inclusive iscas em duas VLANs por uma porta trunk emulada; 42 verificações automatizadas aprovadas. Binário de 7,2 MB.
