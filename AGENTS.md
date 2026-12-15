# Regras para assistentes de IA neste repositório

Este arquivo vale para qualquer assistente de IA que trabalhe no Mellyx (Claude Code, Codex, Copilot, Cursor, Gemini ou outro). Nós, Lucas e Caio, somos os autores do projeto e escrevemos estas regras. A versão completa, para pessoas, está em [`doc/politica-uso-ia.md`](doc/politica-uso-ia.md).

## 1. Nenhuma IA faz commit

**A IA nunca executa `git commit`, nem de forma indireta.** Isso inclui qualquer comando que crie ou reescreva commits: `git commit`, `git merge`, `git rebase`, `git cherry-pick`, `git revert`, `git am` e `git tag`.

**A IA também nunca executa:**

* `git push`, em qualquer branch;
* `gh pr create`, `gh pr merge` ou qualquer comando que crie, aprove ou faça merge de um pull request (PR);
* comandos que alterem issues, milestones, releases ou configurações do repositório no GitHub.

Quem faz commit, push e PR somos nós, à mão.

## 2. Nada vai direto para a `main`

* Todo trabalho acontece numa branch separada, uma por issue, no formato `tipo/numero-assunto` (por exemplo, `feat/91-token-enrollment`).
* A `main` só recebe mudanças por PR, aberto por um de nós e revisado pelo outro.
* Se a IA perceber que a branch atual é a `main`, ela avisa e sugere criar a branch antes de qualquer mudança.

## 3. O que a IA pode fazer

* Escrever e alterar código, testes e documentação nos arquivos do projeto.
* **Sugerir a mensagem de commit**, no padrão Conventional Commits do arquivo [`.gitmessage`](.gitmessage), para que um de nós copie e faça o commit.
* Escrever o changelog e o texto do PR, para que um de nós revise e publique.
* Revisar código, explicar decisões e rodar comandos de leitura e de teste (`git status`, `git diff`, `git log`, testes, linters).

**A mensagem de commit sugerida não leva assinatura de IA** (como `Co-Authored-By` de um assistente), porque o commit é feito por uma pessoa. O uso de IA é declarado no campo "Uso de IA" do template de PR.

## 4. Como escrever neste projeto

* Textos em português do Brasil, claros para quem não conhece o repositório. Toda sigla é explicada na primeira vez ou aponta para a [legenda](doc/gh-project-planejamento/legenda-plan.md).
* Sem travessão, sem hífen como pontuação e sem o caractere de seta. Para indicar seta, use `-->` ou `>`.
* A arquitetura é **cliente e servidor**: o agente é o cliente e sempre inicia a conexão com o manager (o servidor). Não use o termo "phone-home".
* Comentários no código são simples e explicam o porquê.

## 5. Segredos

* Nunca mostre, copie ou envie para fora o conteúdo de arquivos `.env`, chaves, tokens ou credenciais.
* Nunca coloque segredo em código, teste, log ou documentação. Use o `.env.example` como modelo.
