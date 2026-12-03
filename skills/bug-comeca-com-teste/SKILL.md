---
name: bug-comeca-com-teste
description: "Use quando for corrigir um bug, abrir um PR ou mexer em rota crítica (webhook <PLATAFORMA_DE_PAGAMENTO>, login, área de membros): escreve primeiro o teste que falha, entrega pequeno e com plano de volta."
---
# bug-comeca-com-teste

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Princípio: errar cedo e barato. Todo bug vira um teste que falha antes da correção. Entrega pequena, integrada sempre, fácil de desfazer.
- 1. Reproduza o bug num teste automatizado. Ele precisa falhar antes do fix.
- 2. Corrija com a menor mudança possível. Nada de refatoração junto.
- 3. Rode a suíte inteira e o teste de fumaça das rotas críticas.
- 4. Abra o PR com 4 linhas: o que quebrou, o teste que prova, o que mudou, como desfazer.
