# Parte 10 de 17 — Skills 3/8 — pedaço 1/3

Pacote de exportação dos bots Grok Bot de Felipe Campos. Material de referência.



---

## ARQUIVO: skills/fanpage-avatar-video-production/KB_MODELAGEM.md

# KB DE MODELAGEM — Método Gustavo Roque. (metodologia proprietária · @eugroque)
> **O que é este documento:** a base de conhecimento completa que ensina a IA a DECUPAR vídeos de benchmark e MODELAR vídeos novos com qualidade impecável. Cobre: estrutura invisível, blocos de copy, hooks, ângulos, vilão, receitas, gatilhos, CTA, formatos visuais, persona, linguagem e compliance.
> **Como usar (nesta skill):** este documento é a inteligência das Etapas de Raio-X e Modelagem. Leia e siga à risca ao decupar benchmarks e modelar roteiros.
> **Origem:** metodologia proprietária validada em produção real (2 vídeos produzidos, 1º postado em 10/07/2026) + análise de 6 benchmarks virais transcritos + treinamento interno de criadores AI. Versão 1.0 · 2026-07-12.

---

## 1. O CONCEITO CENTRAL: ESTRUTURA INVISÍVEL

Um vídeo viral tem duas camadas:
- **Camada visível:** o tema, o nicho, os ingredientes, o personagem, o cenário ("chá de banana pra dormir").
- **Camada invisível:** o ESQUELETO — a sequência de mecanismos psicológicos que prende, convence e converte, independente do nicho ("comando físico → credencial → inimigo comum → demonstração caseira → pergunta de engajamento → recompensa condicionada ao follow").

**Modelar = trocar 100% da camada visível preservando 100% da camada invisível.** Por isso o benchmark pode ser de QUALQUER nicho: o que se copia é o esqueleto, nunca o tema. A decupagem existe pra extrair esse esqueleto com precisão; a modelagem existe pra revesti-lo com o tema/persona/produto do projeto.

Regra de ouro da extração: cada item do esqueleto deve ser escrito de forma ABSTRATA (sem nenhuma palavra do nicho original). Teste: se o item menciona "banana", "sono" ou "melatonina", ele está contaminado — reescreva ("demonstração com objeto banal de cozinha", "a solução mainstream vira o vilão").

---

## 2. O FORMATO-MÃE (DNA validado em 6 benchmarks virais + 2 produções próprias)

Estrutura narrativa invariável (com % típico do tempo total):

| # | Bloco | Takes | Duração | Função psicológica |
|---|---|---|---|---|
| 1 | **HOOK** | 1 | ~3-8s (5-10%) | Parar o scroll em ≤2s: comando físico impossível de ignorar + promessa/dor específica |
| 2 | **AUTORIDADE / HISTÓRIA** | 0-1 | ~5-8s (10-15%) | Credencial pessoal em 1 frase, sem enrolação ("35 years of practice") |
| 3 | **VILÃO** | 0-1 | ~5-8s (10-15%) | Inimigo comum: a solução mainstream que atrapalha; conspiração suave "não há lucro no simples" |
| 4 | **RECEITA / DEMO pt1** | 1-2 | ~8s cada (20-25%) | Passo a passo concreto, POV das mãos executando, ingredientes caseiros baratos |
| 5 | **GATILHO DE MEIO** | 1 | ~3-5s | Microengajamento no MEIO cronológico (~50%) que NÃO seja comentário: "save this video", "follow along". A ÚNICA CTA de comentário do vídeo é a keyword, no final |
| 6 | **RECEITA pt2 / PAYOFF** | 1-2 | ~8s cada (15-20%) | Continuação da demo + modo de uso + benefício com prazo ("by the third night...") |
| 7 | **STACK DE BENEFÍCIOS** | 0-1 | ~8s | Lista rítmica de 3-5 benefícios + camada mística/ancestral opcional |
| 8 | **CTA** | 1 | ~7-12s (15%) | Recompensa condicionada: "follow me AND comment [KEYWORD]" + justificativa da plataforma |

