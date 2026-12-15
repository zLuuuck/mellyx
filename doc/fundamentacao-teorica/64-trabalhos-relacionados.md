# 2.4 Trabalhos relacionados na BDTD e no OASISbr

- **Issue:** [#64](https://github.com/zLuuuck/mellyx/issues/64)
- **Grupo:** F2 Fundamentação teórica
- **Situação:** fechada

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

Trabalhos acadêmicos relacionados ao Mellyx (artigos, TCCs e dissertações) e o protocolo da busca feita na BDTD e no OASISbr em 18/11/2026.

#### 3.2.2 Precursor conceitual: honeypots virtuais com endereço próprio

**Honeyd** (Provos, 2004) simula sistemas virtuais que aparecem em endereços de rede não alocados e simula a pilha de rede de diferentes sistemas operacionais para enganar ferramentas de fingerprint ([Provos, USENIX Security 2004](https://www.usenix.org/conference/13th-usenix-security-symposium/virtual-honeypot-framework)).
- É o precursor da ideia de "isca com IP próprio na rede" que o Mellyx implementa com macvlan.
- É também o contraponto da limitação 4 (seção 14): o Honeyd resolve o fingerprint de SO com um motor de personalidades; o Mellyx, com containers, não resolve.

#### 3.2.3 Honeypots contra movimentação lateral (literatura acadêmica)

- **Huang e Zhu (2020)**, GameSec 2020, LNCS 12513, p. 125-146, modelam a movimentação lateral e propõem honeypots "cognitivos" em nós ociosos da produção. Na seção 2.3, afirmam que o honeypot pode atingir zero falso alarme porque os fluxos legítimos ocorrem só nos enlaces de serviço ([arXiv 2007.13981](https://arxiv.org/abs/2007.13981)). **Sustenta a RN01.** É trabalho teórico.
- **Morić, Dakić e Regvart (2025)**, revisão na *Informatics* 12(1):14, afirmam que movimentação lateral não autorizada pode ser detectada por honeypots implantados internamente e recomendam distribuir honeypots de baixa interação por vários segmentos da rede ([MDPI](https://doi.org/10.3390/informatics12010014)).
- **Baykara e Daş (2019)**, *SoftSwitch*, propõem uma abordagem centralizada baseada em honeypot para detectar acesso não autorizado em redes com VLAN, avaliada em simulação no GNS3 ([DOI](https://doi.org/10.3906/elk-1812-86)). **Trabalho acadêmico mais próximo do Mellyx.** Contraste: simulação de rede definida por software × aplicação implementada em containers sobre a rede existente.
- **Sanders (2020)**, *Intrusion Detection Honeypots*, define e operacionaliza honeypots de detecção dentro do perímetro. Referência conceitual direta, ao lado de Spitzner (2003) e Provos e Holz (2007).
- **Gao, Zhang e Xing (2021)** propõem implantação dinâmica de honeypots virtualizados guiada por predição de caminho de ataque ([DOI](https://doi.org/10.1155/2021/6378218)). Apoia a seção 16 (onde posicionar) e trabalhos futuros.

#### 3.2.4 Honeypots em containers

- **Kyriakou e Sklavos (2018)**, GIIS 2018, rodam Cowrie, Dionaea e Glastopf em containers para analisar atividade maliciosa ([DOI](https://doi.org/10.1109/GIIS.2018.8635778)).
- **Naz et al. (2026)**, PReMI 2025, LNCS 16358, p. 47-55, implantam containers Docker que emulam SSH, HTTP, FTP, Telnet e SMTP, com portas aleatórias e reinicialização periódica por um script shell ([DOI](https://doi.org/10.1007/978-3-032-18480-1_5)). Não há gestão central por interface nem noção de segmento.
- **Reti e Becker (2021)**, *Escape the Fake*, discutem honeypots em container e o risco de fuga de container quando a imagem é mal configurada ([arXiv 2104.03651](https://arxiv.org/abs/2104.03651)). Apoia a limitação 10 (seção 14).
- **Soares (2018)**, UECE, *Honeydock*: honeypot em Docker que dá a cada atacante um container isolado e gerencia conexões, containers e logs em tempo real ([SIDUECE](https://siduece.uece.br/siduece/trabalhoAcademicoPublico.jsf?id=84093)). Gestão de containers, mas para estudar atacantes; sem rede interna nem VLAN.

#### 3.2.5 Trabalhos de conclusão e dissertações no Brasil

| Trabalho | O que faz | Diferença para o Mellyx |
|---|---|---|
| Burdino, UniCEUB (Eng. da Computação), 2009, *Honeypots como estratégia de segurança para redes* | Honeypot de baixa interação (honeyd e arpd em OpenBSD) para capturar ataques contra a **rede interna**, com interface web de análise ([UniCEUB](https://repositorio.uniceub.br/jspui/bitstream/123456789/3193/2/9966136.pdf)) | **Antecessor nacional mais próximo.** Um único honeypot, sem VLANs, sem alertas, sem orquestração |
| Moraes, UnB (mestrado), 2016, *Honeyhashes e honeytickets* | Iscas de credencial para detectar pass-the-hash e pass-the-ticket em Active Directory ([UnB](http://repositorio.unb.br/handle/10482/22807)) | Mesma premissa (isca interna contra movimentação lateral), outra camada: credenciais. Trabalho futuro do Mellyx |
| Oliveira e Gonçalves, UTFPR Ponta Grossa (**ADS**), 2014, *Avaliação de honeypots na detecção de tráfego malicioso em redes de computadores* | Avalia ferramentas de honeypot em VMs com scripts de análise de log ([UTFPR](http://repositorio.utfpr.edu.br/jspui/handle/1/16846)) | Mesmo curso: avaliação de ferramenta, não aplicação |
| Gonçalves et al., IFRS, ERRC 2024, *Avaliação e comparação de honeypots* | Compara Cowrie e outros cinco honeypots no T-Pot em VirtualBox ([SBC OpenLib](https://sol.sbc.org.br/index.php/errc/article/view/35462)) | Comparativo; sem rede interna nem aplicação própria |
| Braga e Okazaki, Fatec Americana (Segurança da Informação), 2020, *Honeypot: detecção e análise de ataques* | Implanta Valhala e Cowrie e analisa tentativas de ataque ([RIC Centro Paula Souza](http://ric.cps.sp.gov.br/handle/123456789/10431)) | Implantação e análise; sem aplicação de gestão |
| Vieira, UnB (Eng. de Redes de Comunicação), 2019, *Honeypots aplicados ao contexto IoT* | Honeypots para gateways MQTT; propõe Canary Token e Canary FS para detectar movimentação lateral ([BDM UnB](https://bdm.unb.br/bitstream/10483/29199/1/2019_MarcusPapaVieira_tcc.pdf)) | Menciona movimentação lateral, sem plataforma de gestão |
| Rauth, UDESC, 2020, *Honeypot: estudo do conceito, das ferramentas e análise experimental* | Estudo conceitual e experimental ([UDESC](https://repositorio.udesc.br/entities/publication/41bb8aae-c0b7-460a-ad3a-dbd36b65516d)) | Pesquisa, não aplicação. |
| Oliveira, UFLA, 2008, *Honeypot: um ambiente para análise de intrusão* | Implanta um honeypot para traçar perfil de invasores ([UFLA](https://repositorio.ufla.br/items/673c4dda-105c-454e-baa0-2672cdf88e77)) | Honeypot único. |
| Fraga e Bastos, IME (Eng. de Computação), 2010, *Implementação de uma honeynet utilizando máquinas virtuais* | Honeynet de autocontenção em VMs com Snort e Guardian ([IME](http://www.defesacibernetica.ime.eb.br/pub/repositorio/2010-Fraga_Ranmses.pdf)) | Infraestrutura montada à mão, sem aplicação de gestão |
| Teles, UFMA (mestrado), *AutonomicSec* | Mecanismo autonômico de segurança de redes baseado em decepção | |

**Padrão observado:** os trabalhos nacionais **implantam, avaliam e analisam** um ou poucos honeypots. Nenhum dos encontrados entrega uma **aplicação** para gerir honeypots distribuídos por segmentos internos.

#### 3.2.7 Protocolo de busca acadêmica (originalidade)

Busca feita em **18/11/2026** pela API pública do OASISbr e da BDTD (as páginas de busca bloqueiam leitura automática), um termo por consulta, sobre título, assunto e resumo:

| Termo | Base | Resultados | Relevantes ao Mellyx |
|---|---|---|---|
| honeypot | BDTD | 12 | 0 |
| honeypot | OASISbr | 52 | 0 diretos; 2 parciais |
| honeypots | OASISbr | 69 | 0 diretos |
| honeynet | OASISbr | 15 | 0 |
| honeypot VLAN | OASISbr | 0 | n/a |
| opencanary | OASISbr | 0 | n/a |
| cowrie | OASISbr | 15 | 1 (Vieira, 2019) |
| honeytoken | OASISbr | 1 | 1 (Moraes, 2016) |
| "movimentação lateral" | OASISbr | 23 | 0 com honeypot |
| decepção segurança redes | OASISbr | 7 | 2 (UFMA) |

**Conclusão escrita para a monografia:** "Em busca na BDTD e no OASISbr em 18/11/2026, não foi encontrado trabalho que desenvolva aplicação de gestão centralizada de honeypots distribuídos por segmentos de rede interna. Os mais próximos (Burdino, 2009; Soares, 2018; Moraes, 2016) tratam, respectivamente, de um honeypot interno isolado, de isolamento por atacante em contêineres e de iscas de credencial."

**Busca fora das bases acadêmicas (18/11/2026):** GitHub, AlternativeTo e comunidades de self-hosting (Reddit, Lemmy) revelaram o **HoneyWire** (seção 3.2.1), com primeiro commit em 27/03/2026 e ausente das bases acadêmicas. Em 20/11/2026 apareceram também o **HoneySens** (desde 2018) e o **ReD-Pot Community** (2026). Por isso a frase de originalidade da monografia deixa de ser "não existe" e passa a ser: "Existem plataformas abertas de gestão de iscas para rede interna (HoneySens, desde 2018; HoneyWire e ReD-Pot Community, 2026), mas todas dão uma identidade de rede por máquina ou por interface. O Mellyx coloca várias iscas com IP e MAC próprios, em uma ou várias VLANs, a partir de uma única máquina, recorte que, até onde verificado, só aparece insinuado numa edição comercial, e o demonstra no experimento E7." Repetir esta busca antes de cada entrega.

**Origem independente da proposta:** o README do [repositório do Mellyx](https://github.com/zLuuuck/mellyx), público, registra a proposta em 12/06/2026 (iscas em container posicionadas por VLAN, passando-se por hosts reais, com phone-home, Cowrie, OpenCanary e alerta no Teams). O HoneyWire só foi identificado nesta revisão, em 18/11/2026. Frase para a monografia: "A proposta foi concebida e registrada publicamente em junho de 2026, de forma independente do HoneyWire, que é o trabalho relacionado mais próximo e foi identificado durante a revisão de novembro de 2026." **Não tornar o repositório privado:** o histórico público é a prova.

**Orientação recebida (20/11/2026):** a professora de Segurança e Auditoria de Sistemas confirmou que ter projetos parecidos não é problema, desde que o Mellyx não copie código deles. Regra prática: nenhum trecho de código dos correlatos entra no repositório (HoneyWire é AGPL-3.0, e copiar obrigaria o Mellyx a seguir a mesma licença); ideias e decisões inspiradas neles são citadas.

**Limites:** só entra no índice o que as instituições enviam; a UTP não tem repositório público encontrado (pedir à biblioteca a lista de TCCs anteriores de ADS); a busca não lê o texto completo.
