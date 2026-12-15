# 2.2 Cowrie e OpenCanary: eventos e logtypes

- **Issue:** [#62](https://github.com/zLuuuck/mellyx/issues/62)
- **Grupo:** F2 Fundamentação teórica
- **Situação:** fechada

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

Levantamento dos eventos que o Cowrie registra e dos logtypes do OpenCanary, e o mapeamento de cada um para uma classe e uma severidade (RN09 e RN10). É a base da regra de classificação do I3.

### 9.1 Mapeamento de classificação (RN09 e RN10)

| Motor | Evento de origem | Classificação | Severidade |
|---|---|---|---|
| Cowrie | `cowrie.client.kex`, `cowrie.session.params`, `cowrie.session.closed`, `cowrie.log.closed` | SESSAO | INFO (sem alerta; PoC de 20/11/2026) |
| Cowrie | `cowrie.session.connect`, `cowrie.client.version` | VARREDURA | MÉDIA |
| Cowrie | `cowrie.login.failed` | EXPLORACAO | ALTA |
| Cowrie | `cowrie.login.success` | EXPLORACAO | CRÍTICA ou ALTA (ver nota) |
| Cowrie | `cowrie.command.input`, `cowrie.session.file_download` | EXPLORACAO | CRÍTICA |
| OpenCanary | `3000` HTTP GET; `18001` conexão em banner TCP | VARREDURA | MÉDIA |
| OpenCanary | `3001` login HTTP (POST); `2000` login FTP | EXPLORACAO | ALTA |
| OpenCanary | `5001` SYN em porta (módulo portscan) | VARREDURA | MÉDIA *(indisponível em container, ver nota)* |
| Qualquer | Formato não reconhecido | INDEFINIDA | MÉDIA (dados brutos preservados) |

> [!note] Notas da tabela
> - **Fontes:** nomes de eventos do Cowrie no log JSON ([Cowrie, GitHub](https://github.com/cowrie/cowrie)); códigos de *logtype* do OpenCanary na classe `LoggerBase` ([OpenCanary, logger.py](https://github.com/thinkst/opencanary/blob/master/opencanary/logger.py)).
> - **Portscan do OpenCanary:** o módulo altera regras de iptables e é **desativado automaticamente na versão Docker** do OpenCanary ([OpenCanary, README](https://github.com/thinkst/opencanary)). Habilitar exigiria `NET_ADMIN`, contra o RNF03. No MVP, VARREDURA vem só de eventos de conexão.
> - **Login bem-sucedido (B7, respondido na PoC de 20/11/2026):** a imagem do Cowrie 3.1.7 não traz `etc/userdb.txt`, então vale o `userdb.example` embutido, cuja última regra é `*:x:*` (qualquer usuário, qualquer senha; só recusa `root` com `root`, `123456` ou senhas que contenham "honeypot"). Com o padrão, quase toda força bruta vira "sucesso". **Encaminhamento:** o perfil do Mellyx traz um `userdb.txt` próprio, com credenciais restritas; aí sucesso = CRÍTICA. Até o perfil existir, sucesso = ALTA.
> - Essa tabela é o que torna o RF15 implementável sem IA: regra determinística, testável caso a caso com testes unitários.

### 12.16 Motores de isca: Cowrie e OpenCanary

**Cowrie:** honeypot de SSH e Telnet escrito em Python, que registra tentativas de login e a sessão do atacante em log JSON ([Cowrie, GitHub](https://github.com/cowrie/cowrie)). Escuta por padrão na porta 2222; para a porta 22, a documentação indica redirecionamento por iptables, authbind ou setcap ([Cowrie, Installing](https://docs.cowrie.org/en/latest/INSTALL.html)). Na macvlan não há redirecionamento de porta, por isso o B3 (seção 11.4).

**OpenCanary:** honeypot multiprotocolo da Thinkst (a mesma empresa do Canary comercial), em Python, com módulos para vários serviços e detecção de port scan; o módulo de port scan é desativado na versão em container e o módulo SMB exige Samba instalado ([OpenCanary, GitHub](https://github.com/thinkst/opencanary)).

**Justificativa da escolha:** abertos (BSD-3-Clause), mantidos, logs estruturados que o normalizador consegue ler (RF14), e juntos cobrem serviços muito tocados em movimentação lateral (SSH, HTTP e FTP no MVP; SMB, RDP e outros como evolução).

**Alternativas:** Dionaea (foco em captura de malware), Conpot (ICS/SCADA, fora do perfil de PME), honeypots próprios (fora do escopo: o Mellyx não constrói motor de isca).

> [!warning] Correção no RNF03
> O **Cowrie se descreve como honeypot de média a alta interação**: o modo padrão emula um shell (média interação) e há um modo proxy que repassa a sessão para um sistema real (alta interação) ([Cowrie, GitHub](https://github.com/cowrie/cowrie)). Chamar tudo de "baixa interação" é impreciso e a banca pode pegar. O RNF03 passa a dizer: **"apenas emulação (baixa ou média interação), sem sistema real exposto ao atacante; o modo proxy do Cowrie é proibido"**.