**Métricas de forma:** duração total LIVRE, segue a copy (nunca cortar beat para caber em tempo) · takes de ~5-10s (máx ~8s de fala por take) · 9:16 · alternância constante entre take FALADO (avatar pra câmera) e take POV/DEMO (mãos executando) · corte médio ~4-6s · voz calma da persona · legendas word-by-word entram só na edição · trilha ambiente na edição.

**Flexível vs. fixo:** os blocos 2, 3 e 7 podem ser omitidos ou fundidos (o hook pode carregar a dor + autoridade); os blocos 1, 4, 5, 6 e 8 são obrigatórios. A ORDEM nunca muda.

---

## 3. OS 6 BENCHMARKS DE REFERÊNCIA (transcrição literal EN — usar como few-shot)

**REF 1 — "Hydrogen Peroxide Feet" (comando + receita + stack):**
> "Pour hydrogen peroxide on your feet and you will literally thank me for the rest of your life. Pour a bottle of hydrogen peroxide into a foot bath. Add two tablespoons of baking soda and half a cup of white vinegar. Soak for 15 minutes. This combination fights nail fungus, eliminates bad odors, and reduces foot sweating. It also softens rough skin and helps remove calluses. Even thick, yellow, cracked nails will start growing healthy again. [...] Make sure to follow me first or I cannot reach you."

**REF 2 — "Lime on Cucumber" (vilão clássico + camada ancestral):**
> "Squeeze lime on cucumber and just watch what happens. Western doctors do not share this because there is no profit in something this simple. Chop up a few chunks of cucumber and drop them in your blender. Squeeze in half a lime and add a glass of water. Blend everything until smooth. In the ancient teachings, cucumber cools what is burning inside you. It clears heat from the liver, pulls excess fluid from your tissues, becomes the inflammation your body has been carrying silently for years. The lime cuts through the stagnation and moves what your body has been holding onto..."

**REF 5 — "Ice Cube Liver One" (mecanismo místico + vilão financeiro + CTA DM):**
> "Put an ice cube on the top of your foot, right on the knuckle of your big toe. Hold it there for three seconds. This point is called Liver One, the first point of the body's most vital meridian. It runs directly from the sole of your foot all the way to your head. The cold disrupts the pain signals and gets rid of lower back pain almost instantly. No pills, no medicine, just a simple ice cube from the freezer. Your doctor will give you painkillers, but will never teach you this because a healed patient is a lost customer. [Comment] recipe and I will send you more straight to your messages."

**REF 6 — "Parasites Through Feet" (hook-pergunta + benefício com prazo). ⚠️ Transcrição literal de um benchmark de terceiro: o "comment yes" do final dele NÃO deve ser modelado — ver §4.6.**
> "Did you know you can clear parasites out of your body right through the pores of your feet? Save this video. Fill a bucket with warm water, then add one handful of coarse sea salt, two tablespoons of baking soda, and a few slices of fresh lemon. Soak your feet for 20 minutes. The warm water opens the pores, the salt pulls out sweat and buildup, and the lemon breaks down the odor trapped deep in the skin. By the third night, your feet smell cleaner, your body feels lighter, and you sleep deeper than before. [It's] just one of hundreds of old remedies most folks have forgotten. Comment yes if you..."

Padrões visuais dos benchmarks: persona fixa de autoridade (monge em templo / anciã tradicional / Dr. grisalho de camisa azul em consultório com bandeira US) · alternância take falado ↔ POV demo · legendas em chips amarelos/brancos adicionadas na edição · inserts ocasionais de diagrama médico simples.

---

## 4. BLOCO A BLOCO — REGRAS E FÓRMULAS

