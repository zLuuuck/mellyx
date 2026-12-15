# 4.4 Diagramas UML

- **Issue:** [#76](https://github.com/zLuuuck/mellyx/issues/76)
- **Grupo:** F4 Arquitetura e projeto
- **Situação:** pronta, falta revisão

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

Diagramas de sequência, estados, atividade e classes, feitos em Mermaid.

## 13. Diagramas UML

### 13.1 Sequência, enrollment do sensor (UC04 + UC05)

```mermaid
sequenceDiagram
    autonumber
    actor ADM as Administrador
    participant FE as Frontend
    participant API as API Manager
    participant DB as Banco
    participant AG as Agente (sensor)

    ADM->>FE: Gerar token de enrollment
    FE->>API: POST /tokens
    API->>DB: grava hash do token (expira em 24 h)
    API-->>FE: token + comando de instalação (exibidos uma vez)
    ADM->>AG: executa comando de instalação no sensor
    AG->>AG: valida certificado do manager pela fingerprint (RNF02)
    AG->>API: POST /sensores/enroll {token, hostname, interfaces}
    API->>DB: busca token por hash
    alt token válido (RN04)
        API->>DB: cria Sensor, marca token como usado
        API-->>AG: {sensor_id, credencial}
        AG->>AG: armazena credencial localmente
        loop a cada 30 s
            AG->>API: POST /sensores/{id}/heartbeat
        end
    else token inválido, expirado ou usado
        API->>DB: registra tentativa na auditoria
        API-->>AG: 401 Unauthorized
    end
```

### 13.2 Sequência, implantação e reconciliação (UC08 + UC10)

```mermaid
sequenceDiagram
    autonumber
    actor ADM as Administrador
    participant API as API Manager
    participant DB as Banco
    participant AG as Agente
    participant DK as Docker (sensor)

    ADM->>API: POST /instancias {segmento, sensor, perfil, ip}
    API->>API: valida RN02, RN05, RN06
    API->>DB: grava instância (desejado=ATIVA, atual=PENDENTE) + auditoria
    API-->>ADM: 201 Created

    loop a cada 30 s
        AG->>API: GET /sensores/{id}/estado-desejado
        API-->>AG: lista de instâncias desejadas
        AG->>DK: lista containers gerenciados
        AG->>AG: calcula diferença (desejado × atual)
        opt instância faltando
            AG->>DK: cria rede macvlan (se não existir)
            AG->>DK: cria e inicia container do perfil
        end
        opt instância sobrando (removida no manager)
            AG->>DK: para e remove container
        end
        AG->>API: POST /instancias/estado {id: ATIVA | FALHA | REMOVIDA}
        API->>DB: atualiza estado atual
    end
```

### 13.3 Sequência, evento e alerta (UC12)
```mermaid
sequenceDiagram
    autonumber
    actor ATK as Atacante
    participant HP as Honeypot (Cowrie)
    participant AG as Agente
    participant API as API Manager
    participant DB as Banco
    participant SCH as Agendador
    participant WH as Webhook (Workflows do Teams)

    ATK->>HP: tentativa de login SSH
    HP->>HP: grava cowrie.login.failed no log JSON
    AG->>HP: lê novas linhas do log (a cada 2 a 5 s)
    AG->>API: POST /eventos (lote com chave de idempotência, credencial do sensor)
    alt manager indisponível
        AG->>AG: guarda lote em buffer local e tenta depois (RNF11)
    else manager disponível
        API->>API: normaliza (NormalizadorCowrie) e classifica (RN09, RN10)
        API->>DB: grava eventos, ignorando chave repetida (RN20)
        API->>DB: avalia regras ativas e cria alerta PENDENTE se não houver duplicata em 5 min (RN12)
        API-->>AG: 202 Accepted
    end
    loop a cada poucos segundos
        SCH->>DB: busca alertas PENDENTES
        SCH->>WH: POST com Adaptive Card (senha mascarada, RN19)
        alt falha
            SCH->>DB: incrementa tentativas, até 3 com espera crescente (RN13)
        else sucesso
            SCH->>DB: status ENVIADO
        end
    end
```

> [!note] Por que o webhook saiu da requisição do agente
> Na v3, a API enviava o webhook antes de responder ao agente. Com Gunicorn síncrono, um webhook lento prende workers e atrasa todos os sensores. Na v4, a API só grava o alerta como PENDENTE e o agendador envia (RN22), um padrão conhecido como *outbox*.

### 13.4 Estados do sensor

```mermaid
stateDiagram-v2
    [*] --> ONLINE: enrollment com token válido
    ONLINE --> OFFLINE: 3 heartbeats perdidos (RN07)
    OFFLINE --> ONLINE: heartbeat recebido
    ONLINE --> REVOGADO: administrador revoga (RN08)
    OFFLINE --> REVOGADO: administrador revoga (RN08)
    REVOGADO --> [*]
```

### 13.5 Estados da instância de honeypot

```mermaid
stateDiagram-v2
    [*] --> PENDENTE: administrador implanta
    PENDENTE --> ATIVA: agente criou o container
    PENDENTE --> FALHA: erro ao criar
    FALHA --> PENDENTE: administrador tenta novamente
    ATIVA --> FALHA: container parou inesperadamente
    ATIVA --> REMOVENDO: administrador remove
    FALHA --> REMOVENDO: administrador remove
    REMOVENDO --> REMOVIDA: agente removeu o container
    ATIVA --> REMOVIDA: sensor revogado, agente remove (RN08, RN21)
    REMOVIDA --> [*]
```

### 13.6 Atividade, classificação de evento (RN09, RN10, RN20)

```mermaid
flowchart TD
    A([Evento normalizado]) --> K{Chave de idempotência<br/>já gravada?}
    K -- sim --> X([Ignorar reenvio (RN20)])
    K -- não --> B{Tipo reconhecido?}
    B -- não --> I[INDEFINIDA, MÉDIA<br/>guarda dados brutos] --> Z([Gravar])
    B -- sim --> C{Autenticação, comando,<br/>download ou payload?}
    C -- não --> D[VARREDURA, MÉDIA] --> Z
    C -- sim --> E{Comando executado<br/>ou download?}
    E -- sim --> F[EXPLORACAO, CRÍTICA] --> Z
    E -- não --> L{Login com sucesso em perfil<br/>com credenciais restritas?}
    L -- sim --> F
    L -- não --> G[EXPLORACAO, ALTA] --> Z
```

> [!note] A agregação de varredura (RN11) saiu do fluxo do MVP. Quando voltar, entra como entidade `INCIDENTE` que agrupa eventos, sem apagar nenhum (RN01).

### 13.7 Diagrama de classes (domínio e serviços principais)

```mermaid
classDiagram
    direction LR

    class Usuario {
        +UUID id
        +String nome
        +String email
        -String senhaHash
        +Perfil perfil
        +bool ativo
        +autenticar(senha) bool
    }

    class Segmento {
        +UUID id
        +String nome
        +int vlanId
        +String subrede
        +String gateway
        +String faixaInicio
        +String faixaFim
        +proximoIpLivre() String
        +contemIp(ip) bool
    }

    class Sensor {
        +UUID id
        +String nome
        +String hostname
        -String credencialHash
        +StatusSensor status
        +DateTime ultimoHeartbeat
        +registrarHeartbeat()
        +revogar()
        +estaOffline(agora) bool
    }

    class TokenEnrollment {
        +UUID id
        -String tokenHash
        +DateTime expiraEm
        +DateTime usadoEm
        +ehValido(agora) bool
        +consumir()
    }

    class InterfaceSensor {
        +UUID id
        +String interfacePai
        +ModoRede modo
        +bool suportaMacvlan
    }

    class PerfilHoneypot {
        +UUID id
        +String nome
        +Motor motor
        +String imagem
        +List~int~ portas
    }

    class InstanciaHoneypot {
        +UUID id
        +String ip
        +String mac
        +EstadoDesejado desejado
        +EstadoAtual atual
        +marcarParaRemocao()
    }

    class Evento {
        +UUID id
        +String chaveIdempotencia
        +String sessao
        +DateTime ocorridoEm
        +String ipOrigem
        +int portaDestino
        +String servico
        +String acao
        +Classificacao classificacao
        +Severidade severidade
        +JSON dadosBrutos
    }

    class RegraAlerta {
        +UUID id
        +String nome
        +Classificacao classificacao
        +Severidade severidadeMinima
        +UUID segmentoId
        -String webhookUrl
        +bool ativa
        +atende(evento) bool
    }

    class Alerta {
        +UUID id
        +TipoAlerta tipo
        +StatusEnvio status
        +int tentativas
        +int ocorrencias
    }

    class Normalizador {
        <<interface>>
        +normalizar(bruto) Evento
    }
    class NormalizadorCowrie {
        +normalizar(bruto) Evento
    }
    class NormalizadorOpenCanary {
        +normalizar(bruto) Evento
    }

    class ServicoClassificacao {
        +classificar(evento) Evento
    }

    class ServicoAlerta {
        +avaliar(evento)
        +enviarPendentes()
        -ehDuplicado(alerta) bool
    }

    Normalizador <|.. NormalizadorCowrie
    Normalizador <|.. NormalizadorOpenCanary

    Usuario "1" --> "*" TokenEnrollment : emite
    TokenEnrollment "0..1" --> "0..1" Sensor : registra
    Sensor "1" *-- "*" InterfaceSensor
    Segmento "1" <-- "*" InterfaceSensor : alcança
    InterfaceSensor "1" o-- "*" InstanciaHoneypot : hospeda
    PerfilHoneypot "1" <-- "*" InstanciaHoneypot : usa
    InstanciaHoneypot "1" --> "*" Evento : gera
    RegraAlerta "0..1" --> "*" Alerta : origina
    Evento "0..1" <-- "*" Alerta : refere
    Sensor "0..1" <-- "*" Alerta : refere

    ServicoClassificacao ..> Evento
    ServicoAlerta ..> RegraAlerta
    ServicoAlerta ..> Alerta
```

> [!tip] Ponto a destacar na banca
> O `Normalizador` é uma interface com uma implementação por motor (padrão Strategy). Adicionar um novo motor de honeypot = escrever um novo normalizador, sem mexer no resto. É uma decisão de projeto defensável e mostra aplicação de engenharia de software.

> [!note] Enumerações
> `EstadoDesejado` ∈ {ATIVA, REMOVIDA}; `EstadoAtual` ∈ {PENDENTE, ATIVA, FALHA, REMOVENDO, REMOVIDA}. São tipos diferentes: o administrador só expressa intenção; o agente relata o que existe.

## Quadros de rastreabilidade

### UC x classes

| UC | Classes |
|---|---|
| UC01 | Usuario |
| UC03 | Segmento |
| UC04 | TokenEnrollment, Usuario |
| UC05 | Sensor, TokenEnrollment, InterfaceSensor |
| UC06 | Sensor, InstanciaHoneypot |
| UC07 | PerfilHoneypot |
| UC08 | InstanciaHoneypot, Segmento, InterfaceSensor, PerfilHoneypot |
| UC09 | InstanciaHoneypot |
| UC10 | InstanciaHoneypot, Sensor |
| UC11 | Sensor |
| UC12 | Evento, Normalizador, NormalizadorCowrie, NormalizadorOpenCanary, ServicoClassificacao, ServicoAlerta, RegraAlerta, Alerta |
| UC13 | Evento, Sensor, InstanciaHoneypot |
| UC14 | RegraAlerta, Segmento |
| UC15 | (LOG_AUDITORIA existe no DER, mas não há classe; ver nota) |
| UC16 | ServicoAlerta, Alerta, Sensor |

**Nota:** o diagrama de classes não tem a classe da auditoria, que existe no DER (`LOG_AUDITORIA`) e é usada pelo UC15 e por toda ação administrativa (RN15). Proposta: acrescentar a classe `RegistroAuditoria` no redesenho do D.2.

### Diagramas x UC

| Diagrama | UC |
|---|---|
| §13.1 Enrollment do sensor | UC04, UC05, UC11 |
| §13.2 Implantação e reconciliação | UC08, UC10 |
| §13.3 Evento e alerta | UC12, UC16 |
| §13.4 Estados do sensor | UC05, UC06, UC11 |
| §13.5 Estados da instância | UC08, UC09, UC10 |
| §13.6 Atividade: classificação de evento | UC12 |

**UC sem diagrama de sequência:** UC01, UC03, UC06, UC07, UC09, UC13, UC14 e UC15. São fluxos simples de cadastro e consulta. O Hemobridge faz sequência dos fluxos principais, não de todos; vale decidir no D.2 se o UC06 (revogação, que mexe no agente) ganha diagrama próprio.
