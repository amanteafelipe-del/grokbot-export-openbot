---
name: o-que-o-erro-diz
description: "Use ao achar um bug ou número errado no sistema, antes de escrever a correção: classifica o erro e propõe a trava que bloqueia a classe inteira."
---
# o-que-o-erro-diz

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Inspiração: "theory of errors" e development before the fact (Margaret Hamilton, "What the Errors Tell Us", IEEE Software 2018; slides ICSE 2018).
- Sempre que achar um bug ou um número errado, antes de escrever a correção.
- 1. Descreve o erro com fato: o que, desde quando (com fuso), qual query ou linha de código prova.
- 2. Classifica: **dados** (campo errado, coluna abandonada), **tempo** (ordem de eventos, cron, janela), **prioridade** (quem sobrescreve quem) ou **interface** (contrato entre módulos, tela x função, bot x tabela).
- 3. Pergunta "por que o sistema deixou isso entrar?" e acha a regra que faltou.
