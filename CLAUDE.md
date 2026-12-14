# Instruções para o Claude Code

O Claude Code lê este arquivo sozinho ao abrir o repositório. As regras valem para qualquer assistente de IA e estão em um arquivo só:

@AGENTS.md

Resumo do que nunca muda: **nenhuma IA faz commit, push, PR ou merge**. A IA trabalha numa branch separada, sugere a mensagem de commit e o changelog, e um de nós (Lucas ou Caio) faz o resto à mão. O arquivo `.claude/settings.json` bloqueia esses comandos no Claude Code.