### 4.1 HOOK (o take mais importante do vídeo)
- Precisa ser identificável em ≤2 segundos, ASSISTIDO SEM SOM inclusive (a cena tem que parar o scroll sozinha).
- Dispara UMA emoção primária no avatar-alvo: curiosidade, esperança ou medo.
- Fórmulas validadas (com exemplos):
  1. **Comando físico + promessa:** "Pour hydrogen peroxide on your feet and you will thank me for the rest of your life."
  2. **Comando físico + curiosidade aberta:** "Squeeze lime on cucumber and just watch what happens."
  3. **Instrução hiperespecífica** (o detalhe vende): "Put an ice cube on the top of your foot, right on the knuckle of your big toe. Hold it there for three seconds."
  4. **Pergunta-choque + save:** "Did you know you can clear parasites out of your body right through the pores of your feet? Save this video."
  5. **Chamada ao sintoma + filtro:** "Stop scrolling if your feet feel like pins and needles by the end of the day — this five-minute soak is for you." (filtra o público certo E prende)
  6. **Dor com detalhe de tempo:** "...if you wake up at 3am every single night" (a hora exata torna real)
- **Regra do hook encenado:** o hook falado acontece DENTRO da cena mais bizarra/visual do vídeo (o Dr. despejando sal na bacia com os pés crostudos do paciente ENQUANTO fala). Bizarrice visual controlada = retenção; o teto da "escala de bizarrice" é decisão do dono por projeto.
- Avatar-alvo específico mas não hiper-nicho ("mulheres americanas 40-50 em menopausa" ✔; "canhotas de Ohio com..." ✘).

### 4.2 AUTORIDADE / HISTÓRIA
- Credencial em UMA frase, pessoal, sem título formal inventado: "In my 35 years of practice..." / "I'm Dr. Mike Harlan. Thirty years fixing broken sleep."
- Variante história: memória afetiva que humaniza ("My grandmother used this before modern medicine gave it a fancy name").
- NUNCA alegar licença/CRM/board específico (compliance §10).

### 4.3 VILÃO (inimigo comum)
- O vilão NUNCA é uma pessoa; é o sistema/solução mainstream: médicos sem tempo, big pharma, o remédio que trata sintoma.
- Terreno seguro obrigatório: **"não há lucro em algo tão simples"** — nunca acusação médica direta, nunca "remédio X mata".
- Fórmulas:
  1. "Your doctor won't tell you this. Not because they're bad people — there's just no profit in something this simple."
  2. "Western doctors do not share this because there is no profit in something this simple."
  3. "A healed patient is a lost customer."
  4. "Big pharma can't patent warm water and salt. That's exactly why you've never seen an ad for it."
  5. Vilão-produto: "Melatonin pills wreck the cycle your brain builds on its own." (a solução mainstream CAUSA o problema)

### 4.4 RECEITA / DEMO
- Passo a passo CONCRETO com quantidades ("half a cup", "two tablespoons", "five minutes") — especificidade = credibilidade.
- Ingredientes caseiros, baratos, que a pessoa JÁ TEM ou compra em qualquer mercado (replicável = salvamentos e shares).
- Visual: POV das mãos executando (take mudo; narração em off entra na edição).
- Sempre incluir o "porquê" mecânico simples: "That movement pulls fresh blood flow right where your nerves need it."
- Ponte sutil com o produto SEM citar o produto: usar um ingrediente que também está na fórmula ("Turmeric is the same golden root I take every single day" — planta a semente pra DM).

### 4.5 STACK DE BENEFÍCIOS + CAMADA MÍSTICA/ANCESTRAL
- Lista rítmica de 3-5 benefícios em sequência: "fights nail fungus, eliminates bad odors, and reduces foot sweating."
- Benefício com PRAZO aumenta crença: "By the third night, your feet smell cleaner, your body feels lighter, and you sleep deeper."
- Camada mística opcional (dose baixa): "In the ancient teachings..." / "one of hundreds of old remedies most folks have forgotten" / nome técnico-místico ("This point is called Liver One, the first point of the body's most vital meridian").

### 4.6 ENGAJAMENTO — UMA ÚNICA CTA DE COMENTÁRIO POR VÍDEO

