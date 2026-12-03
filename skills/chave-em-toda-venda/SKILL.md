---
name: chave-em-toda-venda
description: "Use quando houver vendas sem origem, queda de rastreio, ou antes de tirar conclusão por canal ou UTM, para medir o ponto cego da atribuição."
---
# chave-em-toda-venda

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Fonte:** Claude Hopkins, *Scientific Advertising*, cap. 1 ("keyed advertising, by traced returns") e cap. 8 ("Never be guided in any way by ads which are untraced"); *My Life in Advertising*, cap. XIV ("We keyed every ad. by the coupon").
- Todo dia, antes de reportar vendas por canal.
- Quando a fatia sem origem subir ou um campo de origem ficar vazio.
- 1. Conte vendas e receita com e sem chave (UTM, sck, origem) por dia.
- 2. Compare a fatia sem chave com a média dos últimos 14 dias e marque quebras abruptas, que indicam bug e não comportamento.
