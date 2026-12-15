# 4.1 Arquitetura cliente e servidor e estado desejado

- **Issue:** [#73](https://github.com/zLuuuck/mellyx/issues/73)
- **Grupo:** F4 Arquitetura e projeto
- **Situação:** parcial

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

Como as partes conversam: o agente é o cliente e sempre inicia a conexão, o manager é o servidor, e o agente reconcilia o estado desejado.

## 11. Arquitetura

### 11.1 Componentes e implantação

```mermaid
flowchart TB
    subgraph GER["Segmento de gerência"]
        NGX["Nginx<br/>TLS + estáticos"]
        FE["Frontend React + TS<br/>(build Vite)"]
        API["API Flask<br/>(Gunicorn)"]
        SCH["Agendador<br/>(offline, envio de alertas)"]
        DB[("PostgreSQL")]
        NGX --> FE
        NGX --> API --> DB
        SCH --> DB
    end

    subgraph SEN["Host sensor (porta trunk)"]
        AG["Agente Mellyx"]
        DK["Docker Engine"]
        H1["Cowrie<br/>VLAN 10, macvlan"]
        H2["OpenCanary<br/>VLAN 20, macvlan"]
        AG --> DK
        DK --> H1 & H2
        H1 -. log .-> AG
        H2 -. log .-> AG
    end

    ADMIN["Administrador / Analista<br/>(navegador)"] --> NGX
    AG == "HTTPS, sempre iniciado<br/>pelo agente" ==> NGX
    SCH -- "webhook HTTPS" --> TEAMS["Webhook<br/>(Workflows do Teams)"]
    ATK["Atacante<br/>(host comprometido na VLAN 10)"] -. "SSH / scan" .-> H1
```

**Decisões de arquitetura:**
- **Cliente e servidor, com a conexão sempre iniciada pelo agente:** o agente, no sensor, é o cliente; o manager é o servidor. O manager nunca abre conexão com os segmentos monitorados. Basta **uma regra de firewall de saída por segmento** (sensor para manager, uma porta, TLS). As imagens das iscas chegam pré-carregadas pelo instalador, para não exigir outra saída (B4).
- **Deploy por pull (estado desejado):** o manager guarda o que deveria estar rodando; o agente consulta periodicamente e reconcilia com o Docker local. Isso permite deploy sem o manager alcançar o sensor.
- **Normalização no manager, não no agente:** o agente só encaminha o log bruto com metadados (instância, motor). Assim, mudar regra de normalização ou classificação não exige atualizar todos os agentes.
- **Alertas fora da requisição (RN22):** a API grava o alerta como PENDENTE e o agendador envia; um webhook lento não segura o recebimento de eventos.
- **Dois ritmos no agente:** envio de eventos em lotes curtos (2 a 5 s, RNF10) e reconciliação a cada 30 s.
- **Um sensor, várias VLANs:** com o sensor numa porta trunk, cada VLAN vira uma subinterface 802.1Q (`eth0.10`, `eth0.20`) e uma rede macvlan do Docker aponta para ela; o próprio Docker cria a subinterface quando o `parent` tem ponto ([Docker Docs, macvlan](https://docs.docker.com/engine/network/drivers/macvlan/)).
- **Ponto único:** se o manager cai, perco painel e alerta, mas o agente guarda os eventos (RNF11). Como é detecção, degrada de forma suave.
