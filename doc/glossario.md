# Glossário do Mellyx

Termos e siglas usados na documentação, em ordem alfabética. Base para a lista de siglas do Projeto Lógico e para a [legenda pública](gh-project-planejamento/legenda-plan.md). Criado em 24/11/2026.

| Termo | Significado |
|---|---|
| Adaptive Card | Formato de cartão de mensagem da Microsoft, usado no alerta enviado ao Teams. |
| ADR | Architecture Decision Record: registro curto de uma decisão técnica, com o contexto e o motivo. |
| Agendador | Processo do manager que marca sensores offline e envia os alertas pendentes. |
| Agente | Serviço em Go que roda no sensor; é o cliente da arquitetura e sempre inicia a conexão com o manager. |
| All-in-one (tudo em um) | Modo de implantação com manager e agente no mesmo host. |
| ASVS | Application Security Verification Standard, da OWASP: lista de verificações de segurança de aplicações. |
| B (B1 a B9) | Bloqueador técnico que a PoC precisava responder antes do código de produção. |
| CIDR | Notação de subrede, por exemplo 10.10.0.0/24. |
| Classificação | Tipo do evento: SESSAO, VARREDURA, EXPLORACAO ou INDEFINIDA (RN09). |
| Container | Processo isolado executado pelo Docker; cada isca é um container. |
| Cowrie | Honeypot de SSH e Telnet de média interação, reutilizado pelo Mellyx. |
| Deception | Técnica de defesa que usa iscas para enganar e detectar o atacante. |
| DER | Diagrama entidade-relacionamento: modelo do banco de dados. |
| Digest | Resumo criptográfico (SHA-256) que identifica uma imagem Docker exata. |
| E (E1 a E7) | Experimento de avaliação, que mede a contribuição do Mellyx. |
| Enrollment | Registro de um sensor no manager com um token de uso único. |
| Estado atual | O que existe de fato no sensor, relatado pelo agente (PENDENTE, ATIVA, FALHA, REMOVENDO, REMOVIDA). |
| Estado desejado | O que deve existir no sensor, registrado pelo Administrador no manager (ATIVA ou REMOVIDA). |
| Evento | Registro de uma interação com uma isca, normalizado e classificado pelo manager. |
| FURPS+ | Classificação dos requisitos não funcionais: funcionalidade, usabilidade, confiabilidade, desempenho, suportabilidade e outros. |
| Heartbeat | Sinal periódico do agente que mostra que o sensor está ONLINE. |
| Honeypot (isca) | Serviço falso que nenhum uso legítimo deveria tocar; qualquer interação é suspeita. |
| I0 a I6 | Incrementos da construção; cada um termina com algo demonstrável. |
| Idempotência | Propriedade de reenviar o mesmo evento sem criar duplicata (RN20). |
| Instância | Uma isca em execução, com IP e MAC próprios numa VLAN. |
| Kanban | Fluxo de trabalho visual em colunas, com limite de itens em andamento. |
| LGPD | Lei Geral de Proteção de Dados Pessoais (Lei 13.709/2018). |
| M0 a M4, P1 | Marcos de controle do projeto; P1 é a entrega do Projeto Lógico. |
| Macvlan | Driver de rede do Docker que dá a um container IP e MAC próprios na rede física. |
| Manager | O servidor: interface web, API e banco de dados. |
| Movimentação lateral | Quando o atacante, depois de entrar num host, se move para outros hosts da rede interna. |
| MVP | Produto mínimo viável: o que precisa estar pronto para a banca. |
| OpenCanary | Honeypot multiprotocolo da Thinkst, reutilizado pelo Mellyx (HTTP e FTP no MVP). |
| PME | Pequena e média empresa, o público do Mellyx. |
| PoC | Prova de conceito: código descartável que testou a viabilidade técnica (20/11/2026). |
| Porta trunk | Porta do switch que carrega várias VLANs, com etiqueta 802.1Q. |
| PVLAN | VLAN privada: recurso de switch que isola os hosts dentro da mesma VLAN. |
| Reconciliação | Comparação do estado desejado com o atual, feita pelo agente, que corrige a diferença. |
| RF, RNF, RN, UC | Requisito funcional, requisito não funcional, regra de negócio e caso de uso. |
| Sensor | Host dedicado ao Mellyx, ligado às VLANs monitoradas, onde rodam o agente e as iscas. |
| Severidade | Gravidade do evento: INFO, MÉDIA, ALTA ou CRÍTICA (RN10). |
| SPAN | Espelhamento de porta do switch para um equipamento de análise. |
| STRIDE | Método que classifica ameaças em seis tipos (ver o modelo de ameaças). |
| Subinterface 802.1Q | Interface virtual de uma VLAN sobre a placa física, por exemplo eth0.10. |
| T (T01 a T15) | Teste funcional, com resultado esperado e obtido. |
| VLAN | Rede local virtual: segmento lógico da rede. |
| Webhook | Endereço HTTP que recebe o alerta (por exemplo, um fluxo do Workflows do Teams). |
