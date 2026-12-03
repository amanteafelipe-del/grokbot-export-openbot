---
name: display-de-prioridade
description: "Use ao revisar crons, filas, automações e alertas de saúde: garante que tudo que roda sozinho avisa quando falha, com prioridade e decisão <BOT>, e sabe recomeçar com segurança."
---
# display-de-prioridade

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Inspiração: priority displays, humano no circuito e restart "kill and recompute" a partir de um "safe place" (Margaret Hamilton; Computer History Museum; "What the Errors Tell Us").
- Ao revisar crons, filas, automações e caixas de saúde.
- 1. Pra cada automação: como ela avisa que falhou? Quem vê? Em quanto tempo?
- 2. Classifica o alarme: **crítico** (dinheiro ou acesso errado, interrompe o dono na hora), **alto** (entra no consolidado do dia), **baixo** (só no relatório).
- 3. O alarme traz a decisão de go/no-go, não só o sintoma (ex.: "nenhuma automação ouvindo a etiqueta X: criar automação ou desligar a caixa").