**REGRA DURA (revisão de 01/10/2026): o gatilho "comment YES" está PROIBIDO.**

Motivo operacional, não estético: quando o espectador comenta uma palavra genérica, ele dispara **outra automação** (ou nenhuma) e sai do roteamento do funil. A automação de DM é disparada por palavra. Duas palavras de comentário no mesmo vídeo = lead perdido no meio do caminho.

1. **Meio do vídeo (~50%) — microengajamento que NÃO é comentário.** Pode: "save this video", "follow along", "keep watching". Não pode: qualquer pedido de comentar.
2. **CTA final — a keyword, e só ela** (ver 4.7). É o único comentário pedido no vídeo inteiro.
- Overlay de texto na edição reforça **apenas** a keyword, no CTA.

### 4.7 CTA FINAL (recompensa condicionada)
- Estrutura: [recompensa clara e específica] + [follow + comment KEYWORD] + [justificativa da plataforma].
- "I put my full evening routine in one simple guide. Follow me and comment RELIEF and I'll send it straight to you — Instagram won't let me send it if you don't follow me first."
- A justificativa "a plataforma não deixa" transforma o follow de pedido em NECESSIDADE TÉCNICA (e é operacionalmente verdadeira: com follow a DM cai no General, não no Requests que o público 50+ nunca abre).
- **O beat de CTA SEMPRE nasce em 4 versões de plataforma** (nunca citar a plataforma errada num repost):
  | Versão | Frase da plataforma |
  |---|---|
  | INSTAGRAM | "...Instagram won't let me send it if you don't follow me first." |
  | TIKTOK | "...TikTok only lets me send it if you follow me first." |
  | FACEBOOK | "Follow the page and comment [KEYWORD] — Facebook only lets me send it to my followers." |
  | UNIVERSAL | "...follow me and comment [KEYWORD] and I'll send it straight to you." (neutra — YouTube/Threads/reposts) |
- CTA por objetivo do vídeo: vídeo CURTO/growth → keyword + DM (ManyChat). Vídeo LONGO/monetização → plug direto do produto (overlay/produto na mão) + link. Mix dos dois tipos de vídeo = maior receita do canal.
- Bloco de escassez opcional antes do CTA: "we're a small batch operation — when a batch sells out it takes weeks to restock."
- **Ângulo duplo:** o vídeo ataca o benefício A; a DM/recompensa ataca o benefício B → um vídeo vende por dois ângulos.

---

## 5. FORMATOS VISUAIS E TIPOS DE TAKE

### 5.1 Tipos de take (a unidade de produção)
| Tipo | O que é | Áudio |
|---|---|---|
| `AVATAR_FALANDO` | Persona fala pra câmera (desk, em pé no pôster, closeup confidencial, NA cena do procedimento) | Embutido (lip-sync) |
| `POV_DEMO` | Mãos/corpo executando a receita em 1ª pessoa | MUDO — narração em off na edição |
| `WHITEBOARD` | Persona desenha 2-3 traços num quadro pra explicar o "porquê" (usar em 1 a cada 3-4 vídeos) | Embutido |
| `PRODUTO_NA_MAO` | Persona segura o produto (inpainting com fotos reais; pedir sombras dos dedos + reflexo da luz da cena) | Embutido |
| `OVERLAY_CTA` | Asset estático (pop-up do produto, before/after, estudo) exportado como PNG pra edição | — |

