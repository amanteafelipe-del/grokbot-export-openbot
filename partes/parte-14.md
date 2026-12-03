# Parte 14 de 17 — Skills 5/8

Pacote de exportação dos bots Grok Bot de Felipe Campos. Material de referência.



---

## ARQUIVO: skills/gancho-simbolo-3s/SKILL.md

---
name: gancho-simbolo-3s
description: "Use ao criar os 3 primeiros segundos de um reel vertical 9:16, quando o vídeo precisa prender a atenção no primeiro quadro com uma única imagem-símbolo animada."
---
# gancho-simbolo-3s

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Princípio:** reduzir a ideia central do vídeo a UM símbolo gráfico simples e fazer o próprio movimento desse símbolo contar a tensão do tema. A tela nunca começa vazia nem num logo parado. (Método documentado nas aberturas de Saul Bass; ver Fontes. Não atribuir citações a ele.)
- 1. **Escreva a ideia em uma frase** (máx. 12 palavras): qual é a tensão ou a promessa do vídeo?
- 2. **Ache o símbolo:** um objeto ou forma que represente a tensão sem ser literal demais (braço quebrado em ângulos para "<PESSOA_DO_TIME> desconjuntada", corpo recortado para "investigação", espiral para "obsessão"). Se precisar de mais de 1 frase pra explicar, troque.
- 3. **Simplifique até a silhueta:** forma chapada, sem gradiente nem textura, reconhecível em 160 px de largura. Recorte de papel ou silhueta funcionam.
- 4. **Paleta limitada:** no máximo 2 cores + fundo sólido, contraste alto.



---

## ARQUIVO: skills/gerente-meta-ads/SKILL.md

---
name: gerente-meta-ads
description: "Use ao decidir pausar, escalar ou avaliar anúncios Meta da <SUA_EMPRESA> (<PAÍS> ou <PAÍS>), no veredito diário e em qualquer conta de ROAS: é a régua oficial do <SEU_NOME>."
---
# gerente-meta-ads

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Empate em venda real: ROAS <ROAS_MINIMO> Margem de <X%>: <N>.
- Pausa por conjunto perto de <N> no clique de 7 dias (corrigido pela fração atual de vendas vistas; o <BOT> recalculou <N>, linha ~<N>).
- Gastar acima do planejado com ROAS bom está ótimo.
- Leia pelo clique de 7 dias, não pela UTM: a UTM enxerga menos venda.
- Conta <PAÍS> (<ID_CONTA_ANUNCIOS>): <BOT>, dono único.



---

## ARQUIVO: skills/ideia-visual-antes-do-layout/SKILL.md

---
name: ideia-visual-antes-do-layout
description: "Use antes de montar qualquer carrossel, estático ou capa: define em 1 frase a ideia visual da peça e confere se a beleza serve à mensagem."
---
# ideia-visual-antes-do-layout

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Princípio: beleza não é enfeite. Ela faz a peça funcionar e ser lembrada.
- 1. Escreva a ideia visual em 1 frase (o que a pessoa vê e entende em 1 segundo).
- 2. Escolha 1 elemento central. O resto apoia.
- 3. Tipografia conta a história: no máximo 2 fontes.
- 4. Pense em quem lê no celular: legível, contraste alto, margem certa.



---

## ARQUIVO: skills/isso-nunca-vai-acontecer/SKILL.md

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



---

## ARQUIVO: skills/lote-12-criativos-diversos/SKILL.md

---
name: lote-12-criativos-diversos
description: "Use quando montar um lote novo de criativos para a conta Meta <PAÍS> ou quando o ROAS cair por cansaço: monta 12 criativos que diferem em território, ângulo, formato, público e consciência, não só no gancho."
---
# lote-12-criativos-diversos

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Na era do Andromeda, quem segmenta é o criativo. Trocar só o gancho é, para a Meta, o mesmo anúncio.
- 1. 12 criativos. Cada um muda pelo menos 2 destes eixos: território (tema), ângulo, formato (vídeo, estático, carrossel), público sugerido, nível de consciência.
- 2. Reaproveite primeiro criativos antigos com ROAS acima de 2 na <PESSOA_DO_TIME> (régua da <PESSOA_DO_TIME>).
- 3. Cada criativo traz a promessa checada: nada além do que o curso tem (<SEU_PRODUTO> : <CONTEUDO_DO_PRODUTO>).
- 4. Estrutura de teste sugerida: 1 campanha, 1 conjunto aberto, 12 criativos. Escala de <X%> a cada 48h até o CPA teto. Isso é proposta: subir lote novo exige a palavra literal do <SEU_NOME>.



