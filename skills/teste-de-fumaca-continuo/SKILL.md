---
name: teste-de-fumaca-continuo
description: "Use quando montar ou rodar a checagem periódica das rotas críticas da <SUA_EMPRESA>, ou depois de qualquer deploy: testa webhook, login e páginas que vendem e avisa em minutos."
---
# teste-de-fumaca-continuo

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Objetivo: ninguém mais descobre um webhook quebrado 15h depois.
- 1. Webhook <PLATAFORMA_DE_PAGAMENTO>: chegou evento nos últimos 60 min em horário comercial? Se não, compare com o mesmo horário da semana anterior.
- 2. Login da área de membros com a conta de teste do bot.
- 3. Rotas que recebem verba hoje (checar no anúncio ativo): status 200 e botão de compra presente.
- 4. Checkout abre.
