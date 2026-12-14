# 4.5 Stack

- **Issue:** [#77](https://github.com/zLuuuck/mellyx/issues/77)
- **Grupo:** F4 Arquitetura e projeto
- **Situação:** parcial

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

> **Atualização de 14/12/2026:** o frontend é desenvolvido pelo Caio e o backend pelo Lucas, separados pelo contrato da API (OpenAPI, documento 78). Isso pesa a favor do FastAPI no B8, porque ele gera o OpenAPI sozinho. A decisão continua em aberto no [ADR 0005](adr/0005-b8-flask-ou-fastapi.md).

## O que é

As tecnologias escolhidas, os critérios e as alternativas, e os bloqueadores técnicos que a prova de conceito respondeu.

### 11.4 Bloqueadores técnicos que o POC (I0) precisa responder

Nenhum código de produção começa antes destas respostas. Cada uma vira um registro de decisão curto (ADR) no repositório.

| # | Pergunta | Por que importa | Como o I0 responde | Decisão provisória |
|---|---|---|---|---|
| B1 | Uma varredura SYN (`nmap -sS`, padrão como root) gera evento? **Respondido (PoC de 20/11/2026): não, e a descoberta por ARP também não** | A varredura SYN não completa o handshake; Cowrie e OpenCanary são aplicações e só veem conexões aceitas. Atinge o argumento do "alerta ao primeiro toque" | Rodar a matriz de detecção (seção 18.2, E1) contra uma isca | Se não gerar: limitação declarada e teste com `-sT`/`-sV`. Sniffer de SYN/ARP no agente só como trabalho futuro |
| B2 | O portscan do OpenCanary funciona em container? | O módulo é desativado na versão Docker ([OpenCanary](https://github.com/thinkst/opencanary)); habilitar exigiria `NET_ADMIN` | Confirmar na imagem usada | **Decidido:** VARREDURA vem de eventos de conexão (tabela 9.1) |
| B3 | Como o Cowrie escuta na porta 22 dentro da macvlan? **Respondido (PoC de 20/11/2026): sysctl no container, sem capability (RNF03)** | O padrão do Cowrie é a porta 2222 ([Cowrie, Installing](https://docs.cowrie.org/en/latest/INSTALL.html)); na macvlan não há mapeamento de portas | Testar `listen_endpoints` na 22 com `NET_BIND_SERVICE` ou com `net.ipv4.ip_unprivileged_port_start=0` no namespace do container | Preferir o sysctl no container (não amplia privilégio); registrar no RNF03 |
| B4 | De onde o sensor baixa as imagens? **Parcial (PoC de 20/11/2026): imagem fixada por digest, ainda baixada da internet** | A promessa é "uma regra de saída por segmento, só para o manager"; um `pull` em registro público quebra essa promessa | No all-in-one o host é o próprio manager; testar com a VLAN de gerência sem internet | Imagens pré-carregadas no instalador (`docker save`/`load`) e fixadas por digest; registro local no manager como evolução |
| B5 | Como o agente confia no manager no primeiro contato? | Com CA própria, `curl -k` deixaria o enrollment aberto a interceptação numa rede presumida comprometida | Gerar o comando de instalação com a impressão digital do certificado | **Decidido:** RNF02 e RF04 |
| B6 | Agente em container (com o socket do Docker) ou serviço do sistema? | Container simplifica a instalação; serviço do sistema reduz superfície. A banca vai perguntar | Medir esforço de instalação dos dois no lab | Com o agente em Go (B9): binário estático como serviço do sistema, com acesso ao socket local do Docker e host dedicado (RN17) |
| B7 | O `userdb` atual do Cowrie aceita qualquer senha para root? **Causa identificada (PoC de 20/11/2026): aceita qualquer usuário e senha (`*:x:*`); decisão no perfil do Cowrie (nota da tabela 9.1)** | Muda a severidade de `login.success` (RN10) | Ler `etc/userdb.example` da versão fixada | Perfil com credenciais restritas |
| B9 | Agente em Go ou em Python? | O agente é a peça que roda no sensor e fala com o Docker: em Go vira um binário único e pequeno, sem Python no sensor, e fica comparável ao HoneyWire no E7 | Escrever o agente mínimo do POC em Go: criar a rede macvlan, subir o Cowrie, ler os logs e enviá-los à API | **Decidido em 18/11/2026; viabilidade confirmada na PoC de 20/11/2026** (escopo do I0 cumprido, inclusive multi-VLAN em trunk emulada, com apoio de IA). A regra de saída passa a valer para a **reescrita feita pelo autor**: se ela estourar o tempo reservado, o agente vai para Python. Manager continua em Python. Se o POC em Go não fechar nas horas do I0, o agente volta para Python sem retrabalho no manager |
| B8 | Flask ou FastAPI? | A justificativa do Flask é a mais fraca da seção 12 (12.3) | Decidir antes de escrever a primeira rota (início do I1) | Manter Flask se a extensão de OpenAPI escolhida custar pouco; senão, trocar antes de começar |

**Já resolvido pela documentação (sem precisar de POC):** o driver macvlan do Docker **cria a subinterface 802.1Q automaticamente** quando o `parent` tem ponto (ex.: `eth0.10`), e containers macvlan não falam com o próprio host por padrão ([Docker Docs, macvlan](https://docs.docker.com/engine/network/drivers/macvlan/)). Continua a validar no lab: vNIC do VMware aceitando modo promíscuo e MACs adicionais (checklist da seção 17).

## 12. Tecnologias e justificativas

> [!info] Como esta seção foi escrita (e como defender na banca)
> A banca não quer saber qual tecnologia é "melhor"; quer ver que **alternativas foram avaliadas** e que **conheço a ferramenta escolhida**. Por isso, cada tecnologia segue o mesmo roteiro: **o que é e como funciona**, **papel no Mellyx**, **justificativa técnica ligada a um requisito** (RF, RNF ou RN), **alternativas avaliadas** e **limitações conhecidas com mitigação**.
> Regra que nos impusemos: nenhuma justificativa do tipo "é mais fácil" ou "eu já sei usar", e nenhuma afirmação de desempenho sem medição ou fonte.

### 12.1 Critérios de seleção

Os critérios vêm dos próprios requisitos, não de preferência:

| Critério | Origem |
|---|---|
| Leveza (manager em 2 vCPU / 4 GB; instância até 256 MB) | RNF07 |
| Integridade dos dados de rede (faixa de IP, unicidade) no banco | RN02, RN03 |
| Preservar o log bruto de motores diferentes | RN01, RF14 |
| Atualização do painel sem recarregar; assistente em etapas | RNF10, RNF12 |
| Contrato consistente entre agente, API e frontend | RF11, RF13 |
| Segurança da aplicação e do host sensor | RNF09, RN17, RN18 |
| Reprodutibilidade do ambiente (dev, lab, demo) | RNF04 |
| Licença compatível com a MIT do projeto | Seção de identificação |
| Unidade de ecossistema com os componentes reutilizados (Cowrie e OpenCanary são Python) | Escopo |

### 12.2 Visão geral da stack

| Camada                         | Tecnologia                                                        | Licença            | Papel                                                       | Requisitos atendidos   |
| ------------------------------ | ----------------------------------------------------------------- | ------------------ | ----------------------------------------------------------- | ---------------------- |
| Backend                        | **Python 3 + Flask**                                              | BSD-3-Clause       | API REST do manager                                         | RNF05, RNF07           |
| Servidor de aplicação          | **Gunicorn**                                                      | MIT                | Executar o Flask em produção                                | RNF07, RNF10           |
| Agendador                      | **APScheduler**, em container próprio                             | MIT                | Sensores offline e envio de alertas pendentes               | RN07, RN13, RN22       |
| Acesso a dados                 | **SQLAlchemy + Alembic** (via Flask-SQLAlchemy e Flask-Migrate)   | MIT                | ORM e migrações versionadas                                 | RNF06                  |
| Validação                      | **Pydantic**                                                      | MIT                | Validar entrada da API e do agente                          | RNF09, RF13            |
| Autenticação                   | **Sessão com cookie seguro** (Flask-Login) + **chave por sensor** | MIT                | Usuários e agentes                                          | RF01, RN04, RN08, RN14 |
| Banco                          | **PostgreSQL**                                                    | PostgreSQL License | Persistência                                                | RN02, RN03, RN15, RF14 |
| Frontend                       | **React + TypeScript**                                            | MIT / Apache-2.0   | Interface web (SPA)                                         | RF16, RNF10, RNF12     |
| Build do frontend              | **Vite**                                                          | MIT                | Servidor de dev e build de produção                         | RNF01                  |
| Estilo                         | **Tailwind CSS**                                                  | MIT                | Sistema de design utilitário                                | RNF13                  |
| Animação                       | **Transições CSS** (sem biblioteca; Motion removido na v4)        | n/a                | Feedback de mudança de estado                               | RNF13                  |
| Gráficos                       | **Recharts**                                                      | MIT                | Gráficos do painel                                          | RF16                   |
| Proxy reverso                  | **Nginx**                                                         | BSD-2-Clause       | TLS, arquivos estáticos, proxy para a API                   | RNF02                  |
| Containers                     | **Docker Engine + Compose**                                       | Apache-2.0         | Empacotar o manager (papel A) e executar as iscas (papel B) | RNF04, RNF07           |
| Agente do sensor               | **Go**, binário estático                                          | BSD-3-Clause       | Reconciliação, coleta e envio de eventos                    | RF11, RF13, RNF04      |
| Controle do Docker pelo agente | **SDK oficial do Docker para Go**                                 | Apache-2.0         | Reconciliação do estado desejado                            | RF11                   |
| Motores de isca                | **Cowrie**, **OpenCanary**                                        | BSD-3-Clause       | Emulação de serviços                                        | Escopo                 |

Todas as licenças são permissivas e compatíveis com a MIT do Mellyx. As de terceiros ficam em `THIRD_PARTY_LICENSES.md`.

---

### 12.3 Python + Flask (API do manager)

**O que é e como funciona**
- Flask é um **microframework web para Python**, criado em 2010 por Armin Ronacher e mantido pela organização Pallets ([Flask, documentação](https://flask.palletsprojects.com/en/stable/)).
- É construído sobre o **Werkzeug** (implementação da interface WSGI, roteamento e utilitários HTTP) e usa o **Jinja** para templates ([Werkzeug](https://werkzeug.palletsprojects.com/)).
- **WSGI** (PEP 3333) é a interface padrão entre servidores web e aplicações Python: o servidor chama a aplicação uma vez por requisição, de forma síncrona ([PEP 3333](https://peps.python.org/pep-3333/)).
- O núcleo propositalmente não inclui ORM, validação ou autenticação. Essas decisões ficam com o desenvolvedor e entram por extensões ([Flask, Design Decisions](https://flask.palletsprojects.com/en/stable/design/)).
- Organização por **Blueprints** (módulos de rotas) e **application factory** (a aplicação é criada por função, o que facilita testes e configurações por ambiente).

**Papel no Mellyx:** API REST do manager: autenticação, CRUD de usuários, segmentos, sensores, perfis, instâncias e regras; endpoints do agente (enroll, heartbeat, estado desejado, estado atual, eventos); normalização, classificação e disparo de alertas.

**Justificativa técnica**
1. **Carga compatível com o modelo síncrono.** O manager faz CRUD e recebe lotes de eventos: requisições curtas. As operações longas (criar redes e containers) acontecem no agente, não no manager (seção 11.1). Não há conexões longas nem streaming que exijam um framework assíncrono.
2. **Núcleo mínimo, dependências explícitas.** Só entra o que o projeto usa, o que mantém o manager dentro do RNF07 e torna cada dependência justificável e auditável.
3. **Unidade de ecossistema.** Cowrie e OpenCanary são escritos em Python, e a normalização dos eventos (RF14) fica no manager, perto da classificação. O agente (em Go, B9) só coleta e envia as linhas brutas em lotes; a fronteira entre os dois é o contrato da API (OpenAPI), não código compartilhado.
4. **Precedente na mesma categoria de sistema.** O MHN, plataforma de gestão centralizada de honeypots, é uma aplicação Flask com API para registro de sensores e envio de logs ([MHN, GitHub](https://github.com/pwnlandia/mhn)).

**Alternativas avaliadas**

| Alternativa | Características | Por que não |
|---|---|---|
| FastAPI | ASGI (assíncrono), validação e OpenAPI integrados via Pydantic | Vantagens aparecem com muitas conexões simultâneas longas, que o polling iniciado pelo agente não gera. Pydantic e OpenAPI podem ser incorporados ao Flask |
| Django (+ DRF) | Framework completo: ORM, admin, autenticação, migrações | Acoplamento e peso maiores que o necessário para uma API; o admin e o sistema de templates não seriam usados |
| Node.js (Express/NestJS) | Assíncrono por evento | Quebra a unidade de linguagem com agente e motores de isca |
| Go (Gin/Echo) | Binário compilado, alto desempenho | Idem; e desempenho não é o gargalo de um manager com poucos sensores |

> [!question] Decisão a revisar no início do I1 (B8)
> A justificativa acima é a mais fraca desta seção: "Pydantic e OpenAPI podem ser incorporados ao Flask" equivale a montar à mão o que o FastAPI entrega pronto, e o critério de contrato consistente (12.1) favorece o FastAPI. Antes da primeira rota, escolher a extensão concreta de OpenAPI para Flask e estimar o custo; se for alto, trocar para FastAPI. Depois de escrita a API, a troca fica cara.

**Limitações conhecidas e mitigação**
- O servidor embutido do Flask é só para desenvolvimento; em produção é necessário um servidor WSGI ([Flask, Deploying to Production](https://flask.palletsprojects.com/en/stable/deploying/)). > **Gunicorn** (12.4).
- O Flask aceita views `async`, mas cada requisição continua ocupando um worker; não há ganho de concorrência equivalente a um framework ASGI ([Flask, Using async and await](https://flask.palletsprojects.com/en/stable/async-await/)). > Aceito por projeto: carga curta e baixa.
- Sem validação nem documentação da API nativas. > **Pydantic** (12.6) e especificação OpenAPI escrita incremento a incremento, a partir do I1.
- Tarefas periódicas (verificar sensores offline, RN07; enviar e reenviar webhooks, RN13 e RN22) não são papel de um framework web. > Processo agendador separado no compose (APScheduler em container próprio).

### 12.4 Gunicorn (servidor WSGI)

**O que é:** servidor HTTP WSGI para Unix com modelo **pre-fork**: um processo mestre gerencia um conjunto de processos *workers*, e cada worker atende requisições ([Gunicorn, Design](https://docs.gunicorn.org/en/stable/design.html)).

**Justificativa:** paralelismo por processos (contorna o GIL do Python para requisições simultâneas), reinício automático de workers com falha, número de workers configurável conforme a CPU disponível (RNF07).

**Alternativas:** uWSGI (mais opções, configuração mais extensa), Waitress (multiplataforma, por threads), servidor embutido (inadequado para produção).

**Limitação:** worker síncrono bloqueado por requisição lenta. > Timeouts configurados e operações pesadas fora da requisição.

### 12.5 SQLAlchemy + Alembic (acesso a dados e migrações)

**O que é:** SQLAlchemy é um toolkit SQL e ORM para Python com duas camadas: **Core** (construção de SQL) e **ORM** (mapeamento de classes para tabelas) ([SQLAlchemy](https://docs.sqlalchemy.org/)). Alembic é a ferramenta de **migrações versionadas** do mesmo autor ([Alembic](https://alembic.sqlalchemy.org/)). Flask-SQLAlchemy e Flask-Migrate fazem a integração com o Flask.

**Justificativa técnica**
- O diagrama de classes (seção 13.7) mapeia diretamente para o ORM.
- Consultas parametrizadas por padrão, o que reduz o risco de injeção de SQL (RNF09).
- Suporte aos tipos específicos do PostgreSQL usados no modelo (`INET`, `CIDR`, `MACADDR`, `JSONB`) por meio do dialeto PostgreSQL.
- **Migrações versionadas**: a evolução do esquema fica registrada no repositório e é reproduzível no lab e na demo. Isso também documenta o modelo de dados para a banca.

**Alternativas:** SQL puro com psycopg (controle total, mas sem migrações e com mapeamento manual), Peewee (ORM menor, com ecossistema de migrações menos maduro), Django ORM (preso ao Django).

**Limitação:** o ORM pode gerar consultas ineficientes (problema N+1) em listagens. > Carregamento antecipado (*eager loading*) nas telas de lista e SQL escrito à mão na *view* do painel.

### 12.6 Pydantic (validação)

**O que é:** biblioteca de validação de dados baseada em anotações de tipo do Python; a partir da versão 2, o núcleo de validação é implementado em Rust ([Pydantic](https://docs.pydantic.dev/latest/)).

**Justificativa:** toda entrada externa (formulários, lotes de eventos do agente) é validada na fronteira da API antes de chegar ao domínio (RNF09). Os mesmos modelos descrevem o contrato da API e podem gerar esquema JSON/OpenAPI (a geração automática de tipos para o frontend ficou para trabalho futuro, 12.9).

**Alternativas:** marshmallow (maduro, orientado a serialização, sem uso de anotações de tipo), validação manual (sujeita a lacunas).

**Limitação:** validação só onde for chamada. > Regra de código: nenhum endpoint lê `request.json` sem passar por um modelo.

### 12.7 Autenticação: sessão para usuários, chave para agentes

**Usuários (Administrador e Analista):** **sessão no servidor com cookie** `HttpOnly`, `Secure` e `SameSite`, via Flask-Login ([Flask-Login](https://flask-login.readthedocs.io/)); senhas com **Argon2id**, recomendação do OWASP para armazenamento de senhas ([OWASP, Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)).
- **Por que sessão e não JWT:** frontend e API ficam na mesma origem atrás do Nginx, então o cookie funciona sem complicação. Sessão no servidor **pode ser revogada imediatamente** (desativar usuário, RN14), enquanto um JWT continua válido até expirar, a menos que se implemente lista de revogação. Atributos do cookie seguem o OWASP ([OWASP, Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)).
- Com cookie de sessão, é preciso **proteção contra CSRF** nas requisições que alteram estado (token CSRF ou `SameSite=Strict` + verificação de origem).

**Agentes:** **token de enrollment** de uso único (RN04) trocado por uma **chave por sensor**, enviada em cabeçalho sobre TLS e armazenada no banco só como hash. Revogar o sensor invalida a chave (RN08).
- **Alternativa avaliada:** mTLS (certificado de cliente por sensor). É mais forte, mas exige uma CA própria e gestão de certificados, o que fica como trabalho futuro.

### 12.8 PostgreSQL (banco de dados)

**O que é e como funciona**
- SGBD relacional objeto de código aberto, com origem no projeto POSTGRES da Universidade da Califórnia em Berkeley (1986) ([PostgreSQL, About](https://www.postgresql.org/about/)). Licença própria, permissiva ([PostgreSQL License](https://www.postgresql.org/about/licence/)).
- Transações ACID e controle de concorrência por **MVCC**: leitores não bloqueiam escritores e vice-versa ([PostgreSQL, MVCC](https://www.postgresql.org/docs/current/mvcc-intro.html)). Relevante porque sensores gravam eventos enquanto a interface lê o painel.
- Política de versões: cada versão maior é suportada por cinco anos ([PostgreSQL, Versioning Policy](https://www.postgresql.org/support/versioning/)). > Usar a versão maior estável mais recente no início do desenvolvimento e fixá-la no compose.

**Justificativa técnica (recursos usados pelo modelo de dados)**

| Recurso | Uso no Mellyx | Regra |
|---|---|---|
| Tipos `inet`, `cidr`, `macaddr` ([docs](https://www.postgresql.org/docs/current/datatype-net-types.html)) | IP das instâncias, subrede e faixa dos segmentos, MAC | RN02, RN03 |
| Operadores de contenção de rede, como `<<` e `<<=` ([docs](https://www.postgresql.org/docs/current/functions-net.html)) | "IP está na faixa", "faixa está na subrede" direto em SQL | RN02, RN03 |
| `JSONB` ([docs](https://www.postgresql.org/docs/current/datatype-json.html)) | `dados_brutos` do evento e configuração dos perfis | RN01, RF14 |
| Índice parcial ([docs](https://www.postgresql.org/docs/current/indexes-partial.html)) | IP único só entre instâncias não removidas | RN02 |
| `CHECK` e chaves estrangeiras ([docs](https://www.postgresql.org/docs/current/ddl-constraints.html)) | Alerta com exatamente um de `evento_id`/`sensor_id`; estados válidos | Modelo 15.2 |
| Papéis e `GRANT` | Auditoria só com `INSERT`/`SELECT` | RN15 |
| Particionamento declarativo ([docs](https://www.postgresql.org/docs/current/ddl-partitioning.html)) | Opção para `EVENTO` por data, se o volume crescer | Limitação |

**Alternativas avaliadas**

| Alternativa | Por que não |
|---|---|
| MySQL / MariaDB | Relacionais e maduros, mas sem tipos de rede nativos; RN02 e RN03 iriam para a aplicação |
| SQLite | Um único escritor por vez; inadequado para vários sensores gravando com a interface lendo ([SQLite, Appropriate Uses](https://www.sqlite.org/whentouse.html)) |
| MongoDB | Flexível para logs, mas o núcleo do modelo é fortemente relacional (sensor > interface > segmento > instância) e precisa de integridade referencial |
| Elasticsearch / OpenSearch | Excelentes para busca em logs, mas exigem muita memória (conflita com RNF07). Trabalho futuro para volumes grandes |

**Limitações e mitigação:** crescimento da tabela de eventos > índices por data/origem/classificação, política de retenção configurável e particionamento como evolução.

### 12.9 React + TypeScript (frontend)

**O que é e como funciona**
- **React** é uma biblioteca para construir interfaces a partir de **componentes** declarativos; o React calcula as diferenças entre renderizações e atualiza só o necessário no DOM ([React](https://react.dev/learn)). Mantida pela Meta, licença MIT.
- **TypeScript** é um superconjunto do JavaScript com **tipagem estática**, compilado para JavaScript; os tipos são verificados em tempo de compilação e **removidos em tempo de execução** ([TypeScript](https://www.typescriptlang.org/docs/)). Mantido pela Microsoft, licença Apache-2.0.

**Papel no Mellyx:** SPA com as telas do MVP (login, painel, eventos e detalhe, sensores e enrollment, honeypots e assistente de implantação, segmentos, perfis em modo consulta, regras, auditoria).

**Justificativa técnica**
1. **Componentização:** badge de severidade, tabela com filtros, card de status e formulário de segmento se repetem em várias telas (RF16).
2. **SPA:** painel e status de sensores atualizam sem recarregar a página (RNF10); o assistente de implantação mantém estado entre etapas (RNF12).
3. **Tipagem:** o sistema tem três partes conversando (agente, API, frontend). No MVP, os tipos do frontend são escritos a partir do contrato; gerá-los do esquema da API (para que divergências apareçam **na compilação**) é trabalho futuro.

**Alternativas avaliadas**

| Alternativa | Por que não |
|---|---|
| Templates Jinja renderizados pelo Flask (+ htmx) | **Alternativa mais séria:** menos peças e sem build. Fica pior para painel com atualização frequente e para o assistente em várias etapas com validação no cliente |
| Vue | Capaz e equivalente para o porte; a escolha entre os dois não muda o resultado técnico. Critério de desempate: ecossistema de componentes acessíveis e de gráficos |
| Angular | Framework completo e opinativo; estrutura mais pesada que o porte do projeto |
| Next.js | Renderização no servidor não traz ganho num painel interno autenticado e exigiria um servidor Node a mais |

**Limitações e mitigação**
- Tipos do TypeScript **não existem em tempo de execução**: dado errado vindo da API passa sem aviso. > Validação na fronteira do backend (Pydantic).
- SPA leva estado ao cliente. > Autorização **sempre** verificada no backend (RN14); o frontend só esconde botões.

### 12.10 Vite (ferramenta de build)

**O que é:** ferramenta de build para frontend. Em desenvolvimento, serve o código como **módulos ES nativos** do navegador e pré-processa dependências com **esbuild**; em produção, gera um bundle otimizado com **Rollup** ([Vite, Why Vite](https://vite.dev/guide/why.html)).

**Justificativa:** o servidor de desenvolvimento não precisa empacotar a aplicação inteira a cada alteração, porque o navegador carrega os módulos sob demanda; a atualização em tempo real (HMR) é por módulo. O build de produção faz *tree-shaking* e divisão de código, gerando arquivos estáticos servidos pelo Nginx.

**Alternativas:** Create React App foi **descontinuado** pela equipe do React em fevereiro de 2025 ([React Blog](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)); webpack configurado manualmente (flexível, configuração muito mais extensa); Parcel (configuração zero, ecossistema menor).

**Limitação:** o Vite só gera arquivos estáticos. > Servidos pelo Nginx (12.14).

### 12.11 Tailwind CSS (estilo)

**O que é:** framework CSS **utilitário**: a interface é estilizada com classes pequenas e de propósito único (espaçamento, cor, tipografia) aplicadas no próprio componente ([Tailwind, Styling with utility classes](https://tailwindcss.com/docs/styling-with-utility-classes)). Na geração, só as classes efetivamente usadas entram no CSS final.

**Justificativa técnica**
- **CSS final pequeno**, gerado a partir do que é usado.
- **Tokens de design centralizados** (cores de severidade, espaçamento, tipografia): garante consistência e facilita cumprir o contraste mínimo da WCAG em todas as telas (RNF13).
- Estilos ficam junto do componente, sem folhas de estilo globais que se sobrepõem.

**Alternativas:** Bootstrap (componentes prontos, estética padronizada e customização mais trabalhosa), CSS Modules (isolamento por componente, sem sistema de design embutido), MUI (biblioteca completa de componentes, mais pesada e com estética marcante), styled-components (CSS-in-JS com custo em tempo de execução).

**Limitação:** marcação com muitas classes. > Extrair componentes reutilizáveis (Button, Badge, Card) e, se útil, usar uma coleção de componentes acessíveis baseada em Tailwind.

### 12.12 Animação: só transições CSS

**Decisão (v4):** a biblioteca Motion saiu da stack. As transições do próprio CSS (via classes do Tailwind) cobrem o único uso justificável, que é **feedback visual de mudança de estado**: evento novo entrando na lista, sensor passando a offline, instância mudando de PENDENTE para ATIVA. Cada dependência a mais é custo de manutenção (risco 11).

**Regras de uso**
1. Animação só para comunicar mudança de estado, nunca como enfeite.
2. Respeitar a preferência do sistema **`prefers-reduced-motion`**, desativando animações para quem pediu ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)). > RNF13.

**Alternativas avaliadas:** Motion (antiga Framer Motion), GSAP e React Spring resolvem animações de saída e de layout que o CSS puro não faz bem. Nenhuma é necessária no MVP; Motion volta como trabalho futuro se uma animação de saída de item de lista fizer falta.

### 12.13 Recharts (gráficos)

**O que é:** biblioteca de gráficos para React, com componentes declarativos que renderizam **SVG** ([Recharts](https://recharts.org/)).

**Justificativa:** gráficos do painel (eventos por severidade ao longo do tempo, eventos por segmento) como componentes React, com a mesma paleta dos tokens do Tailwind.

**Alternativas:** Chart.js (Canvas, bom para muitos pontos, integração com React por wrapper), ECharts (muito completo, mais pesado), D3 puro (flexibilidade total, custo alto de implementação).

**Limitação:** SVG perde desempenho com milhares de pontos. > **Agregar no backend** (contagem por intervalo) e enviar poucos pontos ao gráfico, o que também reduz tráfego.

### 12.14 Nginx (proxy reverso)

**O que é:** servidor HTTP e proxy reverso orientado a eventos ([Nginx](https://nginx.org/en/docs/)).

**Papel e justificativa**
- **Terminação TLS** para usuários e agentes (RNF02).
- Servir os arquivos estáticos gerados pelo Vite.
- Encaminhar `/api` ao Gunicorn, com frontend e API na **mesma origem** (sem CORS; cookie de sessão simples, 12.7).
- Limites de tamanho de requisição e de taxa nos endpoints do agente (proteção básica contra abuso).

**Alternativas:** Caddy (HTTPS automático, ótimo para domínios públicos, mas no lab interno o certificado será de CA própria de qualquer forma) ([Caddy](https://caddyserver.com/docs/automatic-https)); Traefik (focado em descoberta dinâmica de serviços, desnecessária aqui); expor o Gunicorn direto (sem TLS adequado nem servidor de estáticos).

### 12.15 Docker (dois papéis distintos)

**O que é e como funciona:** plataforma de containers. Um container é um processo isolado do host por **namespaces** do kernel Linux (rede, processos, sistema de arquivos) e limitado por **cgroups** (CPU, memória), **compartilhando o kernel do host** ([Docker overview](https://docs.docker.com/get-started/docker-overview/); [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html); [cgroups(7)](https://man7.org/linux/man-pages/man7/cgroups.7.html)). Compartilhar o kernel explica tanto a leveza quanto a limitação de fingerprint de SO (seção 14, item 4).

> [!warning] Correção de entendimento
> **O manager não sobe os containers das iscas.** O manager guarda o **estado desejado**; quem cria redes e containers é o **agente no sensor** (seção 11.1). Na monografia, escrever sempre assim, senão contradiz a arquitetura cliente e servidor.

**Papel A, empacotamento do manager (Docker Compose)**
- Serviços: `nginx`, `api` (Gunicorn + Flask), `scheduler`, `db` (PostgreSQL), definidos num `compose.yaml` ([Docker Compose](https://docs.docker.com/compose/)).
- **Justificativa:** o mesmo ambiente no PC de desenvolvimento, no lab e na demo (RNF04); isolamento entre serviços; subida com um comando.
- **Alternativas:** instalação direta no SO (sem reprodutibilidade), uma VM por serviço (isolamento mais forte, custo de recurso incompatível com RNF07).

**Papel B, runtime das iscas no sensor (controlado pelo agente)**
- **Justificativa:** containers sobem em segundos e ocupam pouca memória, permitindo várias instâncias por sensor (RNF07). O driver **macvlan** dá IP e MAC próprios a cada instância dentro da VLAN, via subinterface 802.1Q, que o próprio Docker cria quando o `parent` tem ponto ([Docker Docs, macvlan](https://docs.docker.com/engine/network/drivers/macvlan/)); o **ipvlan** fica como alternativa onde há limite de MAC por porta ([Docker Docs, ipvlan](https://docs.docker.com/engine/network/drivers/ipvlan/)).
- **Decisão: SDK em vez de CLI do Compose.** O agente usa o **SDK oficial do Docker para Go**, que chama a API do Docker Engine diretamente ([Docker, SDKs da Engine API](https://docs.docker.com/reference/api/engine/sdk/)); o Docker SDK for Python fica como alternativa se o agente voltar para Python (B9). Motivo técnico: a reconciliação (RF11) precisa **listar, comparar, criar e remover** recursos e tratar erros de forma estruturada (exceções com código), o que é frágil quando se interpreta a saída em texto da CLI. Os "composes personalizados por perfil" continuam existindo como **especificação declarativa** gerada pelo manager (perfil + rede + IP); o agente a traduz em chamadas do SDK.
- **Alternativas avaliadas:** VMs por isca (fingerprint de SO real, custo alto; trabalho futuro), LXC (containers de sistema, mais próximos de VM), **Podman** (sem daemon ([Podman](https://podman.io/)); trabalho futuro). **Atenção:** macvlan no Podman só funciona em modo root ([Podman, network create](https://docs.podman.io/en/v5.3.1/markdown/podman-network-create.1.html)), então o modo rootless, que seria o ganho de segurança, não vale para as iscas. A documentação também não indica criação automática da subinterface 802.1Q, que o Docker faz; o agente teria de criá-la.

**Limitação crítica (a banca de segurança vai perguntar):** quem controla o daemon do Docker tem, na prática, **privilégio de root no host** ([Docker Docs, daemon attack surface](https://docs.docker.com/engine/security/#docker-daemon-attack-surface)); o OWASP recomenda não expor o socket do Docker ([OWASP, Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)).
> Mitigações: host dedicado ao Mellyx (RN17); o agente **não expõe porta nenhuma** (só conexões de saída); containers das iscas sem privilégio, sem `--privileged`, sem montar o socket, com sistema de arquivos somente leitura onde o motor permitir e limites de memória (RNF03, RNF07); chave por sensor revogável (RN08). Podman rootless como evolução.

### 12.16 Motores de isca: Cowrie e OpenCanary

**Cowrie:** honeypot de SSH e Telnet escrito em Python, que registra tentativas de login e a sessão do atacante em log JSON ([Cowrie, GitHub](https://github.com/cowrie/cowrie)). Escuta por padrão na porta 2222; para a porta 22, a documentação indica redirecionamento por iptables, authbind ou setcap ([Cowrie, Installing](https://docs.cowrie.org/en/latest/INSTALL.html)). Na macvlan não há redirecionamento de porta, por isso o B3 (seção 11.4).

**OpenCanary:** honeypot multiprotocolo da Thinkst (a mesma empresa do Canary comercial), em Python, com módulos para vários serviços e detecção de port scan; o módulo de port scan é desativado na versão em container e o módulo SMB exige Samba instalado ([OpenCanary, GitHub](https://github.com/thinkst/opencanary)).

**Justificativa da escolha:** abertos (BSD-3-Clause), mantidos, logs estruturados que o normalizador consegue ler (RF14), e juntos cobrem serviços muito tocados em movimentação lateral (SSH, HTTP e FTP no MVP; SMB, RDP e outros como evolução).

**Alternativas:** Dionaea (foco em captura de malware), Conpot (ICS/SCADA, fora do perfil de PME), honeypots próprios (fora do escopo: o Mellyx não constrói motor de isca).

> [!warning] Correção no RNF03
> O **Cowrie se descreve como honeypot de média a alta interação**: o modo padrão emula um shell (média interação) e há um modo proxy que repassa a sessão para um sistema real (alta interação) ([Cowrie, GitHub](https://github.com/cowrie/cowrie)). Chamar tudo de "baixa interação" é impreciso e a banca pode pegar. O RNF03 passa a dizer: **"apenas emulação (baixa ou média interação), sem sistema real exposto ao atacante; o modo proxy do Cowrie é proibido"**.

### 12.17 Resumo para a apresentação

Uma frase por tecnologia, para o slide:

| Tecnologia | Frase |
|---|---|
| Flask | Microframework WSGI enxuto, adequado a uma API de requisições curtas, no mesmo ecossistema Python dos motores de isca |
| Go (agente) | Binário único e pequeno no sensor, sem interpretador; concorrência nativa para coletar, enviar e reconciliar ao mesmo tempo; linguagem do próprio Docker |
| PostgreSQL | Tipos e operadores de rede nativos, JSONB e restrições que implementam as regras de negócio no próprio banco |
| React + TS | Componentes reutilizáveis para uma SPA com atualização frequente, com contrato tipado entre três partes do sistema |
| Vite | Build moderno com ESM nativo no desenvolvimento e bundle otimizado em produção; substitui o CRA descontinuado |
| Tailwind | CSS gerado só com o que é usado e tokens de design centralizados para consistência e acessibilidade |
| Docker | Reprodutibilidade do manager e densidade de iscas com IP próprio via macvlan, com o risco do daemon mitigado por regras |

### 12.18 Go no agente do sensor (B9)

**Decisão (18/11/2026, sujeita ao POC):** só o agente sai do Python. Manager, frontend, banco e iscas não mudam.

- **Por quê:** o agente é o que roda no sensor e conversa com o Docker. Em Go ele vira um **binário estático** instalado com um único comando, sem Python nem dependências no sensor, o que simplifica os bloqueadores B4 e B6 e reduz o consumo no host. Go é a linguagem do próprio Docker e tem SDK oficial ([Docker, SDKs da Engine API](https://docs.docker.com/reference/api/engine/sdk/)), e a concorrência nativa (goroutines) encaixa nas três tarefas paralelas do agente: reconciliar, coletar e enviar eventos.
- **O que não muda:** Cowrie e OpenCanary continuam em container; a normalização e a classificação continuam no manager (Python). O ganho de leveza está no agente; a maior parte do consumo do sensor continua sendo das iscas, e isso é medido no E4, não prometido.
- **Efeito colateral útil:** mesma linguagem do HoneyWire (o E7 compara arquitetura, não linguagem) e base para a contribuição depois do TCC.
- **Custos:** cerca de 15 h para aprender Go (incluídas no I0); duas linguagens no projeto; o contrato da API entre agente e manager passa a ser fronteira formal (OpenAPI, tarefa 4.6). O agente é caminho crítico e fica com o Lucas; o Caio cuida do frontend.
- **Regra de saída:** se o agente mínimo em Go não fechar dentro das horas do I0, ele volta para Python e o resto do plano segue igual.
- **Validação externa (comunicação pessoal, LinkedIn, 20/11/2026; permissão para citar concedida por ele no mesmo dia):** o autor do HoneyWire contou que começou em Python achando que seria um script rápido e migrou para Go quando o projeto cresceu, pelos mesmos motivos desta seção: arquitetura cliente e servidor com API, poucas dependências (menor superfície de ataque), componentes de até 50 MB, executável único sem dependências no host e frontend embutido no binário. Ele também defende que boa UX aumenta o retorno de ferramentas assim ao reduzir o tempo de manutenção. **Uso no E7:** comparar o tamanho do agente do Mellyx com esse teto de 50 MB.
- **Por que o manager continua em Python mesmo assim:** os mesmos argumentos valem para o manager, mas o custo de reescrever API, banco e autenticação em Go não cabe no recesso. Manager em Go fica como trabalho futuro.

## ADRs

Os ADRs dos bloqueadores estão em [`adr/`](adr/README.md): B9 (0001), B3 (0002), B1 (0003), B7 (0004, proposto) e B8 (0005, em aberto).
