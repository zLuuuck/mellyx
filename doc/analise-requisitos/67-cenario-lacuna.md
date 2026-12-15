# 3.1 Cenário e lacuna

- **Issue:** [#67](https://github.com/zLuuuck/mellyx/issues/67)
- **Grupo:** F3 Análise e requisitos
- **Situação:** parcial

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

O problema que o Mellyx resolve (de onde veio, para quem é) e a lacuna que ele ocupa entre as soluções existentes.

## 1. O que é o Mellyx

Estou desenvolvendo uma **aplicação web leve e self-hosted** que permite ao administrador de TI de uma PME (Pequena e Média Empresa) **implantar, monitorar e receber alertas** de honeypots emulados (baixa e média interação) posicionados **dentro** dos segmentos da própria rede, para detectar reconhecimento e tentativas de acesso internos (sinais de movimentação lateral) que **tocam a isca**. Esse tráfego é comutado dentro da VLAN e, sem isolamento intra-VLAN ou espelhamento de porta, não passa pelo firewall, seja ele tradicional ou NGFW.

- **O que construímos:** o **manager** (web app + API + banco) e o **agente** (serviço leve no host sensor que implanta os honeypots e envia eventos).
- **O que não construímos:** o motor da isca (reuso Cowrie e OpenCanary), um EDR (agente em host de produção) nem uma solução de threat intel de internet (isso é o T-Pot).
- **O que a ferramenta não promete:** ver movimento entre dois hosts reais que nunca tocam a isca. A detecção é por armadilha, não por inspeção de tráfego (limitação 3, seção 14).
- **Diferencial:** várias iscas com IP e MAC próprios (macvlan) a partir de uma única máquina, em uma ou várias VLANs, no mesmo PC do manager ou num sensor separado (seção 2.2).
- **Trabalhos mais próximos:** HoneySens (desde 2018), HoneyWire e ReD-Pot Community (2026), todos abertos. Os três dão uma identidade de rede por máquina ou por interface (seção 3.2.1).
- **Nome:** *Mellyx*, de *mel/mellis* (latim para mel), referência a honey, e também à Melissa da mitologia grega.

## 2. Problema e justificativa

### 2.1 Como o problema apareceu

No estágio, trabalhando com os logs de firewall de uma consultoria de infraestrutura, o Lucas percebeu que **o tráfego entre máquinas da mesma VLAN não aparecia em lugar nenhum**: ele é comutado pelo switch e nunca passa pelo firewall. Daí a pergunta que originou o Mellyx: *"e se alguém passasse um nmap na rede?"* O firewall não veria. Um EDR talvez visse, se a máquina tivesse um. Um honeypot interno veria com certeza, porque ninguém legítimo tem motivo para tocá-lo. Mas montar honeypots internos é **difícil e custoso**, e não havia um jeito fácil de implementar.

### 2.2 O problema

Ter iscas dentro dos segmentos é caro ou trabalhoso:

- **Solução comercial:** o Thinkst Canary resolve, mas o contrato mediano gira em torno de US$ 9.900 por ano ([Vendr, Thinkst Canary](https://vendr.com/marketplace/thinkst-canary), consultado em 18/11/2026), fora do alcance de empresas pequenas e médias.
- **Soluções abertas:** existem (HoneySens desde 2018; HoneyWire e ReD-Pot Community em 2026, seção 3.2.1), mas **todas dão uma identidade de rede por máquina ou por interface**. Para parecer cinco hosts em três VLANs, é preciso montar várias máquinas ou VMs, e cada uma ainda exige Docker, configuração do motor e leitura de logs.

> [!important] Diferencial do Mellyx (até onde a pesquisa encontrou, verificado no código em 20/11/2026)
> **Iscas com IP e MAC próprios via macvlan.** Uma única máquina hospeda várias iscas, e cada uma aparece na rede como um host diferente, em uma VLAN ou em várias (porta trunk). Dois modos de implantação:
> - **Tudo em um:** as iscas rodam no mesmo PC do manager (laboratório e PME que aceitem o risco, RN17).
> - **Separado (recomendado):** o manager fica na VLAN de gerência e **todas** as iscas ficam num único sensor, em outra VLAN ou numa porta trunk.
>
> **Comparação:** HoneyWire e HoneySens rodam as iscas na rede do próprio host (`network_mode: host`, uma identidade por máquina). O ReD-Pot Community limita a uma isca por interface e exclui explicitamente macvlan, IPs extras e subinterfaces de VLAN; a edição Enterprise, paga, pode oferecer isso, mas não está confirmado. **Somam-se ao diferencial:** reconciliação automática do estado desejado pelo painel, Cowrie em média interação e foco em PME brasileira (interface em português, alerta no Teams).
>
> **Honestidade sobre a ideia:** várias identidades de rede numa só máquina não é invenção do Mellyx; o honeyd já fazia isso com honeypots virtuais (seção 3.2.2). A contribuição é levar esse recurso para uma plataforma aberta de gestão, com containers, motores consolidados e implantação pelo painel.

**Lacuna que o Mellyx ocupa:** entre as soluções abertas encontradas, nenhuma combina, ao mesmo tempo, (a) iscas em container com **IP e MAC próprios dentro de cada VLAN** via macvlan, (b) implantação por **estado desejado reconciliado** por um agente que só faz conexões de saída, (c) **reuso de motores consolidados** (Cowrie, OpenCanary) e (d) pegada compatível com **um único host de 4 GB**, com manutenção ativa e código auditável.
