# ADR 0004: Credenciais aceitas pelo Cowrie

- **Situação:** Proposto (decisão adiada para o perfil do Cowrie)
- **Data:** 20/11/2026 (PoC); registrado em 24/11/2026
- **Issue:** [#85](https://github.com/zLuuuck/mellyx/issues/85)

## Contexto

A severidade de `cowrie.login.success` (RN10) depende de quais credenciais a isca aceita. A imagem 3.1.7 não traz `etc/userdb.txt`, então vale o `userdb.example` embutido, cuja última regra (`*:x:*`) aceita qualquer usuário com qualquer senha.

## Decisão

Proposta: o perfil do Cowrie do Mellyx traz um `userdb.txt` próprio, com credenciais restritas; aí o login bem-sucedido passa a CRÍTICA. Até o perfil existir, o login bem-sucedido fica ALTA.

## Consequências

- A RN10 volta a fazer sentido.
- Escolher credenciais plausíveis é decisão de projeto do perfil.

## Evidência

PoC de 20/11/2026: causa identificada na leitura do código do Cowrie.