### 5.2 Formatos de vídeo identificáveis na decupagem
- **Avatar falando ↔ POV intercalado** (o formato-mãe; alterna a cada ~2 blocos)
- **Talking head contínuo** (1-4 min sem cortes, estilo influencer real — modo de geração contínuo)
- **Whiteboard explainer** (persona + quadro, desenhos entram por bloco)
- **POV-only / faceless** (só mãos e receita, narração em off)
- **Narrador AI + slideshow/b-roll** (sem avatar)
- Ao decupar, identificar TAMBÉM: aspect ratio, duração total, ritmo de cortes (nº de cortes, corte médio em s), som (voz + ambiente? música?), inserts (diagramas, flashes de b-roll como pattern interrupt de 0,5-1s).
- **DECUPAGEM VISUAL (obrigatória — modelar o visual, não só a copy):** a modelagem replica também a ideia visual do benchmark. Extrair e registrar:
  - **Headline (texto em tela):** fonte, peso, COR, caixa/fundo/contorno, posição na tela, caixa alta ou não, quando entra e quanto dura.
  - **Legenda:** mesmos parâmetros (fonte, peso, cor, fundo, contorno, posição, tamanho relativo).
  - **Cenários e objetos:** quais ambientes aparecem, quais props, qual o enquadramento de cada cena.
  - **Ritmo de troca de cena:** de quantos em quantos segundos o ambiente muda.
  - Esses parâmetros viram requisito dos frames (Etapa 4) e da edição (Etapa 5). O estilo padrão de headline/legenda só vale quando o benchmark não tiver um próprio.

### 5.3 Regras visuais de produção (anti-IA)
- **Anti-perfeição:** cenas casuais estilo iPhone (grain, DOF, enquadramento levemente imperfeito) performam MELHOR que visual editorial "perfeito demais".
- **9:16 com respiro inferior** (espaço pra legendas e UI do IG/TikTok).
- **NENHUM take sai com texto/legenda queimada** — legendas word-by-word, overlays e cortes são da edição externa.
- **Motion prompt obrigatório em todo take de avatar:** "uses natural hand gestures while speaking, moves hands naturally along with the script, warm steady eye contact, occasional slight head nods" (sem isso o avatar fica parado/robótico).
- Zero menção/aparição do produto nos takes do vídeo de growth (produto só na DM/bio/overlay de vídeos longos).
- Pattern interrupt sem quebrar identidade: variar LEVEMENTE cenário/ângulo entre vídeos; flashes de b-roll bizarro (agulhas elétricas, pés em chamas) de 0,5-1s dentro de takes falados.
- **Área segura das plataformas:** legenda, headline, cards e o rosto do avatar NUNCA embaixo da interface do app — faixa de cima, faixa de baixo (legenda e perfil) e coluna de ícones da direita. Vale para Instagram, Facebook, TikTok, Shorts, Pinterest e Snapchat.
- **Nada tapando rosto ou boca:** nem card nem headline. Card só em take WIDE. A headline é GRANDE; se o rosto está no alto do quadro, ela vai no meio ou embaixo (entre o queixo e a legenda). Encolher a headline para caber acima da cabeça está errado.
- **Enquadramento x lip sync:** avatar distante, de corpo inteiro, estraga o lip sync do gerador. Enquadrar no máximo da cintura para cima, rosto grande.
- **Contraste é inegociável:** texto claro sem caixa sempre com contorno preto + sombra. Nunca branco sobre fundo claro. Mesmo modelando o benchmark, se a cor não contrastar com o fundo daquele take, mudar cor, posição ou fundo. Legenda ilegível é erro, não estilo.
- **Mesma roupa em todas as cenas** do mesmo vídeo.
- **Sem troca de cenário no meio de um take:** o gerador às vezes muda de ambiente no meio da frase. É erro de geração: detectar e refazer. Troca de ambiente só entre takes.
- **Só palmas abertas nos gestos.** Dedo levantado já foi lido como gesto obsceno.
- **Sem caixa de UI gerada pelo vídeo:** o gerador às vezes inventa uma caixa de "Comment" na tela. Reprovar e refazer — os overlays são todos da edição.
- **Cortes limpos no início e no fim de cada take**, sem a sobra e sem o fantasma/dissolve que o gerador deixa no final.

---

## 6. PERSONA (Character Method — o multiplicador do formato)

- **Página de personagem fixo esmaga theme page:** mesmo rosto, mesma voz, mesma vibe em TODOS os vídeos; cenário/roupa variam de leve.