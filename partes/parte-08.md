# Parte 08 de 17 — Skills 1/8 — pedaço 2/2

Pacote de exportação dos bots Grok Bot de Felipe Campos. Material de referência.

(continuação da seção anterior — Skills 1/8)

## ARQUIVO: skills/diagnostico-em-3-perguntas/SKILL.md

---
name: diagnostico-em-3-perguntas
description: "Use quando revisar ou propor o roteiro do closer de pré-venda: troca o diagnóstico longo por 3 perguntas que levam à oferta certa."
---
# diagnostico-em-3-perguntas

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Problema: <X%> das conversas param no diagnóstico (21 a <DATA>).
- 1. O que você quer criar? (app, sistema, automação)
- 2. O que te impede hoje? (tempo, não saber programar, dinheiro)
- 3. Para quando você quer isso no ar?
- Com as 3 respostas, o closer recomenda uma oferta e só uma.



---

## ARQUIVO: skills/display-de-prioridade/SKILL.md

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