---

## ARQUIVO: skills/multidao-faminta-primeiro/SKILL.md

---
name: multidao-faminta-primeiro
description: "Use antes de escrever qualquer gancho, VSL ou anúncio, na hora de escolher PARA QUEM a peça fala: achar o grupo que já mostra fome do resultado, antes de escrever a copy."
---
# multidao-faminta-primeiro

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Princípio de resposta direta documentado por Gary Halbert nas *Boron Letters*, Cap. 6: a maior vantagem é ter um público que já quer o que você vende. Fonte: <URL>
- 1. Liste os grupos que JÁ mostram fome do resultado: perguntam, pagam, reclamam. Não vale "poderiam querer".
- 2. Para cada grupo, ache a prova dessa fome no material real (biblioteca de anúncios, comentários, LPs de concorrentes, conversas de pré-venda). Anúncio que roda há meses conta como prova.
- 3. Escolha 1 grupo e 1 desejo. Escreva o desejo com as palavras desse grupo, não com as suas.
- 4. Só depois escolha a cena do gancho, que precisa mostrar esse grupo sentindo essa fome.



---

## ARQUIVO: skills/o-que-o-erro-diz/SKILL.md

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



---

## ARQUIVO: skills/placar-8ps/SKILL.md

---
name: placar-8ps
description: "Use toda semana ou quando a receita de aquisição travar: dá nota de 0 a 10 em cada um dos 8Ps da <SUA_EMPRESA> e nomeia o P que é o gargalo."
---
# placar-8ps

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Os 8Ps formam um ciclo: Pesquisa, Planejamento, Produção, Publicação, Promoção, Propagação, Personalização, Precisão.
- 1. Pesquisa: temos as palavras de quem comprou nesta semana? (<BOT>, <BOT>)
- 2. Planejamento: há meta por canal e plano do mês?
- 3. Produção: peças entregues contra o plano (<BOT>, <BOT>).
- 4. Publicação: posts e LPs no ar no prazo, com ok do <SEU_NOME>.



---

## ARQUIVO: skills/plano-mensal-de-aquisicao/SKILL.md

---
name: plano-mensal-de-aquisicao
description: "Use no fim de cada mês para o mês seguinte: meta de receita por canal (<PAÍS>, <PAÍS>, orgânico, afiliado), verba, CAC máximo e calendário de picos de oferta."
---
# plano-mensal-de-aquisicao

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- 1. Parta da meta de <VALOR>M e da margem por produto do <BOT>.
- 2. Divida por canal com base nos últimos 30 dias. Canal sem dado entra como teste pequeno.
- 3. Para cada canal: receita alvo, verba, CAC máximo (margem do produto), dono.
- 4. Calendário: picos de oferta do mês, sem citar <SEU_LANÇAMENTO> Friday em nada público.
- 5. Entregue em 1 página para aprovação. Verba nova e anúncio novo só com a palavra do <SEU_NOME>.



---

## ARQUIVO: skills/ponte-de-crenca/SKILL.md

---
name: ponte-de-crenca
description: "Use em objeções, legendas longas, roteiros e respostas de vários blocos: monta uma cadeia de aceitações do que a pessoa já acredita até a oferta (gradualização de Eugene Schwartz)."
---
# ponte-de-crenca

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Em objeções ("é difícil", "não sei programar", "IA não obedece"), em legendas longas, roteiros de reel e respostas com mais de 3 blocos.
- 1. Anotar a crença atual da pessoa com as palavras dela.
- 2. Anotar a conclusão final que você quer que ela aceite.
- 3. Abrir com uma frase que ela aceita na hora, geralmente a própria crença validada.
- 4. Encadear de 2 a 4 passos, cada um aceitável a partir do anterior, com exemplo concreto do nicho dela.

