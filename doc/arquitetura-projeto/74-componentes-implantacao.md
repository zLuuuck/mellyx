# 4.2 Componentes e modos de implantação

- **Issue:** [#74](https://github.com/zLuuuck/mellyx/issues/74)
- **Grupo:** F4 Arquitetura e projeto
- **Situação:** pronta, falta revisão

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

Os componentes do Mellyx e os dois modos de implantação: tudo na mesma máquina ou sensor separado.

### 11.2 Modos de rede das instâncias

| Modo | Quando usar | Como o honeypot aparece na rede | Restrições |
|---|---|---|---|
| **MACVLAN** (padrão) | Sensor cabeado, preferencialmente em porta trunk | Host independente, com IP e MAC próprios na VLAN | Interface cabeada; porta do switch sem limite de MACs (port security); modo promíscuo permitido no hypervisor |
| **PORTMAP** (trabalho futuro) | Sensor sem suporte a macvlan (ex.: notebook no Wi-Fi) | Serviços abertos no IP do próprio sensor | Uma instância por porta; o "host isca" é o próprio sensor |

### 11.3 Modos de implantação: all-in-one × distribuído

**Pergunta que motivou a seção:** o honeypot roda no mesmo PC do manager? Separar em outro host encarece o projeto?

**Decisão:** o **sensor é um papel, não uma máquina**. O agente pode rodar no mesmo host do manager ou em outro. O código é o mesmo nos dois casos, e o agente sempre fala com a API pela rede, como cliente que inicia a conexão, mesmo quando está na mesma máquina.

| Modo | Como fica | Quando usar | Custo |
|---|---|---|---|
| **All-in-one** (padrão para PME) | Um host com manager + agente. A placa de rede fica numa **porta trunk**; a VLAN de gerência tem IP no host, e as VLANs monitoradas viram subinterfaces **sem IP**, usadas só como `parent` das redes macvlan | PME com um único ponto de presença | Um equipamento |
| **Distribuído** (o da nossa demonstração) | Manager num host da gerência; um ou mais sensores em outros pontos (outro switch, outro prédio, notebook em modo PORTMAP) | Redes com VLANs que não chegam a um único switch; mais de um site | Um host por ponto de presença |

**Por que o all-in-one funciona:** as iscas são containers com IP e MAC próprios em cada VLAN (seção 11.2). Para a rede, cada uma é um host independente, mesmo estando fisicamente no mesmo equipamento do manager.

> [!warning] Riscos do all-in-one e como mitigamos (viram regras)
> 1. **O host vira um ponto com presença L2 em todas as VLANs monitoradas.** Se ele for comprometido, o atacante alcança todos os segmentos e o banco. Mitigação: as subinterfaces das VLANs monitoradas **não têm IP** no host (RN18), `ip_forward` desligado, e os serviços do manager escutam **só no IP da gerência**.
> 2. **Fuga de container.** Uma fuga levaria o atacante ao host que guarda o manager. Mitigação: baixa/média interação sem sistema real (RNF03), containers sem privilégio, sem montar diretórios do host além do de logs.
> 3. **Isolamento que ajuda:** por comportamento do kernel, o host não conversa com os próprios containers macvlan pela rede da VLAN ([Docker Docs, macvlan](https://docs.docker.com/engine/network/drivers/macvlan/)). Aqui isso é vantagem: uma isca comprometida não tem caminho direto de rede até o host.
> 4. **Ponto único:** host fora do ar significa manager e todas as iscas fora do ar. Aceitável para detecção em PME; o modo distribuído resolve.
>
> Com essas regras, a RN17 passa a dizer "host **dedicado ao Mellyx**", e não "sensor dedicado".

**No laboratório (atualizado em 14/12/2026, com o trabalho em dupla):** usamos dois notebooks. O do Lucas é o host do manager, na VLAN de gerência. O do Caio roda uma VM sensor com o agente e as iscas, ligada em trunk às VLANs monitoradas. Assim a demonstração mostra o modo distribuído: o agente atravessa a segmentação iniciando a conexão, e o manager nunca entra nas VLANs.

Cuidados desse laboratório, que entram no manual:

* **O sensor precisa de cabo.** O trunk e as redes macvlan não funcionam em Wi-Fi (limitação 7), então o notebook do sensor precisa de porta Ethernet ou de um adaptador USB.
* **A VM precisa receber as VLANs.** Placa da VM em modo bridge, com o modo promíscuo liberado ("Allow All" no VirtualBox), e a placa do notebook repassando as tags 802.1Q.
* **O notebook do manager é o ponto único da demonstração.** Mantemos cópia do banco e do compose para remontar rápido.

## Diagrama de implantação

Diagrama UML de implantação: os nós físicos ou virtuais e o que roda em cada um. O Mermaid não tem diagrama de implantação nativo; abaixo vai uma aproximação, com os estereótipos UML no rótulo. No Projeto Lógico, redesenhamos em ferramenta UML (D.2).

### Modo tudo em um (padrão para PME)

```mermaid
flowchart TB
    subgraph HOST["«device» Host dedicado ao Mellyx (porta trunk)"]
        subgraph DOCKER["«executionEnvironment» Docker Engine"]
            NGX["«container» Nginx"]
            API["«container» API Flask + Gunicorn"]
            SCH["«container» Agendador"]
            DB[("«container» PostgreSQL")]
            C1["«container» Isca Cowrie, macvlan em eth0.10"]
            C2["«container» Isca OpenCanary, macvlan em eth0.20"]
        end
        AG["«executable» Agente Mellyx (Go, serviço do sistema)"]
    end
    NAV["«device» Estação do Administrador (navegador)"]
    WH["«device» Workflows do Teams (externo)"]
    NAV -- "HTTPS, VLAN de gerência" --> NGX
    AG -- "HTTPS, sempre iniciado pelo agente" --> NGX
    AG -- "socket local do Docker" --> DOCKER
    SCH -- "HTTPS (webhook)" --> WH
```

### Modo distribuído (o da nossa demonstração)

```mermaid
flowchart LR
    subgraph M["«device» Host do manager (VLAN de gerência)"]
        MGR["«executionEnvironment» Docker: Nginx, API, Agendador, PostgreSQL"]
    end
    subgraph S1["«device» Sensor 1 (porta trunk)"]
        A1["«executable» Agente"] --> D1["«executionEnvironment» Docker: iscas"]
    end
    subgraph S2["«device» Sensor 2 (outro switch)"]
        A2["«executable» Agente"] --> D2["«executionEnvironment» Docker: iscas"]
    end
    A1 -- "HTTPS, iniciado pelo agente" --> MGR
    A2 -- "HTTPS, iniciado pelo agente" --> MGR
```

## Pré-requisitos de instalação (base do manual)

Base para o manual de instalação (I6.4, #120). Reúne o que a §11.2, a §11.3, a §17 e o RNF12 pedem antes do comando de instalação.

| Pré-requisito | Por quê | Origem |
|---|---|---|
| Host dedicado ao Mellyx, sem serviços de produção | O agente controla o Docker local | RN17 |
| Placa de rede cabeada numa porta trunk, com as VLANs monitoradas | Macvlan não funciona em Wi-Fi | §11.2, RN06, limitação 7 |
| Porta do switch sem limite de MACs (port security) | Cada isca tem MAC próprio | Limitação 6 |
| Em VM: modo promíscuo e MACs adicionais liberados na vNIC | Senão os quadros das iscas são descartados | §17 |
| Faixa de IPs por VLAN fora do escopo do DHCP | Evita conflito de IP | RN03 |
| Uma regra de firewall de saída por segmento, do sensor para o manager, numa porta, com TLS | Única comunicação necessária | RNF02 |
| Subinterfaces das VLANs monitoradas sem IP e `ip_forward` desligado | O host não vira ponte entre VLANs | RN18 |
| Docker Engine instalado | Iscas e manager em containers | RNF04 |
| 2 vCPU e 4 GB de RAM no manager | Meta de leveza | RNF07 |
