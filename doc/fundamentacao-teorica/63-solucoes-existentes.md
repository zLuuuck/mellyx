# 2.3 Soluções existentes

- **Issue:** [#63](https://github.com/zLuuuck/mellyx/issues/63)
- **Grupo:** F2 Fundamentação teórica
- **Situação:** fechada

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

Levantamento das soluções que já fazem algo parecido com o Mellyx (comerciais, abertas e acadêmicas), comparadas pelos mesmos critérios e com fatos datados. Mostra que a lacuna foi verificada, não suposta.

## 3. Análise do sistema atual e trabalhos relacionados

### 3.1 Como é feito hoje (soluções de mercado)

| Alternativa | Como funciona | Problema para o nosso público |
|---|---|---|
| Instalar Cowrie/OpenCanary manualmente | Um container ou serviço por host, configurado à mão | Exige conhecimento de Docker e redes; logs espalhados; sem visão central nem alerta |
| T-Pot | Distribuição com dezenas de honeypots; desde a versão 22.04 tem modo distribuído (hive + sensores) | Pesado (sensor pede 8 GB de RAM, hive 16 GB); foco em threat intel externo, não em movimento lateral interno |
| Security Onion, nó IDH | Nó de *Intrusion Detection Honeypot* baseado em OpenCanary, ligado ao manager do Security Onion | Exige a plataforma Security Onion inteira; um nó por máquina; sem orquestração por VLAN |
| Thinkst Canary | Produto comercial de deception interno | Fechado e pago; fora do orçamento de muitas PMEs |
| HFish | Servidor de gestão + nós de honeypot, gratuito, voltado a rede interna | Versão 2 em modelo de código fechado; documentação em chinês; uma PME rodaria binário não auditável dentro da rede |
| DejaVu | Console web central que implanta decoys em várias VLANs | Instalação documentada por imagem de VM baixada do Camolabs.io, inacessível em 16/11/2026; último release há cerca de três anos |
| IDS interno (Suricata, NGFW com isolamento) | Inspeção de tráfego | Só vê o que passa por ele; exige isolamento ou SPAN; alertas por assinatura têm ruído |

**Lacuna que o Mellyx ocupa:** entre as soluções abertas encontradas, nenhuma combina, ao mesmo tempo, (a) iscas em container com **IP e MAC próprios dentro de cada VLAN** via macvlan, (b) implantação por **estado desejado reconciliado** por um agente que só faz conexões de saída, (c) **reuso de motores consolidados** (Cowrie, OpenCanary) e (d) pegada compatível com **um único host de 4 GB**, com manutenção ativa e código auditável.

### 3.2 Trabalhos relacionados

Levantamento feito em set/2026 e revisto em nov/2026 (repositórios institucionais, BDTD, OASISbr, artigos e projetos abertos). O objetivo é mostrar à banca que a lacuna foi verificada, não suposta.

> [!note] Regra de escrita para esta seção
> "Difícil de implementar" e "parece descontinuado" são opinião. Na monografia, cada solução aparece com **fatos datados**: data do último commit e do último release, licença, idioma da documentação e acessibilidade do site oficial, com print e data de acesso.

> [!warning] Concorrente direto: HoneyWire (encontrado em 18/11/2026; HoneySens e ReD-Pot, em 20/11, na seção 3.2.1)
> Plataforma aberta (primeiro commit em 27/03/2026, divulgada no r/selfhosted por volta de junho) com a **mesma premissa** do Mellyx: iscas na rede interna, painel central e alerta de alta confiança para movimentação lateral. Detalhes na seção 3.2.1, comparação prática no experimento E7, risco 9.
>
> | Aspecto | HoneyWire | Mellyx |
> |---|---|---|
> | Onde a isca vive | Na própria máquina onde roda (`network_mode: host`) | Máquina falsa dedicada, com IP e MAC próprios (macvlan) |
> | Cobrir quatro VLANs | Quatro máquinas ou VMs | Um sensor em porta trunk |
> | Profundidade da isca | Baixa interação (tarpit, banner, varredura, ICMP, arquivo) | Média interação no SSH (Cowrie captura credenciais e comandos) |
> | Aplicação das mudanças | Operador roda `honeywire apply` no nó | Agente reconcilia sozinho o estado desejado |
> | Onde ele é melhor | Imagens de 3 a 4 MB, SDK de sensores, mais canais de alerta, integração com Wazuh | n/a |
> | Licença e stack | AGPL-3.0; Go e Vue | Aberto; Python (Flask) e React |
>
> **Regra:** citar o HoneyWire com respeito e fatos datados. A diferença é demonstrada no E7, nunca só afirmada.

#### 3.2.1 Plataformas de gestão centralizada de honeypots

##### Concorrente direto: HoneyWire

**HoneyWire** (Andrea Termine, Itália), licença AGPL-3.0, lançado em 2026.
- Plataforma aberta de decepção para rede interna: um Hub central em Go, com painel web, guarda configuração e estado desejado; os sensores são binários Go em containers distroless de 3 a 4 MB ([HoneyWire, GitHub](https://github.com/andreicscs/HoneyWire); [site oficial](https://honeywire.dev/)).
- **Implantação:** um comando (`install.sh` com `--link` e `--api-key`) instala o assistente e liga o nó ao Hub. As mudanças só são aplicadas quando o operador roda `honeywire apply` no nó: não há agente permanente e o nó nunca aceita conexões do Hub (escolha deliberada para reduzir a superfície de ataque).
- **Iscas oficiais:** TCP Tarpit (segura conexões e imita banners de SSH e MySQL), Web Router Decoy, Network Scan Detector, File Canary e ICMP Canary. Alertas para Discord, Slack, Ntfy, Gotify e syslog (Wazuh, Splunk, Elastic).
- **Rede:** todos os sensores oficiais usam `network_mode: host`, isto é, a isca usa o IP e o MAC da máquina onde roda. O repositório não trata VLAN nem macvlan (verificado no código em 18/11/2026). Cobrir N segmentos exige N máquinas ou VMs.
- **É o trabalho relacionado mais próximo do Mellyx e valida a demanda:** o autor o criou por não justificar o preço do Thinkst Canary nem a orquestração manual das ferramentas abertas. Popularidade modesta (cerca de 80 estrelas em jul/2026); último commit em 28/08/2026.
- **Histórico:** começou em Python (27/03/2026) e migrou inteiro para Go em 07/04/2026 (commit `f50388b`). O assistente de configuração roda uma vez e sai; o que fica no nó são os containers das iscas, que enviam eventos direto ao Hub.
- **Recepção na comunidade:** post no r/selfhosted (cerca de jun/2026) com pontuação zero e 13 comentários. O autor declara usar LLM só para código repetitivo e documentação, e um comentário questiona a confiança em ferramenta de segurança escrita com ajuda de IA. Na mesma thread aparece o **Thumper** (Jesta Security), tripwire de honeytoken contra infostealers: complementar, não concorrente.
- **O que ele critica nas alternativas abertas** (interface ruim, pouca visibilidade da saúde dos sensores, implantação difícil) é exatamente o que ele resolve. Por isso painel central, saúde do sensor e implantação fácil **não são diferenciais do Mellyx frente a ele**; o diferencial é o posicionamento por VLAN e a média interação.

##### Outros concorrentes diretos (encontrados em 20/11/2026)

**HoneySens** (Alemanha), aberto, primeiro commit em 22/01/2019 (versão 18.12), último em 03/07/2026 ([HoneySens, GitHub](https://github.com/HoneySens/honeysens)).
- Servidor central em container com painel web; sensores físicos (BeagleBone Black) ou em Docker, com um processo de gestão que controla os containers de honeypot locais e fala com o servidor só por HTTPS. Feito para redes internas de empresas pequenas e médias, como detecção precoce.
- Motores adaptados: conpot, **Cowrie**, dionaea, glastopf, heralding, miniprint, rdpy, mais um serviço próprio que responde a qualquer porta não atendida.
- **Rede:** os serviços sobem com `network_mode='host'` (verificado no código do gestor do sensor), ou seja, uma identidade de rede por sensor.
- **É o precedente mais antigo e mais parecido em arquitetura.** O que o Mellyx não pode afirmar: ser o primeiro com servidor, sensores, Cowrie e foco em rede interna.

**ReD-Pot Community Edition** (RedSide Security), MIT, versão 1.0.1 de 2026 ([ReD-Pot, GitHub](https://github.com/RedSideSecurity/ReD-Pot)).
- Decepção na rede interna com personas prontas (servidor de arquivos Windows, controlador de domínio e outras), manager com painel, sensores remotos em outras VLANs por canal cifrado com certificado fixado, e mapeamento para o MITRE ATT&CK.
- **Limites da edição aberta:** no máximo três iscas; **uma isca por interface de rede, sem IPs extras, macvlan, subinterfaces de VLAN ou MACs de fabricante**; sem alertas de saída. A edição Enterprise é paga.
- **Limitação que vale também para o Mellyx:** as iscas usam a pilha TCP/IP do host Linux, então `nmap -O` identifica Linux mesmo numa persona Windows.

| Identidade de rede das iscas | Como funciona |
|---|---|
| HoneyWire | Rede do host: uma identidade por máquina |
| HoneySens | Rede do host: uma identidade por sensor |
| ReD-Pot Community | Uma isca por interface física |
| ReD-Pot Enterprise (paga) | Não confirmado; a edição aberta lista macvlan e VLAN como ausentes |
| **Mellyx** | **Várias iscas, cada uma com IP e MAC próprios, em várias VLANs, a partir de uma máquina** |

##### Precedentes

**Modern Honey Network (MHN)**, ThreatStream/Anomali, licença LGPL-2.1.
- Servidor central de gestão e coleta de dados de honeypots, com interface web e implantação rápida de sensores ([MHN, GitHub](https://github.com/pwnlandia/mhn)).
- **É uma aplicação Flask** que expõe uma API HTTP pela qual os honeypots baixam o script de implantação, se registram e enviam logs. O administrador escolhe o tipo de honeypot na aba "Deploy", copia um comando e o executa como root no sensor.
- A comunicação sensor > servidor segue a arquitetura do Honeynet Project (hpfeeds). Os mantenedores justificam a direção de saída por OPSEC e por permitir mover o sensor de rede sem reconfigurar o servidor ([MHN, grupo de discussão](https://groups.google.com/g/modern-honey-network/c/xqyYVZBsuhI)). **Precedente direto da comunicação do Mellyx, em que o agente sempre inicia a conexão.**
- **Situação:** o README lista suporte a Ubuntu 16.04/18.04 e CentOS 6.9 e informa uma reescrita parcial para Python 3 tendo o Ubuntu 20.04 como alvo, sem data. Antes de escrever "sem manutenção", registrar a data do último commit.

**CommunityHoneyNetwork (CHN)**, Duke University (projeto STINGAR).
- Fork do MHN focado em inteligência de ameaças para instituições de ensino, com servidor e sensores containerizados ([Duke, lista STINGAR](https://lists.duke.edu/sympa/info/stingar); [CHN, documentação](https://communityhoneynetwork.readthedocs.io/en/stable/uhp/)). Reti e Becker (2021) o descrevem como gerenciador aberto de honeypots distribuído como imagem Docker.

**DejaVu** (Camolabs), código no GitHub.
- Plataforma de deception com console web central e engine; o fluxo documentado é cadastrar a VLAN e depois o decoy, permitindo decoys em várias VLANs a partir de uma única plataforma ([DejaVu, GitHub](https://github.com/bhdresh/Dejavu)).
- **É o concorrente funcional mais próximo do Mellyx.** Diferenças: instalação por imagem de VM (VirtualBox ou ESXi) baixada do Camolabs.io, que estava inacessível em 16/11/2026; último release há cerca de três anos; não reutiliza Cowrie nem OpenCanary.

**HFish** (ThreatBook).
- Honeypot gratuito com servidor de gestão e nós, voltado a PMEs e à detecção de comprometimento em rede interna ([HFish, GitHub](https://github.com/hacklcx/HFish)).
- A versão 2 adota modelo de **código fechado compartilhado**; o repositório expõe só a documentação, em chinês. Para uma PME, isso significa rodar um binário não auditável dentro da rede que se quer proteger.

**Security Onion, nó IDH.** Nó dedicado de *Intrusion Detection Honeypot* baseado em OpenCanary, gerido pelo manager do Security Onion e pensado para ficar dentro do perímetro ([Security Onion, IDH](https://docs.securityonion.net/en/2.4/idh.html)). Valida o conceito; o custo é adotar a plataforma inteira.

**Trapster Community.** Honeypot aberto de baixa interação para rede interna; o painel de gestão é da edição paga ([Trapster, GitHub](https://github.com/0xBallpoint/trapster-community)). Candidato a terceiro motor no futuro.

> [!important] Posicionamento do Mellyx (resposta pronta para a banca)
> **"Isso não é o DejaVu, o MHN ou o HoneyWire?"**
> 1. **Foco:** MHN e CHN nasceram para inteligência de ameaças externas e compartilhamento entre organizações. O Mellyx é detecção interna em uma organização.
> 2. **Rede:** o Mellyx orquestra a presença da isca **dentro das VLANs** (subinterface 802.1Q, macvlan, faixa de IPs reservada por segmento) como núcleo do cadastro e do deploy.
> 3. **Implantação:** no MHN, roda-se um script como root por honeypot; no DejaVu, importa-se uma VM. No Mellyx, o sensor é registrado uma vez e as instâncias são geridas por **estado desejado reconciliado**, sem acesso manual ao sensor.
> 4. **Reuso:** o Mellyx usa motores mantidos (Cowrie, OpenCanary) em vez de motor próprio.
> 5. **Abertura e manutenção:** o HFish é fechado; o DejaVu e o MHN não têm atividade recente verificável.
> 6. **HoneyWire:** a isca dele é a própria máquina (rede do host) e de baixa interação. A do Mellyx é uma máquina falsa dedicada, com IP e MAC próprios em cada VLAN, criada pelo painel a partir de **um** sensor em porta trunk, com o Cowrie capturando credenciais e comandos. O agente do Mellyx aplica o estado desejado sozinho (o do HoneyWire espera o operador), ao custo de um processo permanente, mitigado por conexão só de saída, credencial própria e revogação (RNF02, RN08, RN21). **A diferença é demonstrada no E7, não só afirmada.**
>
> O MHN também é o precedente da escolha de Flask (seção 12.3).

#### 3.2.6 Quadro comparativo

| Critério | MHN | CHN | T-Pot | Security Onion IDH | DejaVu | HFish | Thinkst Canary | HoneyWire | Mellyx |
|---|---|---|---|---|---|---|---|---|---|
| Gestão central via web | Sim | Sim | Sim (hive) | Sim | Sim | Sim | Sim | Sim (Hub) | Sim |
| Foco em detecção interna | Não | Não | Não | Sim | Sim | Sim | Sim | Sim | Sim |
| Isca com IP próprio na VLAN, orquestrada | Não | Não | Não | Não (um nó por máquina) | Sim | Verificar | Sim (appliance) | Não (rede do host) | Sim |
| Reusa motores consolidados | Sim | Sim | Sim | Sim (OpenCanary) | Não | Não | n/d | Não (sensores próprios em Go) | Sim |
| Deploy por estado desejado | Não | Não | Não | Não | Não | Verificar | n/d | Parcial (aplicado com `honeywire apply`) | Sim |
| Código aberto | Sim | Sim | Sim | Sim | Sim | Não (v2) | Não | Sim (AGPL-3.0) | Sim |
| Leve (≤ 4 GB no total) | Verificar | Verificar | Não | Não | Verificar | Verificar | n/d | Sim (imagens de 3 a 4 MB) | Sim (meta RNF07) |
| Atividade recente verificável | Verificar | Verificar | Sim | Sim | Não | Sim | Sim | Sim (último commit em 28/08/2026) | Sim |
