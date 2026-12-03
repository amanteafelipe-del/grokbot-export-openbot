---
name: isso-nunca-vai-acontecer
description: "Use ao revisar webhooks, crons, automações ou regras de acesso, e sempre que alguém disser \"esse caso não existe\": testa os casos impossíveis e exige trava no código."
---
# isso-nunca-vai-acontecer

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Inspiração: caso P01 da Apollo 8 (Margaret Hamilton; Wired 2015). Uma nota na documentação não segurou o erro; faltou a trava no código.
- Ao revisar webhook de pagamento, cron, automação ou regra de acesso, e sempre que alguém disser "esse caso não existe".
- 1. Lista os "impossíveis" do fluxo: evento fora de ordem, evento duplicado, cron rodando duas vezes ou não rodando, plano ou produto de tipo novo, campo nulo, usuário com duas licenças.
- 2. Pra cada um, procura em produção (só leitura) se já aconteceu. Se aconteceu, vira bug.
- 3. Os que não aconteceram, testa em dev forçando o caso.
