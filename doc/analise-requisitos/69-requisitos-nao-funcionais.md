# 3.3 Requisitos não funcionais

- **Issue:** [#69](https://github.com/zLuuuck/mellyx/issues/69)
- **Grupo:** F3 Análise e requisitos
- **Situação:** pronta, falta revisão

> Os números de seção citados no texto (por exemplo, §11.3 ou seção 9.1) vêm do nosso documento de especificação de origem, que não é publicado. O [índice da documentação](../README.md) mostra em qual arquivo está cada seção.

## O que é

As qualidades exigidas do Mellyx (RNF01 a RNF14), cada uma com a forma de verificação e a categoria do FURPS+.

## 8. Requisitos não funcionais (RNF)

| ID | Requisito | Como verifico |
|---|---|---|
| RNF01 | Aplicação web acessível por navegador moderno. | Teste manual em Firefox e Chrome |
| RNF02 | Toda comunicação agente > manager é **iniciada pelo agente** e cifrada com TLS 1.2 ou superior. O agente valida o certificado do manager pela impressão digital recebida no comando de instalação (nunca `curl -k`). | Captura de tráfego no lab; teste com certificado trocado |
| RNF03 | Apenas honeypots **emulados** (baixa ou média interação), sem sistema real exposto ao atacante (modo proxy do Cowrie proibido); containers das iscas sem privilégios, sem o socket do Docker e sem montar diretórios do host além do de logs. **Nenhuma capability** (`CapDrop: ALL`): a porta 22 usa o sysctl `net.ipv4.ip_unprivileged_port_start=0` no namespace do container, sem `NET_BIND_SERVICE` (B3, PoC de 20/11/2026). Logs: o Cowrie roda como usuário 999 com o grupo do agente, pasta `0770` com o agente como dono; outros usuários do sensor não leem nem alteram. | Revisão do `docker inspect` e da configuração dos perfis |
| RNF04 | Manager e honeypots empacotados em containers Docker; **agente como binário estático em Go**, executado como serviço do sistema no sensor, sem interpretador nem dependências (B6 e B9, seção 11.4). | `docker compose up` sobe o manager |
| RNF05 | Manager: backend em Python com Flask servido por Gunicorn; frontend em React + TypeScript com Vite. Agente: Go (B9). Justificativas na seção 12. | Código-fonte |
| RNF06 | Banco de dados relacional PostgreSQL, com esquema versionado por migrações (Alembic). | Migrações no repositório |
| RNF07 | Leveza: manager roda com 2 vCPU e 4 GB de RAM; cada instância de honeypot usa até 256 MB. Comparação com o requisito oficial do T-Pot (sensor 8 GB, hive 16 GB). **Medido na PoC de 20/11/2026:** 43 a 65 MiB por isca Cowrie; agente com 7,2 MB compilado. | `docker stats` no lab |
| RNF08 | Agnóstico ao fabricante do firewall (não depende de API de firewall). A agnosticidade é arquitetural; o lab com pfSense não a prova empiricamente. | Arquitetura |
| RNF09 | Segurança da aplicação: senhas com Argon2id, token e credencial do sensor armazenados como hash, controle de acesso por perfil, proteção contra CSRF e força bruta no login; checklist baseado no [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) nível 1. | Checklist ASVS preenchido |
| RNF10 | Desempenho: evento aparece no painel em até **10 s** após a interação e o alerta sai em até **30 s**. O agente envia eventos em lotes a cada 2 a 5 s, separado do ciclo de reconciliação de 30 s. **Medido na PoC de 20/11/2026:** 2,83 s da isca até a API (falta o trecho até o painel, I3). | Métrica medida no plano de testes, com relógios sincronizados por NTP |
| RNF11 | Resiliência: se o manager estiver indisponível, o agente guarda os eventos localmente (com teto de tamanho e política de descarte declarada) e reenvia depois, sem duplicar (RN20). | Teste derrubando o manager |
| RNF12 | Usabilidade: implantar um honeypot em até **5 passos na interface**, sem editar arquivos, após o comando único de instalação do agente. Pré-requisitos de rede (porta trunk, faixa fora do DHCP, regra de saída no firewall) ficam fora da contagem e são listados no manual. | Roteiro de teste e, se houver participantes, questionário SUS (Brooke, 1996) |
| RNF13 | Acessibilidade: contraste mínimo de 4,5:1 para texto; severidade nunca indicada só por cor; gráficos com rótulo ou tabela alternativa; animações desativadas quando o sistema pede movimento reduzido ([W3C, WCAG 2.2](https://www.w3.org/TR/WCAG22/)). | Verificador de contraste; teste com `prefers-reduced-motion` |
| RNF14 | Funcionamento sem internet no manager: fontes e bibliotecas do frontend empacotadas localmente (a VLAN de gerência pode não ter saída). | Teste com a VM de gerência sem rota para a internet |

**LGPD:** no Hemobridge ela aparece em RNF, RN, sequência e banco. No Mellyx, os eventos guardam IP de origem e usuários e senhas tentados, que podem ser de funcionários (RN19). Ação do D.2: um RNF de proteção desses dados (finalidade, minimização, acesso por perfil com auditoria, prazo de guarda) e a Lei 13.709/2018 na fundamentação.
