# 3.4 Regras de negócio

- **Issue:** [#70](https://github.com/zLuuuck/mellyx/issues/70)
- **Grupo:** F3 Análise e requisitos
- **Situação:** parcial

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

As restrições que o sistema impõe (RN01 a RN23).

## 9. Regras de negócio (RN)

| ID | Regra |
|---|---|
| RN01 | **Toda interação com um honeypot é suspeita.** Não existe uso legítimo; nenhum evento é descartado como "normal". |
| RN02 | O IP de uma instância deve estar **dentro da faixa reservada do segmento** e não pode estar em uso por outra instância não removida. |
| RN03 | A faixa reservada deve estar **contida na subrede** do segmento e não pode incluir o gateway. Cabe ao administrador garantir que ela esteja fora do escopo DHCP (o sistema exibe esse aviso no cadastro). |
| RN04 | O token de enrollment é de **uso único**, expira em **24 h** (configurável), é exibido **uma única vez** e armazenado apenas como hash. |
| RN05 | Um sensor só pode receber instâncias em segmentos para os quais possui **interface associada**. |
| RN06 | O modo **MACVLAN** só é permitido em interfaces que o agente declarou como compatíveis (cabeadas). *(PORTMAP fica para trabalho futuro; sem MACVLAN, a interface não recebe instâncias no MVP.)* |
| RN07 | Sensor sem heartbeat por **3 intervalos consecutivos** (padrão: intervalo de 30 s, logo 90 s) passa a **OFFLINE** e gera alerta do tipo SENSOR_OFFLINE. Ao voltar, passa a ONLINE automaticamente. |
| RN08 | Sensor **revogado** tem a credencial invalidada imediatamente; suas requisições são rejeitadas; suas instâncias passam a REMOVIDA; os eventos históricos são mantidos. Revogação é irreversível (reinstalar exige novo token). Ver RN21. |
| RN09 | **Classificação:** SESSAO para metadados de sessão que não indicam intenção (negociação de chaves, parâmetros, encerramento). VARREDURA quando o evento é apenas conexão, handshake, troca de banner ou requisição sem credencial nem payload. EXPLORACAO quando há tentativa de autenticação, comando, download de arquivo ou requisição com payload. Mapeamento na tabela 9.1. |
| RN10 | **Severidade:** SESSAO = INFO (gravado, **nunca gera alerta**); VARREDURA = MÉDIA; EXPLORACAO = ALTA; comando executado ou download de arquivo = CRÍTICA. Login bem-sucedido é CRÍTICA **somente se** o perfil restringir as credenciais aceitas (ver nota da tabela 9.1). |
| RN11 | *(Adiada para trabalho futuro.)* Agregação de varredura: a mesma origem tocando 3 ou mais instâncias ou portas distintas em 60 s geraria um incidente agregado, sem apagar os eventos brutos (RN01). |
| RN12 | **Deduplicação de alertas:** mesma origem + mesma instância + mesma classificação em **5 min** gera um único alerta, com contador de ocorrências. Implementada no banco (restrição única), não em memória, para funcionar com vários workers. |
| RN13 | Envio de webhook com até **3 tentativas** e espera crescente; falha fica registrada no alerta. **O evento nunca é descartado** por falha de alerta. |
| RN14 | Somente o **Administrador** altera configurações. O **Analista** apenas consulta. |
| RN15 | Toda ação administrativa (criar, editar ou remover segmento, sensor, instância ou regra) e toda tentativa de enrollment inválida gera **registro de auditoria**, que não pode ser editado nem apagado pela interface. |
| RN16 | Um segmento com instâncias ativas **não pode ser removido**; primeiro é preciso remover as instâncias. |
| RN17 | O host que roda o agente deve ser **dedicado ao Mellyx** (pode ser o mesmo host do manager no modo all-in-one, mas não hospeda serviços de produção), porque o agente controla o Docker local. Premissa exibida no comando de instalação. |
| RN18 | Nas VLANs monitoradas, as subinterfaces do host **não recebem endereço IP**: servem apenas de `parent` para as redes macvlan. Os serviços do manager escutam somente no IP da VLAN de gerência, e o encaminhamento de pacotes (`ip_forward`) do host fica desligado. |
| RN19 | **Credencial capturada:** a senha tentada contra uma isca pode ser credencial real de um funcionário. Ela aparece mascarada na interface e no webhook; só o Administrador vê o valor, e a ação de exibir gera auditoria. |
| RN20 | **Idempotência:** cada evento tem uma chave única (hash de instância + linha bruta do log). O reenvio do mesmo evento após falha não cria duplicata; isso não é descarte (RN01), porque o evento já está gravado. |
| RN21 | **Revogação no sensor:** ao receber a rejeição por revogação, o agente para e remove localmente todas as instâncias que gerencia e encerra. Assim o estado REMOVIDA no banco corresponde à realidade. |
| RN22 | **Alertas fora da requisição:** a API só grava o alerta como PENDENTE; o envio e as retentativas são feitos pelo agendador. Um webhook lento não trava o recebimento de eventos. |
| RN23 | **Agente só executa o permitido:** o agente só cria containers de imagens da lista permitida, fixadas por digest, sem modo privilegiado, sem rede do host e sem montar diretórios do host. Qualquer pedido fora disso é recusado e registrado, **mesmo que venha do manager**. |
