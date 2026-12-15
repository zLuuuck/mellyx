# 3.5 Casos de uso

- **Issue:** [#71](https://github.com/zLuuuck/mellyx/issues/71)
- **Grupo:** F3 Análise e requisitos
- **Situação:** pronta, falta revisão

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

As interações dos atores com o sistema (UC01 a UC16), o diagrama e a rastreabilidade com RF e RN.

## 10. Casos de uso (UC)

### 10.1 Lista
| ID   | Caso de uso                  | Ator principal          | RFs              | RNs                                | No MVP                           |
| ---- | ---------------------------- | ----------------------- | ---------------- | ---------------------------------- | -------------------------------- |
| UC01 | Autenticar usuário           | Administrador, Analista | RF01, RF21       | RN14                               | Sim                              |
| UC02 | Gerenciar usuários           | Administrador           | RF02             | RN14, RN15                         | Não (futuro)                     |
| UC03 | Gerenciar segmentos          | Administrador           | RF03             | RN03, RN15, RN16                   | Sim                              |
| UC04 | Gerar token de enrollment    | Administrador           | RF04             | RN04, RN17                         | Sim                              |
| UC05 | Registrar sensor             | Agente                  | RF05, RF06       | RN04, RN06, RN15                   | Sim                              |
| UC06 | Revogar sensor               | Administrador           | RF07             | RN08, RN15, RN21                   | Sim                              |
| UC07 | Consultar perfis de honeypot | Administrador, Analista | RF09             | n/a                                | Sim (só consulta; catálogo fixo) |
| UC08 | Implantar honeypot           | Administrador           | RF10             | RN02, RN05, RN06, RN15, RN18       | Sim                              |
| UC09 | Remover honeypot             | Administrador           | RF12             | RN15                               | Sim                              |
| UC10 | Sincronizar estado desejado  | Agente                  | RF11             | RN06, RN08, RN21                   | Sim                              |
| UC11 | Enviar heartbeat             | Agente                  | RF08             | RN07                               | Sim                              |
| UC12 | Enviar eventos               | Agente                  | RF13, RF14, RF15 | RN01, RN09, RN10, RN12, RN19, RN20 | Sim                              |
| UC13 | Consultar painel e eventos   | Administrador, Analista | RF16             | RN14, RN19                         | Sim                              |
| UC14 | Configurar regras de alerta  | Administrador           | RF17             | RN12, RN15                         | Sim                              |
| UC15 | Consultar auditoria          | Administrador           | RF19             | RN15                               | Sim                              |
| UC16 | Enviar alertas pendentes     | Agendador               | RF18, RF22       | RN07, RN13, RN22                   | Sim                              |

### 10.2 Diagrama de casos de uso

> [!note]
> O Mermaid não tem diagrama de casos de uso UML nativo; este é uma aproximação para a nota. Na monografia, redesenhamos em ferramenta UML (Astah, draw.io ou PlantUML).
```mermaid
flowchart LR
    ADM(["👤 Administrador"])
    ANA(["👤 Analista"])
    AGT(["⚙️ Agente"])
    SCH(["⏱️ Agendador"])
    WH(["☁️ Webhook"])

    subgraph SIS["Mellyx (MVP)"]
        UC01(["UC01 Autenticar usuário"])
        UC03(["UC03 Gerenciar segmentos"])
        UC04(["UC04 Gerar token de enrollment"])
        UC05(["UC05 Registrar sensor"])
        UC06(["UC06 Revogar sensor"])
        UC07(["UC07 Consultar perfis de honeypot"])
        UC08(["UC08 Implantar honeypot"])
        UC09(["UC09 Remover honeypot"])
        UC10(["UC10 Sincronizar estado desejado"])
        UC11(["UC11 Enviar heartbeat"])
        UC12(["UC12 Enviar eventos"])
        UC13(["UC13 Consultar painel e eventos"])
        UC14(["UC14 Configurar regras de alerta"])
        UC15(["UC15 Consultar auditoria"])
        UC16(["UC16 Enviar alertas pendentes"])
    end

    ADM --- UC01 & UC03 & UC04 & UC06 & UC07 & UC08 & UC09 & UC13 & UC14 & UC15
    ANA --- UC01 & UC07 & UC13
    AGT --- UC05 & UC10 & UC11 & UC12
    SCH --- UC16
    UC16 --- WH
```

> [!note] UC02 (Gerenciar usuários) fica fora do diagrama do MVP; volta como trabalho futuro.

### 10.3 Especificação dos casos de uso principais

#### UC05, Registrar sensor

| Campo | Descrição |
|---|---|
| **Ator** | Agente |
| **Pré-condição** | Administrador gerou um token (UC04) e executou o comando de instalação no host sensor. |
| **Pós-condição** | Sensor cadastrado com status ONLINE e credencial própria; token marcado como usado. |

**Fluxo principal**
1. O agente valida o certificado do manager pela impressão digital recebida no comando de instalação (RNF02) e envia o token, o hostname, a versão e a lista de interfaces (nome, se suporta macvlan).
2. O manager valida o token (existe, não expirou, não foi usado, RN04).
3. O manager cria o sensor, marca o token como usado e gera uma credencial exclusiva.
4. O manager devolve o identificador do sensor e a credencial (exibida uma única vez).
5. O agente armazena a credencial localmente e passa a enviar heartbeats (UC11).
6. O administrador vê o sensor na lista e associa cada interface a um segmento (RF06).

**Fluxos alternativos**
- **1a. Certificado não confere:** o agente aborta sem enviar o token.
- **2a. Token inválido, expirado ou já usado:** o manager rejeita e registra a tentativa na auditoria; o agente exibe erro e encerra.
- **6a. Interface sem suporte a macvlan:** a interface é registrada, mas não recebe instâncias no MVP (RN06; PORTMAP é trabalho futuro).

#### UC08, Implantar honeypot

| Campo | Descrição |
|---|---|
| **Ator** | Administrador |
| **Pré-condição** | Usuário autenticado como Administrador; existe ao menos um sensor ONLINE com interface associada a um segmento. |
| **Pós-condição** | Instância criada com estado desejado ATIVA; o agente a coloca no ar no próximo ciclo (UC10). |

**Fluxo principal**
1. O administrador escolhe **segmento**, **sensor** (filtrado pelos que têm interface no segmento, RN05) e **perfil**.
2. O sistema sugere o próximo IP livre da faixa reservada e mostra os serviços do perfil.
3. O administrador confirma.
4. O sistema valida as regras (RN02, RN05, RN06), grava a instância com estado desejado ATIVA e estado atual PENDENTE e registra auditoria (RN15).
5. No próximo ciclo, o agente cria a instância e reporta ATIVA (UC10).

**Fluxos alternativos**
- **4a. IP fora da faixa ou em uso:** o sistema recusa e informa o motivo.
- **5a. Falha ao criar o container:** o agente reporta FALHA com a mensagem de erro; a instância aparece em vermelho no painel.

#### UC12, Enviar eventos

| Campo | Descrição |
|---|---|
| **Ator** | Agente |
| **Pré-condição** | Sensor ONLINE com ao menos uma instância ATIVA. |
| **Pós-condição** | Eventos gravados, classificados e, se aplicável, alertados. |

**Fluxo principal**
1. Um atacante interage com um honeypot, que grava a interação no seu log.
2. O agente lê as novas linhas a cada 2 a 5 s e envia um lote ao manager, autenticado com a credencial do sensor, com a chave de idempotência de cada evento (RN20).
3. O manager normaliza cada evento conforme o motor de origem.
4. O manager classifica e atribui severidade (RN09, RN10) e mascara credenciais capturadas para exibição (RN19).
5. O manager grava os eventos, ignorando chaves já recebidas (RN20).
6. O manager avalia as regras de alerta ativas; para cada regra satisfeita, cria um alerta PENDENTE (respeitando RN12). O agendador envia o webhook depois (RN13, RN22, UC16).
7. O evento aparece no painel.

**Fluxos alternativos**
- **2a. Manager indisponível:** o agente guarda o lote localmente e reenvia depois (RNF11).
- **2b. Credencial revogada:** o manager rejeita; o agente remove as instâncias locais e encerra (RN08, RN21).
- **3a. Formato desconhecido:** o evento é gravado com classificação INDEFINIDA e dados brutos preservados (RN01: nada é descartado).
- **6a. Webhook falhou 3 vezes (no agendador):** alerta fica com status FALHA; evento permanece gravado.

## Quadros de rastreabilidade

### UC x RF x RN

Copiado da lista da §10.1, com os RF e RN de cada UC.

| UC | Nome | RF | RN | No MVP |
|---|---|---|---|---|
| UC01 | Autenticar usuário | RF01, RF21 | RN14 | Sim |
| UC02 | Gerenciar usuários | RF02 | RN14, RN15 | Não (futuro) |
| UC03 | Gerenciar segmentos | RF03 | RN03, RN15, RN16 | Sim |
| UC04 | Gerar token de enrollment | RF04 | RN04, RN17 | Sim |
| UC05 | Registrar sensor | RF05, RF06 | RN04, RN06, RN15 | Sim |
| UC06 | Revogar sensor | RF07 | RN08, RN15, RN21 | Sim |
| UC07 | Consultar perfis de honeypot | RF09 | n/a | Sim |
| UC08 | Implantar honeypot | RF10 | RN02, RN05, RN06, RN15, RN18 | Sim |
| UC09 | Remover honeypot | RF12 | RN15 | Sim |
| UC10 | Sincronizar estado desejado | RF11 | RN06, RN08, RN21 | Sim |
| UC11 | Enviar heartbeat | RF08 | RN07 | Sim |
| UC12 | Enviar eventos | RF13, RF14, RF15 | RN01, RN09, RN10, RN12, RN19, RN20 | Sim |
| UC13 | Consultar painel e eventos | RF16 | RN14, RN19 | Sim |
| UC14 | Configurar regras de alerta | RF17 | RN12, RN15 | Sim |
| UC15 | Consultar auditoria | RF19 | RN15 | Sim |
| UC16 | Enviar alertas pendentes | RF18, RF22 | RN07, RN13, RN22 | Sim |

### Cobertura

- **RF sem UC:** RF20 (exportar CSV), que é trabalho futuro. Todos os outros RF aparecem em pelo menos um UC.
- **RN sem UC:** RN11 (adiada para trabalho futuro) e RN23, que é uma regra do agente, sem interação de ator. A RN23 se liga ao UC10 (o agente só executa o permitido ao sincronizar); proposta: acrescentá-la ao UC10. RN17 e RN18 se ligam à instalação (UC04) e à implantação (UC08).
- **UC x telas:** no mapeamento de telas, em `../arquitetura-projeto/79-prototipo-telas.md`.

## Especificação dos casos de uso restantes

Formato do Projeto Lógico (cap. 5): ator, descrição, relacionamentos, pré e pós-condição, fluxo principal, FA e FE com o passo de origem, RN e RF. Os códigos de tela (TL) estão no mapeamento de telas, em `../arquitetura-projeto/79-prototipo-telas.md`. As três especificações que já existiam (UC05, UC08 e UC12) estão no conteúdo transcrito acima.

### UC01, Autenticar usuário

| Campo | Descrição |
|---|---|
| **Ator** | Administrador, Analista |
| **Descrição** | O usuário entra no sistema com e-mail e senha. |
| **Relacionamentos** | Nenhum |
| **Pré-condição** | Usuário cadastrado e ativo. |
| **Pós-condição** | Sessão autenticada com o perfil do usuário. |
| **RN** | RN14 |
| **RF** | RF01, RF21 |

**Fluxo principal**

1. O usuário abre a tela de login (TL01) e informa e-mail e senha.
2. O sistema confere se a conta não passou do limite de tentativas.
3. O sistema confere a senha com o hash Argon2id (RNF09).
4. O sistema cria a sessão com cookie seguro.
5. Se a troca de senha está pendente, segue para o FA 5a; senão, abre o painel (TL03).

**Fluxos alternativos (FA) e de exceção (FE)**

- **FA 5a. Primeiro acesso:** o sistema leva à troca de senha (TL02); o usuário informa a nova senha; o sistema valida, grava e limpa a pendência (RF21).
- **FE 2a. Limite de tentativas atingido:** o sistema bloqueia novas tentativas por um tempo e mostra mensagem genérica.
- **FE 3a. E-mail ou senha errados, ou usuário inativo:** o sistema mostra a mesma mensagem genérica e conta a tentativa.

### UC02, Gerenciar usuários (trabalho futuro)

| Campo | Descrição |
|---|---|
| **Ator** | Administrador |
| **Descrição** | O Administrador cria, edita e desativa usuários e escolhe o perfil de cada um. **Fora do MVP:** especificação resumida. |
| **Relacionamentos** | Nenhum |
| **Pré-condição** | Usuário autenticado como Administrador. |
| **Pós-condição** | Usuário criado, alterado ou desativado, com auditoria. |
| **RN** | RN14, RN15 |
| **RF** | RF02 |

**Fluxo principal**

1. O Administrador abre a lista de usuários.
2. Cria ou edita um usuário (nome, e-mail, perfil) ou desativa um existente.
3. O sistema valida o e-mail único e grava.
4. O sistema registra a ação na auditoria (RN15).

**Fluxos alternativos (FA) e de exceção (FE)**

- **FE 3a. E-mail já usado:** o sistema recusa e informa o motivo.
- **FE 2a. Desativar o único Administrador:** o sistema recusa (proposta).

### UC03, Gerenciar segmentos

| Campo | Descrição |
|---|---|
| **Ator** | Administrador |
| **Descrição** | O Administrador cadastra, edita e remove os segmentos (VLANs) monitorados. |
| **Relacionamentos** | Nenhum |
| **Pré-condição** | Usuário autenticado como Administrador. |
| **Pós-condição** | Segmento criado, alterado ou removido, com auditoria. |
| **RN** | RN03, RN15, RN16 |
| **RF** | RF03 |

**Fluxo principal**

1. O Administrador abre a tela de segmentos (TL09) e escolhe "Novo segmento".
2. Informa nome, VLAN ID, subrede, gateway e faixa de IPs reservada.
3. O sistema mostra o aviso de manter a faixa fora do DHCP (RN03).
4. O sistema valida: VLAN única, faixa dentro da subrede e sem o gateway (RN03).
5. O sistema grava o segmento e registra a auditoria (RN15).

**Fluxos alternativos (FA) e de exceção (FE)**

- **FA 1a. Editar:** o Administrador altera um segmento; valem as mesmas validações do passo 4.
- **FA 1b. Remover:** o sistema confere se há instâncias ativas no segmento; se não há, remove e registra a auditoria.
- **FE 1b.1. Segmento com instâncias ativas:** o sistema bloqueia a remoção e lista as instâncias (RN16).
- **FE 4a. Dados inválidos:** o sistema recusa e mostra o motivo de cada campo.

### UC04, Gerar token de enrollment

| Campo | Descrição |
|---|---|
| **Ator** | Administrador |
| **Descrição** | O Administrador gera o comando de instalação de um novo sensor. |
| **Relacionamentos** | Precede o UC05 |
| **Pré-condição** | Usuário autenticado como Administrador. |
| **Pós-condição** | Token gravado só como hash, com validade; comando exibido uma única vez. |
| **RN** | RN04, RN15, RN17 |
| **RF** | RF04 |

**Fluxo principal**

1. O Administrador abre a tela de sensores (TL06) e escolhe "Adicionar sensor".
2. O sistema gera um token aleatório e grava o hash com validade de 24 h (RN04).
3. O sistema mostra uma única vez o comando de instalação, com o token, o endereço do manager e a impressão digital do certificado (RF04, RNF02), e o aviso de que o host deve ser dedicado ao Mellyx (RN17).
4. O sistema registra a ação na auditoria (RN15).
5. O Administrador copia o comando e o executa no sensor, o que inicia o UC05.

**Fluxos alternativos (FA) e de exceção (FE)**

- **FA 3a. O Administrador fecha a tela sem copiar:** o token não pode ser exibido de novo; é preciso gerar outro.
- **FE 5a. O token expira antes do uso:** o UC05 recusa o registro (RN04); é preciso gerar outro.

### UC06, Revogar sensor

| Campo | Descrição |
|---|---|
| **Ator** | Administrador |
| **Descrição** | O Administrador desliga de vez um sensor do Mellyx. |
| **Relacionamentos** | Leva ao FE 2a do UC10 e do UC11 no agente |
| **Pré-condição** | Sensor cadastrado e não revogado; usuário autenticado como Administrador. |
| **Pós-condição** | Sensor REVOGADO, credencial invalidada, instâncias REMOVIDA, eventos mantidos. |
| **RN** | RN08, RN15, RN21 |
| **RF** | RF07 |

**Fluxo principal**

1. O Administrador escolhe "Revogar" no sensor (TL06).
2. O sistema pede confirmação e explica que a revogação é irreversível (RN08).
3. O Administrador confirma.
4. O sistema invalida a credencial, marca o sensor como REVOGADO, marca as instâncias como REMOVIDA e registra a auditoria (RN08, RN15).
5. Na próxima requisição do agente, o manager recusa; o agente remove as iscas locais e encerra (RN21).

**Fluxos alternativos (FA) e de exceção (FE)**

- **FA 3a. O Administrador cancela:** nada muda.
- **FE 5a. Sensor desligado ou sem rede:** as iscas só são removidas quando o sensor voltar e tentar falar com o manager (modelo de ameaças, AM17).

### UC07, Consultar perfis de honeypot

| Campo | Descrição |
|---|---|
| **Ator** | Administrador, Analista |
| **Descrição** | O usuário consulta o catálogo fixo de iscas. |
| **Relacionamentos** | Incluído pelo UC08 (include) |
| **Pré-condição** | Usuário autenticado. |
| **Pós-condição** | Nenhuma mudança. |
| **RN** | n/a |
| **RF** | RF09 |

**Fluxo principal**

1. O usuário abre o catálogo de perfis (no assistente de implantação, TL08).
2. O sistema lista os perfis com motor, serviços e portas (RF09).
3. O usuário vê os detalhes de um perfil.

**Fluxos alternativos (FA) e de exceção (FE)**

- **FA 1a. Catálogo sem edição:** no MVP o catálogo é fixo e versionado no repositório; não há tela de edição (CRUD de perfis é trabalho futuro).

### UC09, Remover honeypot

| Campo | Descrição |
|---|---|
| **Ator** | Administrador |
| **Descrição** | O Administrador tira uma isca do ar. |
| **Relacionamentos** | Leva ao UC10 |
| **Pré-condição** | Instância não removida; usuário autenticado como Administrador. |
| **Pós-condição** | Estado desejado REMOVIDA; o agente remove a isca no próximo ciclo. |
| **RN** | RN15 |
| **RF** | RF12 |

**Fluxo principal**

1. O Administrador escolhe "Remover" na isca (TL07).
2. O sistema pede confirmação.
3. O sistema grava o estado desejado REMOVIDA e registra a auditoria (RN15).
4. No próximo ciclo (UC10), o agente para e remove o container e relata REMOVIDA.
5. O IP volta a ficar livre na faixa do segmento.

**Fluxos alternativos (FA) e de exceção (FE)**

- **FA 2a. O Administrador cancela:** nada muda.
- **FE 4a. Falha ao remover:** o agente relata FALHA com a mensagem de erro; a isca aparece em destaque na lista.

### UC10, Sincronizar estado desejado

| Campo | Descrição |
|---|---|
| **Ator** | Agente |
| **Descrição** | O agente compara o que deve existir com o que existe no sensor e corrige a diferença (reconciliação). |
| **Relacionamentos** | Inclui o relato do estado atual |
| **Pré-condição** | Sensor registrado e não revogado. |
| **Pós-condição** | Estado atual igual ao desejado, ou FALHA relatada com o motivo. |
| **RN** | RN06, RN08, RN21, RN23 |
| **RF** | RF11 |

**Fluxo principal**

1. A cada 30 s, o agente pede ao manager o estado desejado, autenticado com a credencial do sensor.
2. O manager devolve a lista de instâncias desejadas.
3. O agente lista os containers que ele mesmo criou (rótulo `mellyx.gerenciado`).
4. O agente calcula a diferença entre o desejado e o atual.
5. Para cada instância que falta, o agente confere a lista permitida (imagem fixada por digest, sem privilégio, sem rede do host, RN23), cria a rede macvlan se preciso, numa interface compatível (RN06), e cria e inicia o container.
6. Para cada instância que sobra, o agente para e remove o container.
7. O agente relata o estado atual de cada instância, e o manager o grava.

**Fluxos alternativos (FA) e de exceção (FE)**

- **FE 1a. Manager indisponível:** o agente mantém o que já existe e tenta no próximo ciclo.
- **FE 2a. Credencial revogada:** o manager recusa; o agente remove todas as iscas que gerencia e encerra (RN08, RN21).
- **FE 5a. Pedido fora da lista permitida:** o agente recusa, registra e relata FALHA, mesmo que o pedido venha do manager (RN23).
- **FE 5b. Erro do Docker:** o agente relata FALHA com a mensagem.

### UC11, Enviar heartbeat

| Campo | Descrição |
|---|---|
| **Ator** | Agente |
| **Descrição** | O agente avisa periodicamente que o sensor está vivo. |
| **Relacionamentos** | O UC16 usa a falta de heartbeat para marcar OFFLINE |
| **Pré-condição** | Sensor registrado. |
| **Pós-condição** | Último heartbeat atualizado; sensor ONLINE. |
| **RN** | RN07 |
| **RF** | RF08 |

**Fluxo principal**

1. A cada 30 s, o agente envia o heartbeat com a versão, autenticado com a credencial do sensor.
2. O manager atualiza o último heartbeat e marca o sensor como ONLINE.

**Fluxos alternativos (FA) e de exceção (FE)**

- **FA 2a. Sensor estava OFFLINE:** volta a ONLINE automaticamente (RN07).
- **FE 2b. Credencial revogada:** o manager recusa; o agente remove as iscas e encerra (RN21).

### UC13, Consultar painel e eventos

| Campo | Descrição |
|---|---|
| **Ator** | Administrador, Analista |
| **Descrição** | O usuário acompanha os eventos e abre os detalhes de cada um. |
| **Relacionamentos** | Nenhum |
| **Pré-condição** | Usuário autenticado. |
| **Pós-condição** | Nenhuma mudança (ou auditoria, no FA 4a). |
| **RN** | RN14, RN19 |
| **RF** | RF16 |

**Fluxo principal**

1. O usuário abre o painel (TL03).
2. O sistema mostra as contagens por severidade, as origens mais ativas, os últimos eventos e o status dos sensores.
3. O usuário abre a lista de eventos (TL04) e filtra por período, origem, segmento, classificação e severidade (RF16).
4. O usuário abre um evento (TL05) e vê os dados normalizados, a sessão e a credencial capturada mascarada (RN19).

**Fluxos alternativos (FA) e de exceção (FE)**

- **FA 4a. Ver a senha capturada:** só o Administrador pode pedir; o sistema mostra o valor e registra a auditoria (RN19).
- **FA 4b. Analista:** vê os mesmos dados, sem as ações de administração (RN14).

### UC14, Configurar regras de alerta

| Campo | Descrição |
|---|---|
| **Ator** | Administrador |
| **Descrição** | O Administrador define quando o Mellyx manda alerta e para onde. |
| **Relacionamentos** | Nenhum |
| **Pré-condição** | Usuário autenticado como Administrador. |
| **Pós-condição** | Regra gravada e auditada. |
| **RN** | RN12, RN15 |
| **RF** | RF17 |

**Fluxo principal**

1. O Administrador abre as regras de alerta (TL10) e escolhe "Nova regra".
2. Informa nome, classificação, severidade mínima, segmento (opcional) e URL do webhook.
3. O sistema valida os campos e a URL (HTTPS).
4. O sistema grava a regra e registra a auditoria (RN15).

**Fluxos alternativos (FA) e de exceção (FE)**

- **FA 1a. Editar ou desativar:** valem as mesmas validações.
- **FE 3a. URL inválida:** o sistema recusa e informa o motivo.
- **Observação:** a deduplicação de 5 min vale para todas as regras (RN12); a URL não aparece para o Analista.

### UC15, Consultar auditoria

| Campo | Descrição |
|---|---|
| **Ator** | Administrador |
| **Descrição** | O Administrador consulta o registro das ações. |
| **Relacionamentos** | Nenhum |
| **Pré-condição** | Usuário autenticado como Administrador. |
| **Pós-condição** | Nenhuma mudança. |
| **RN** | RN14, RN15 |
| **RF** | RF19 |

**Fluxo principal**

1. O Administrador abre a auditoria (TL11).
2. O sistema lista os registros (quando, ator, ação, entidade, IP) com filtros.
3. O Administrador consulta; não há opção de editar nem de apagar (RN15).

**Fluxos alternativos (FA) e de exceção (FE)**

- **FE 1a. Analista tenta acessar:** o sistema recusa (RN14).

### UC16, Enviar alertas pendentes

| Campo | Descrição |
|---|---|
| **Ator** | Agendador (ator secundário: Serviço de Webhook) |
| **Descrição** | Processo interno que marca sensores offline e envia os alertas pendentes, fora da requisição do agente. |
| **Relacionamentos** | Usa o resultado do UC12 e do UC11 |
| **Pré-condição** | Alertas PENDENTE ou sensores sem heartbeat. |
| **Pós-condição** | Alertas ENVIADO ou FALHA; sensores sem heartbeat marcados como OFFLINE. |
| **RN** | RN07, RN13, RN19, RN22 |
| **RF** | RF18, RF22 |

**Fluxo principal**

1. Periodicamente, o agendador marca como OFFLINE os sensores sem heartbeat há 3 intervalos e cria um alerta SENSOR_OFFLINE para cada um (RN07, RF22).
2. O agendador busca os alertas PENDENTE.
3. Para cada alerta, monta o corpo JSON (modelo de Adaptive Card), com a senha mascarada (RN19).
4. Envia ao webhook da regra (ou ao webhook padrão, no alerta de sensor offline).
5. Em caso de sucesso, marca o alerta como ENVIADO.

**Fluxos alternativos (FA) e de exceção (FE)**

- **FE 4a. Falha no envio:** o agendador soma uma tentativa e tenta de novo com espera crescente; depois de 3 tentativas, marca FALHA. O evento continua gravado (RN13).
