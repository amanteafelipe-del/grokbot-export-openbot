---
name: variacoes-de-video-por-edicao
description: >-
  Use quando o Felipe pedir variações, versões novas ou remixes de um vídeo de
  avatar já editado/aprovado SEM gerar novos takes no Flow e SEM mudar o texto:
  mesma fala e legenda, variando cor e b-rolls (tela cheia ou tela dividida).
---
# Variações do mesmo vídeo só pela edição

Objetivo: transformar 1 vídeo de avatar já editado e conferido em N vídeos novos (padrão: 3), sem gastar créditos do Flow e sem mudar copy, voz, legenda nem balão de CTA. A conferência de coerência e clareza da mensagem acontece numa fase anterior. Esta skill parte de um corte já conferido e usa as notas dessa conferência, se existirem, para escolher onde os b-rolls reforçam a fala.

## Regras fixas
- Mesma faixa de áudio, mesmas palavras, mesmo estilo e mesma cor de legenda e balão do corte aprovado.
- O que pode variar:
  - grade de cor (por exemplo quente/dourado, frio/teal, alto contraste);
  - b-rolls sobre a narração existente, em dois formatos:
    - **Tela cheia:** o b-roll cobre o quadro inteiro.
    - **Tela dividida:** o avatar continua numa metade (de cima ou de baixo) e o b-roll ocupa a outra. Varie qual metade fica com o avatar e misture tela cheia e dividida entre as versões;
  - opcionalmente: ordem ou escolha dos ganchos, espelhamento, zoom. Trocar a cor da roupa só como teste, porque é arriscado.
- Na tela dividida, o rosto e a boca do avatar ficam inteiros na metade dele, e a legenda não pode cobrir o rosto nem o assunto do b-roll. Se precisar, posicione a legenda na faixa entre as duas metades.
- Nunca cobrir o primeiro segundo do gancho nem o rosto no CTA. A tela dividida é aceitável no CTA só se o rosto continuar grande e visível.
- Não publicar sem o OK literal do dono no chat.

## Passos
1. **Plano de b-rolls:** 3 a 4 por versão, de 1,5 a 3 s, em trechos que reforcem a fala, diferentes entre as versões. Defina o formato de cada um (tela cheia, dividida com o avatar em cima ou dividida com o avatar embaixo). Para cada b-roll, escreva um prompt pronto (vertical 9:16, ou o enquadramento da metade quando for tela dividida, 4 s, realista, sem texto nem logos, ninguém olhando para a câmera, público-alvo da página) com insert_start, insert_end e o formato na linha do tempo final, mais um frame de referência quando houver. Salve em variantes/plano.md e variantes/broll-prompts.json.
2. **Gerar os b-rolls** com a geração de vídeo própria (GenerateVideo, 720p, 4 s), não com o Flow. Copie para variantes/broll/<id>.mp4.
3. **Conferir cada b-roll** por folha de contato. Mostra o que foi pedido? Mãos, rostos e objetos estão sem deformação? Algo pode ser lido de outro jeito (por exemplo, barriga inchada parecendo gravidez)? Descarte ou reposicione em vez de travar. Escolha a melhor janela (src_offset).
4. **Montagem:** parta da versão sem legenda do corte aprovado. Sobreponha os b-rolls só com a imagem, mantendo o áudio original: na tela cheia, escalados e cortados para 1080x1920; na tela dividida, avatar e b-roll recortados para 1080x960 cada um, empilhados na ordem definida. Aplique o grade de cor da versão e SÓ DEPOIS recoloque as mesmas legendas e o balão, para a cor deles não mudar. Loudnorm em -14 LUFS. Saída: <nome>-var{1,2,3}.mp4.
5. **Conferência final:**
   - duração igual à do original e loudness no alvo;
   - legenda e balão idênticos e por cima dos b-rolls;
   - ganchos e CTA intactos;
   - na tela dividida, rosto inteiro e legenda sem cobrir nada importante;
   - looks visivelmente diferentes entre as versões.
   Faça uma folha de contato por versão e escreva variantes/relatorio.md.
5b. **Revisão automática:** rode a Revisão 2 da skill `revisor-de-video-avatar` em cada versão (coerência com os b-rolls, nada cortado, legenda, glitches). Corrija o que ela apontar antes de entregar.
6. **Entrega:** mande os MP4s no chat com 1 linha por versão (cor, b-rolls e formatos) e diga o que foi descartado. Não publique.
7. **Agendamento (se o dono pedir):**
   - crie um card aprovado por variação na fila de postagem da página;
   - cada card leva a evidência do OK, a ordem por prioridade, a legenda no campo de nota e uma referência única por variação;
   - deixe a rotina diária de postagem publicar uma por dia.
