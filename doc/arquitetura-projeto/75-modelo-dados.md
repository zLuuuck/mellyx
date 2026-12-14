# 4.3 Modelo de dados

- **Issue:** [#75](https://github.com/zLuuuck/mellyx/issues/75)
- **Grupo:** F4 Arquitetura e projeto
- **Situação:** parcial

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

As entidades, os relacionamentos e as restrições do banco de dados.

## 15. Modelo de dados

### 15.1 Diagrama entidade-relacionamento

```mermaid
erDiagram
    USUARIO ||--o{ TOKEN_ENROLLMENT : emite
    USUARIO ||--o{ LOG_AUDITORIA : gera
    TOKEN_ENROLLMENT |o--o| SENSOR : registra
    SENSOR ||--|{ INTERFACE_SENSOR : possui
    SEGMENTO ||--o{ INTERFACE_SENSOR : "alcançado por"
    INTERFACE_SENSOR ||--o{ INSTANCIA_HONEYPOT : hospeda
    PERFIL_HONEYPOT ||--o{ INSTANCIA_HONEYPOT : define
    INSTANCIA_HONEYPOT ||--o{ EVENTO : gera
    REGRA_ALERTA |o--o{ ALERTA : origina
    SEGMENTO |o--o{ REGRA_ALERTA : filtra
    EVENTO |o--o{ ALERTA : dispara
    SENSOR |o--o{ ALERTA : "offline de"

    USUARIO {
        uuid id PK
        varchar nome
        varchar email UK
        varchar senha_hash
        varchar perfil "ADMIN ou ANALISTA"
        bool ativo
        bool troca_senha_pendente
        timestamp criado_em
    }
    SEGMENTO {
        uuid id PK
        varchar nome
        int vlan_id UK
        cidr subrede
        inet gateway
        inet faixa_inicio
        inet faixa_fim
        varchar descricao
    }
    TOKEN_ENROLLMENT {
        uuid id PK
        varchar token_hash UK
        timestamp expira_em
        timestamp usado_em
        uuid criado_por FK
        uuid sensor_id FK
    }
    SENSOR {
        uuid id PK
        varchar nome
        varchar hostname
        varchar credencial_hash
        varchar status "ONLINE OFFLINE REVOGADO"
        timestamp ultimo_heartbeat
        varchar versao_agente
        timestamp registrado_em
    }
    INTERFACE_SENSOR {
        uuid id PK
        uuid sensor_id FK
        uuid segmento_id FK
        varchar interface_pai "ex eth0.10"
        bool suporta_macvlan
        varchar modo "MACVLAN ou PORTMAP"
    }
    PERFIL_HONEYPOT {
        uuid id PK
        varchar nome UK
        varchar motor "COWRIE ou OPENCANARY"
        varchar imagem
        jsonb portas
        jsonb config_padrao
    }
    INSTANCIA_HONEYPOT {
        uuid id PK
        uuid interface_id FK
        uuid perfil_id FK
        inet ip
        macaddr mac
        varchar estado_desejado
        varchar estado_atual
        varchar mensagem_erro
        timestamp atualizado_em
    }
    EVENTO {
        uuid id PK
        uuid instancia_id FK
        varchar chave_idempotencia UK
        varchar sessao
        timestamp ocorrido_em
        timestamp recebido_em
        inet ip_origem
        int porta_origem
        int porta_destino
        varchar servico
        varchar acao
        varchar classificacao
        varchar severidade
        jsonb dados_brutos
    }
    REGRA_ALERTA {
        uuid id PK
        varchar nome
        varchar classificacao
        varchar severidade_minima
        uuid segmento_id FK "nulo = todos"
        varchar webhook_url "mascarada ao Analista"
        bool ativa
    }
    ALERTA {
        uuid id PK
        uuid regra_id FK "nulo se SENSOR_OFFLINE"
        uuid evento_id FK "nulo se offline"
        uuid sensor_id FK "nulo se evento"
        varchar tipo "EVENTO ou SENSOR_OFFLINE"
        varchar status_envio "PENDENTE ENVIADO FALHA"
        int tentativas
        int ocorrencias
        timestamp criado_em
    }
    LOG_AUDITORIA {
        uuid id PK
        uuid usuario_id FK "nulo se ator nao humano"
        varchar ator "USUARIO AGENTE SISTEMA"
        varchar acao
        varchar entidade
        uuid entidade_id
        inet ip
        timestamp registrado_em
    }
```

### 15.2 Observações de modelagem

- **Faixa de IPs como atributo do Segmento** (e não entidade separada): simplifica o modelo; um segmento tem uma faixa reservada. Se precisar de várias faixas, vira entidade (trabalho futuro).
- **Unicidade de IP:** índice único parcial em `INSTANCIA_HONEYPOT(ip)` onde `estado_atual <> 'REMOVIDA'` implementa a RN02 no banco, não só na aplicação.
- **ALERTA com dois FKs opcionais:** uma restrição `CHECK` garante que exatamente um entre `evento_id` e `sensor_id` esteja preenchido.
- **Auditoria imutável (RN15):** o usuário da aplicação no banco tem apenas `INSERT` e `SELECT` em `LOG_AUDITORIA`, sem `UPDATE`/`DELETE`.
- **Índices para o painel:** `EVENTO(ocorrido_em)`, `EVENTO(ip_origem)`, `EVENTO(classificacao, severidade)`.
- **Idempotência (RN20):** `UNIQUE` em `EVENTO(chave_idempotencia)`; o lote do agente usa `INSERT ... ON CONFLICT DO NOTHING`.
- **Deduplicação (RN12):** a janela de 5 min é resolvida no banco (restrição única ou trava consultiva), não em memória, porque o Gunicorn roda vários workers.
- **Estados separados:** `estado_desejado` ∈ {ATIVA, REMOVIDA}; `estado_atual` ∈ {PENDENTE, ATIVA, FALHA, REMOVENDO, REMOVIDA}, com `CHECK` em cada coluna.
- **Alerta de sensor offline:** `regra_id` nulo; o destino é o webhook padrão configurado na instalação.
- **MAC fixo:** o manager gera o MAC da instância ao implantar e o agente o reaplica, para que recriar o container não mude o MAC.
- **`vlan_id` único:** vale para o MVP (um site, MACVLAN). Com PORTMAP ou vários sites, vira anulável e a unicidade passa a ser por sensor.
- **Webhook como segredo:** `webhook_url` não aparece para o Analista; cifrar em repouso é trabalho futuro.

> [!tip] Onde entra a disciplina de Programação em Banco de Dados
> Restrições `CHECK`, índice parcial e permissões por papel entram no MVP porque implementam regras. *View* do painel e *trigger* de auditoria só se a disciplina exigir; fora isso, ficam fora do caminho crítico.

## Dicionário de dados

Base do dicionário para o Projeto Lógico (cap. 9). Tipos e chaves vêm do DER da §15.1; as restrições NOT NULL e CHECK seguem a §15.2 e as regras de negócio, e são **proposta** a confirmar na migração do I1. A coluna "Pessoal" marca dado pessoal (ver `../analise-requisitos/135-protecao-dados-lgpd.md`).

### USUARIO

Quem acessa o painel.

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| nome | varchar | NOT NULL | Nome de exibição | sim |
| email | varchar | NOT NULL, UNIQUE | Login do usuário | sim |
| senha_hash | varchar | NOT NULL | Hash Argon2id da senha (RNF09) |  |
| perfil | varchar | NOT NULL, CHECK ADMIN ou ANALISTA | Perfil de acesso (RN14) |  |
| ativo | bool | NOT NULL, padrão true | Usuário pode entrar |  |
| troca_senha_pendente | bool | NOT NULL | Obriga trocar a senha no primeiro acesso (RF21) |  |
| criado_em | timestamp | NOT NULL | Data de criação |  |

### SEGMENTO

Uma VLAN monitorada.

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| nome | varchar | NOT NULL | Nome do segmento |  |
| vlan_id | int | NOT NULL, UNIQUE, CHECK 1 a 4094 | Número da VLAN (único no MVP, §15.2) |  |
| subrede | cidr | NOT NULL | Subrede da VLAN |  |
| gateway | inet | NOT NULL | Gateway da VLAN |  |
| faixa_inicio | inet | NOT NULL | Início da faixa reservada para iscas (RN03) |  |
| faixa_fim | inet | NOT NULL | Fim da faixa reservada (RN03) |  |
| descricao | varchar |  | Texto livre |  |

### TOKEN_ENROLLMENT

Token de uso único para registrar um sensor.

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| token_hash | varchar | NOT NULL, UNIQUE | Hash do token; o token só aparece uma vez (RN04) |  |
| expira_em | timestamp | NOT NULL | Validade, padrão 24 h (RN04) |  |
| usado_em | timestamp |  | Preenchido ao consumir; nulo = não usado |  |
| criado_por | uuid | FK USUARIO, NOT NULL | Quem gerou |  |
| sensor_id | uuid | FK SENSOR | Sensor registrado com este token |  |

### SENSOR

Host com o agente.

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| nome | varchar | NOT NULL | Nome de exibição |  |
| hostname | varchar | NOT NULL | Nome do host informado pelo agente |  |
| credencial_hash | varchar | NOT NULL | Hash da credencial própria do sensor |  |
| status | varchar | NOT NULL, CHECK ONLINE, OFFLINE ou REVOGADO | Status (RF08, RN07, RN08) |  |
| ultimo_heartbeat | timestamp |  | Último sinal recebido |  |
| versao_agente | varchar |  | Versão do agente |  |
| registrado_em | timestamp | NOT NULL | Data do enrollment |  |

### INTERFACE_SENSOR

Interface do sensor ligada a um segmento.

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| sensor_id | uuid | FK SENSOR, NOT NULL | Sensor dono |  |
| segmento_id | uuid | FK SEGMENTO | Segmento associado (RF06); nulo = sem associação |  |
| interface_pai | varchar | NOT NULL | Interface usada como parent, por exemplo eth0.10 |  |
| suporta_macvlan | bool | NOT NULL | Declarado pelo agente (RN06) |  |
| modo | varchar | NOT NULL, CHECK MACVLAN ou PORTMAP | Modo de rede (PORTMAP é futuro) |  |

### PERFIL_HONEYPOT

Catálogo fixo de iscas (RF09).

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| nome | varchar | NOT NULL, UNIQUE | Nome do perfil |  |
| motor | varchar | NOT NULL, CHECK COWRIE ou OPENCANARY | Motor da isca |  |
| imagem | varchar | NOT NULL | Imagem fixada por digest (RN23) |  |
| portas | jsonb | NOT NULL | Serviços e portas expostos |  |
| config_padrao | jsonb |  | Configuração do motor |  |

### INSTANCIA_HONEYPOT

Uma isca implantada.

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| interface_id | uuid | FK INTERFACE_SENSOR, NOT NULL | Onde a isca roda |  |
| perfil_id | uuid | FK PERFIL_HONEYPOT, NOT NULL | Perfil usado |  |
| ip | inet | NOT NULL; único entre as não removidas (índice parcial) | IP da isca (RN02) |  |
| mac | macaddr | NOT NULL | MAC fixado pelo manager (§15.2) |  |
| estado_desejado | varchar | NOT NULL, CHECK ATIVA ou REMOVIDA | Intenção do Administrador |  |
| estado_atual | varchar | NOT NULL, CHECK PENDENTE, ATIVA, FALHA, REMOVENDO ou REMOVIDA | Relatado pelo agente |  |
| mensagem_erro | varchar |  | Motivo da FALHA |  |
| atualizado_em | timestamp | NOT NULL | Última mudança |  |

### EVENTO

Interação com uma isca.

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| instancia_id | uuid | FK INSTANCIA_HONEYPOT, NOT NULL | Isca tocada |  |
| chave_idempotencia | varchar | NOT NULL, UNIQUE | Hash da instância com a linha bruta (RN20) |  |
| sessao | varchar |  | Sessão do motor (linha do tempo) |  |
| ocorrido_em | timestamp | NOT NULL, índice | Hora na isca |  |
| recebido_em | timestamp | NOT NULL | Hora na API (mede o RNF10) |  |
| ip_origem | inet | NOT NULL, índice | Quem tocou a isca | sim |
| porta_origem | int |  | Porta de origem |  |
| porta_destino | int |  | Porta da isca |  |
| servico | varchar |  | SSH, HTTP, FTP |  |
| acao | varchar |  | Ação normalizada (login, comando, download) |  |
| classificacao | varchar | NOT NULL, CHECK SESSAO, VARREDURA, EXPLORACAO ou INDEFINIDA; índice | RN09 |  |
| severidade | varchar | NOT NULL, CHECK INFO, MEDIA, ALTA ou CRITICA; índice | RN10 |  |
| dados_brutos | jsonb | NOT NULL | Linha original, nunca descartada (RN01); contém a senha em claro (RN19) | sim |

### REGRA_ALERTA

Quando gerar alerta.

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| nome | varchar | NOT NULL | Nome da regra |  |
| classificacao | varchar | NOT NULL | Classificação que dispara |  |
| severidade_minima | varchar | NOT NULL | Severidade a partir da qual dispara |  |
| segmento_id | uuid | FK SEGMENTO | Filtro; nulo = todos os segmentos |  |
| webhook_url | varchar | NOT NULL | Destino; segredo, oculto ao Analista |  |
| ativa | bool | NOT NULL | Regra ligada |  |

### ALERTA

Alerta a enviar ou enviado.

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| regra_id | uuid | FK REGRA_ALERTA | Nulo se SENSOR_OFFLINE |  |
| evento_id | uuid | FK EVENTO | Nulo se SENSOR_OFFLINE |  |
| sensor_id | uuid | FK SENSOR | Nulo se o alerta é de evento |  |
| tipo | varchar | NOT NULL, CHECK EVENTO ou SENSOR_OFFLINE | Tipo do alerta |  |
| status_envio | varchar | NOT NULL, CHECK PENDENTE, ENVIADO ou FALHA | Situação do envio (RN13, RN22) |  |
| tentativas | int | NOT NULL, padrão 0, CHECK até 3 | Tentativas de envio (RN13) |  |
| ocorrencias | int | NOT NULL, padrão 1 | Contador da deduplicação (RN12) |  |
| criado_em | timestamp | NOT NULL | Data de criação |  |

### LOG_AUDITORIA

Registro imutável das ações (RN15).

| Coluna | Tipo | Restrição | Descrição | Pessoal |
|---|---|---|---|---|
| id | uuid | PK | Identificador |  |
| usuario_id | uuid | FK USUARIO | Nulo se o ator não é humano |  |
| ator | varchar | NOT NULL, CHECK USUARIO, AGENTE ou SISTEMA | Quem agiu |  |
| acao | varchar | NOT NULL | O que foi feito |  |
| entidade | varchar | NOT NULL | Tabela afetada |  |
| entidade_id | uuid |  | Registro afetado |  |
| ip | inet |  | IP de quem agiu | sim |
| registrado_em | timestamp | NOT NULL | Quando |  |

## Regras de integridade

Onde cada regra é garantida: no banco, quando dá, ou na aplicação, quando envolve mais de uma tabela.

| Código | Regra | Como é garantida | Origem |
|---|---|---|---|
| RI01 | IP único entre as instâncias não removidas | Índice único parcial em INSTANCIA_HONEYPOT(ip) onde estado_atual <> REMOVIDA | RN02 |
| RI02 | IP da instância dentro da faixa reservada do segmento | Aplicação, ao implantar (envolve duas tabelas) | RN02 |
| RI03 | Faixa reservada contida na subrede e sem o gateway | CHECK em SEGMENTO: faixa_inicio << subrede, faixa_fim << subrede, faixa_inicio <= faixa_fim e gateway fora da faixa | RN03 |
| RI04 | Alerta refere exatamente um entre evento e sensor | CHECK em ALERTA: (evento_id IS NULL) <> (sensor_id IS NULL) | §15.2 |
| RI05 | Alerta de sensor offline não tem regra | CHECK em ALERTA: tipo = SENSOR_OFFLINE se e só se regra_id IS NULL | RN07, §15.2 |
| RI06 | Evento não se repete | UNIQUE em EVENTO(chave_idempotencia); lote com INSERT ... ON CONFLICT DO NOTHING | RN20 |
| RI07 | Um alerta por origem, instância e classificação em 5 min | Restrição única ou trava consultiva no banco, nunca em memória | RN12 |
| RI08 | Auditoria imutável | Usuário da aplicação com só INSERT e SELECT em LOG_AUDITORIA | RN15 |
| RI09 | Segmento com instâncias ativas não pode ser removido | FK com ON DELETE RESTRICT e checagem na aplicação | RN16 |
| RI10 | Estados válidos | CHECK nas colunas de estado, status, perfil, motor, modo, classificação e severidade | §15.2 |
| RI11 | VLAN única | UNIQUE em SEGMENTO(vlan_id) no MVP | §15.2 |
| RI12 | Token e e-mail únicos | UNIQUE em TOKEN_ENROLLMENT(token_hash) e USUARIO(email) | RN04 |
| RI13 | Instância só em interface MACVLAN compatível | Aplicação, ao implantar | RN05, RN06 |
| RI14 | No máximo 3 tentativas de envio | CHECK em ALERTA(tentativas) e lógica do agendador | RN13 |

## Rastreabilidade RF x tabelas

| RF | Tabelas |
|---|---|
| RF01 | USUARIO, LOG_AUDITORIA |
| RF02 (futuro) | USUARIO |
| RF03 | SEGMENTO, LOG_AUDITORIA |
| RF04 | TOKEN_ENROLLMENT |
| RF05 | SENSOR, TOKEN_ENROLLMENT, INTERFACE_SENSOR |
| RF06 | INTERFACE_SENSOR, SEGMENTO |
| RF07 | SENSOR, INSTANCIA_HONEYPOT, LOG_AUDITORIA |
| RF08 | SENSOR |
| RF09 | PERFIL_HONEYPOT |
| RF10 | INSTANCIA_HONEYPOT, INTERFACE_SENSOR, PERFIL_HONEYPOT, SEGMENTO |
| RF11 | INSTANCIA_HONEYPOT |
| RF12 | INSTANCIA_HONEYPOT, LOG_AUDITORIA |
| RF13 | EVENTO |
| RF14 | EVENTO |
| RF15 | EVENTO |
| RF16 | EVENTO, INSTANCIA_HONEYPOT, INTERFACE_SENSOR, SEGMENTO |
| RF17 | REGRA_ALERTA, SEGMENTO |
| RF18 | ALERTA, REGRA_ALERTA |
| RF19 | LOG_AUDITORIA |
| RF20 (futuro) | EVENTO |
| RF21 | USUARIO |
| RF22 | ALERTA, SENSOR |

Toda tabela aparece em pelo menos um RF, e todo RF tem tabela.
