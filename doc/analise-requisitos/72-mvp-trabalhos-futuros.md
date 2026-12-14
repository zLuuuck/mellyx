# 3.6 Delimitação: MVP x trabalhos futuros

- **Issue:** [#72](https://github.com/zLuuuck/mellyx/issues/72)
- **Grupo:** F3 Análise e requisitos
- **Situação:** pronta, falta revisão

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

O que precisa estar pronto para a banca, o que ficou fora e as limitações que declaro.

## 5. Escopo e delimitação

### 5.1 MVP (o que precisa estar pronto para a banca)

| Fica no MVP                                                                              | Vai para trabalhos futuros (vira limitação declarada)                                     |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Modos **all-in-one** e **distribuído** (a demonstração usa o distribuído: manager e sensor em máquinas separadas), um sensor, rede **MACVLAN**                                         | Modo PORTMAP |
| Cowrie (SSH) + OpenCanary com **HTTP e FTP**                                             | Perfil "Servidor Windows" (SMB do OpenCanary exige Samba na imagem)                       |
| Classificação pela tabela 9.1                                                            | Agregação de varredura (RN11) e sniffer de SYN/ARP no agente                              |
| **Um** webhook (modelo de Adaptive Card para Workflows do Teams), enviado pelo agendador | Lista de exceções e triagem com estados                                                   |
| Administrador inicial criado na instalação; dois perfis fixos                            | CRUD de usuários e de perfis de isca                                                      |
| Chave de idempotência no evento; credencial capturada mascarada                          | Retenção configurável, sonda ARP de conflito de IP, exportação CSV                        |
| Agente derruba as iscas ao ser revogado                                                  | Tipos TypeScript gerados do OpenAPI; biblioteca de animação                               |

> [!tip] Régua de calibragem
> TCCs de ADS da UTP costumam ser CRUD web com alguns perfis de usuário. O Mellyx reduzido continua acima dessa régua; cortar não ameaça a aprovação, atrasar sim.

### 5.2 Dentro do escopo
- Manager web central (autenticação, segmentos, sensores, honeypots, eventos, painel, alertas, auditoria).
- Agente no host sensor: enrollment, heartbeat, reconciliação do estado desejado, coleta e envio de eventos.
- Deploy de honeypots containerizados em modo MACVLAN.
- Classificação varredura × exploração por regras.
- Alerta via webhook HTTP.
- Posicionamento **somente interno**.

### 5.3 Fora do escopo (cortes que seguram o projeto)
- Motor da isca (reuso Cowrie e OpenCanary).
- Alta interação (requisito de segurança).
- Honeypots externos, DMZ ou expostos à internet.
- Multi-tenant (uma organização só).
- Agente em host de produção (seria EDR).
- Honeypot em VM (trabalho futuro para perfis de maior fidelidade).
- Resposta automática (bloqueio no firewall) e classificação por IA.
- App mobile.
- Deploy em cliente real (valido só em laboratório).

> [!tip] Regra anti escopo creep
> Qualquer ideia nova vai para a lista **Trabalhos futuros** (seção 20), nunca direto para o código.

## 14. Limitações (declaradas)

1. **Redes com isolamento intra-VLAN** (PVLAN, *block intra-VLAN traffic*) estão fora do escopo: nelas o firewall já inspeciona o tráfego lateral.
2. **NGFW/IDS internos:** onde há isolamento ou espelhamento de porta (SPAN), um IDS como Suricata ou o próprio NGFW também enxerga parte do tráfego interno. O Mellyx não substitui isso; o argumento dele é a **fidelidade do alerta** e o **baixo custo** de implantação.
3. **Detector por armadilha:** só vê quem interage com a isca. Movimento entre dois hosts reais que nunca tocam a isca continua invisível. A mitigação é o posicionamento estratégico, não com quantidade. **Também passam sem evento** (confirmado na PoC de 20/11/2026): a varredura SYN (`nmap -sS`) e a descoberta de hosts por ARP (`nmap -sn`). O atacante encontra a isca sem ser registrado e só aparece ao conectar. Sniffer de SYN e ARP no agente é trabalho futuro.
4. **Fingerprint de SO:** todos os containers compartilham a pilha TCP/IP do kernel do sensor, então uma varredura com detecção de SO identifica todos como o mesmo Linux ([Nmap, OS Detection](https://nmap.org/book/osdetect.html)). Honeypot em VM fica como trabalho futuro.
5. **MAC dos containers:** o Docker gera MACs localmente administrados, fáceis de reconhecer; o manager fixa um MAC por instância, mas isso não esconde a origem.
6. **Port security:** switches com limite de MACs por porta bloqueiam o modo MACVLAN. O ipvlan contornaria, mas todas as iscas teriam o mesmo MAC ([Docker Docs, ipvlan](https://docs.docker.com/engine/network/drivers/ipvlan/)).
7. **Wi-Fi:** access points costumam rejeitar múltiplos MACs por cliente; sensor em Wi-Fi exigiria o modo PORTMAP, que ficou fora do MVP.
8. **Emulação (baixa/média interação) é detectável** por atacante avançado.
9. **Ponto único:** o manager centraliza painel e alertas.
10. **Host sensor privilegiado:** o agente controla o Docker local; um sensor comprometido compromete suas iscas, e uma imagem mal configurada abre caminho para fuga de container (Reti; Becker, 2021). Por isso RN17 (host dedicado), RN18 (sem IP nas VLANs monitoradas) e RNF03 (containers sem privilégio). No all-in-one o risco inclui o manager (seção 11.3).
11. **Validação apenas em laboratório.**
12. **Ruído de ferramentas autorizadas:** scanner de vulnerabilidade, descoberta do monitoramento e inventário tocam qualquer IP e geram eventos. O MVP não tem lista de exceções; os eventos aparecem e são identificáveis pela origem.
13. **Port scan do OpenCanary indisponível em container** sem `NET_ADMIN` (B2).
14. **Escopo do MVP:** PORTMAP, agregação de varredura, perfil Windows e gestão de usuários pela interface estão projetados ou listados, mas não implementados (seção 5.1).

## 20. Trabalhos futuros (estacionamento de ideias)

**Cortados do MVP na v4 (projetados ou listados, não implementados):**
- Modo PORTMAP (sensor em Wi-Fi ou sem macvlan).
- Agregação de varredura (RN11) como entidade `INCIDENTE`.
- Sniffer de SYN e ARP no agente, para detectar varredura sem handshake completo.
- Lista de exceções (origens autorizadas, como scanner e monitoramento) e triagem de alertas (novo, em análise, tratado).
- Gestão de usuários pela interface (UC02) e CRUD de perfis de isca.
- Perfil "Servidor Windows" com SMB (OpenCanary com Samba).
- Exportação CSV, retenção configurável de eventos (a documentação de LGPD, seção 25.1, fica no MVP), sonda ARP de conflito de IP, alerta de instância em FALHA.
- Tipos TypeScript gerados do contrato OpenAPI; biblioteca de animação.

**Evoluções maiores:**
- Multi-tenant (técnico de consultoria gerindo vários clientes).
- Honeypot em VM para perfis com fingerprint de SO real.
- Honeypots externos/DMZ.
- Resposta automática (bloquear origem via API do firewall).
- Integração com SIEM (envio via syslog para Wazuh).
- Iscas de credencial (*honeytokens*, *honeyhashes*) em Active Directory, na linha de Moraes (2016).
- Trapster como terceiro motor de isca.
- App mobile para alertas.
- Várias faixas de IP por segmento.
- Podman (em modo root, porque macvlan não funciona rootless) como runtime alternativo no sensor, com o agente isolado atrás de uma interface de runtime; mTLS entre agente e manager.
- Elasticsearch/OpenSearch para grandes volumes de eventos.
- **Modo de aplicação manual no sensor** (estilo GitOps): o agente só aplica o estado desejado depois de aprovação local, para ambientes que preferem segurança a conveniência.
- **Depois do TCC:** contribuir com o HoneyWire (posicionamento da isca por VLAN com IP e MAC próprios), se o autor tiver interesse.
