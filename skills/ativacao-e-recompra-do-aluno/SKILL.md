---
name: ativacao-e-recompra-do-aluno
description: "Use na ronda de produto ou ao analisar reembolso: mede se o aluno começou o curso em 48h, por que pede reembolso e qual oferta faz sentido para quem terminou."
---
# ativacao-e-recompra-do-aluno

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Princípio (<BOT> Soares): cliente bem atendido compra de novo. Venda não acaba no pagamento.
- 1. % de compradores que viram a 1ª aula em 48h. Fonte: lesson_progress, só leitura.
- 2. Aulas com maior abandono.
- 1. Motivo agrupado por produto, por semana. Meta <SEU_PRODUTO> : até <X%>.
- 2. Hipótese do motivo com evidência (aula, prazo, expectativa).
