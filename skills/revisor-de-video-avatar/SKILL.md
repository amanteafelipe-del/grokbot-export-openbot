---
name: revisor-de-video-avatar
description: >-
  Revisão automática e obrigatória de vídeos de avatar, sem esperar pedido:
  Revisão 1 logo que os takes saem do Flow (cada take) e Revisão 2 logo que o
  vídeo é montado (silêncios, cortes, palavras cortadas, coerência da mensagem).
  Também vale para b-rolls e variações.
---
# Revisor de vídeo de avatar

Funciona como um revisor independente dentro da produção. Roda SOZINHO, sem o dono pedir, em dois pontos fixos:
- **Revisão 1:** assim que os takes do Flow (ou de outro gerador) são baixados, antes de editar.
- **Revisão 2:** assim que o vídeo é montado e exportado, antes de mandar ao dono para aprovação. Rode de novo depois de qualquer reedição.

Nada vai para o dono antes de passar pela Revisão 2. Seja cético: o objetivo é achar problema, não aprovar.

## Ferramentas
- Transcrição palavra a palavra com timestamps (Whisper) de cada take e do final.
- Folhas de contato (frames a cada ~0,5 s) e, quando houver dúvida visual, um subagente de análise de vídeo (videoReview) com perguntas específicas.
- Detecção de silêncio (ffmpeg silencedetect, -35 dB, 0,3 s) e medição de loudness.
- A copy aprovada (fonte da verdade) e o storyboard.

## Revisão 1: cada take gerado
1. **Foi gerado corretamente?** Identidade, roupa e cenário iguais ao frame inicial. Nada de objeto aparecendo ou sumindo, mãos deformadas, troca de cena, texto ou UI queimados, ou música. A ação/demonstração mostra de fato o que a fala diz?
2. **Pronunciou todas as frases?** Compare a transcrição com a linha aprovada, palavra por palavra. Procure palavra faltando, trocada, inventada ou cortada no fim do clipe. Confira a pronúncia de keyword, nomes e siglas (por exemplo, a keyword dita como palavra inteira, não soletrada).
3. **Tem repetição?** Palavras ou trechos repetidos, gaguejos, falas extras antes ou depois.
4. **Corrige na edição ou precisa refazer?** Para cada defeito, decida:
   - **Edição resolve:** repetição, gaguejo, silêncio, respiração, rabo, mão feia (corte, zoom ou crop), objeto glitch (corte ou b-roll por cima), demonstração fraca (b-roll).
   - **Precisa refazer:** palavra faltando, errada ou ininteligível sem outro take aproveitável, troca de identidade ou roupa, texto queimado, música, cena trocada.
   Antes de refazer, procure o trecho em outros takes ou gerações antigas. Refaça só o mínimo e informe o custo em créditos.

Saída: tabela por take com OK, CORRIGIR NA EDIÇÃO (como) ou REFAZER (por quê), salva em `revisao-1.md` na pasta do projeto. Siga direto para a correção ou edição. Só pare para o dono quando for gastar créditos de Flow fora do previsto ou quando houver escolha criativa real.

## Revisão 2: vídeo montado
1. **Ainda tem muito silêncio?** Liste toda pausa acima de 0,3 s fora de respiro natural de frase e toda respiração audível.
2. **Dá para cortar melhor?** Ritmo arrastado, cauda de take, gesto parado, emendas com pulo de áudio ou volume, jump cut estranho.
3. **Alguma palavra ou frase foi cortada?** Compare a transcrição do final com a copy aprovada inteira, na ordem. Procure sílabas comidas na emenda, frase faltando, repetição que sobrou ou fala de um take vazando em outro.
4. **A mensagem está coerente depois de juntar?** Leia o roteiro como o espectador o ouve, em sequência. Cada frase puxa a próxima? Falta contexto em alguma emenda? A imagem acompanha a fala (demonstração, analogia, b-roll)? Gancho, problema, mecanismo, benefício e CTA estão claros? Algum trecho confunde ou pode ser lido de outro jeito (por exemplo, um b-roll que parece outra coisa)?
5. **O que mais:**
   - legendas sincronizadas e iguais à fala, keyword destacada;
   - keyword idêntica na fala, na legenda, no balão e na legenda do post;
   - nada cobrindo rosto ou boca; área segura do Facebook respeitada;
   - glitches visuais (mãos, objetos, piscadas de corte);
   - loudness perto de -14 LUFS e true peak abaixo de -1 dB, sem música indevida;
   - duração e formato 1080x1920;
   - nitidez de zooms;
   - continuidade de roupa e cenário.

Saída: `revisao-2.md` com nota 0 a 10, lista de problemas por timestamp e a correção de cada um. Se a nota for menor que 8 ou houver qualquer palavra faltando ou incoerência, corrija e rode a Revisão 2 de novo antes de entregar. Ao entregar, inclua em 2 ou 3 linhas o que o revisor pegou e corrigiu, e qualquer ressalva que sobrou.
