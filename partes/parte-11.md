# Parte 11 de 17 — Skills 3/8 — pedaço 2/3

Pacote de exportação dos bots Grok Bot de Felipe Campos. Material de referência.

(continuação da seção anterior — Skills 3/8)

- Conta montada como influencer real: nome próprio (nome de pessoa + especialidade, no formato "Nome Sobrenome | Área", nunca nome de página genérica tipo "Dicas de Saúde BR"), foto de perfil = foto nova do personagem (nunca frame de vídeo), bio congruente com disclaimers.
- **Criação analítica 80/20:** estudar por que um personagem viral funciona → manter 80% da fórmula, trocar 20% (monge mongol → monge grego; Dr. de consultório → Dr. de consultório de OUTRO nicho). Novidade = vantagem: o primeiro a rodar um estilo novo cresce mais fácil.
- **Personagem × público:** conhecer o avatar-alvo antes de criar o personagem (insight validado: pra dores femininas, homem atraente que "entende a dor" pode converter mais que mulher).
- **Congruência voz-rosto é QA bloqueante:** idade, energia e sotaque da voz têm que bater com o rosto (voz "elderly/gravelly" num rosto vital de 60 anos reprova).
- Léxico recorrente da persona tempera TODA copy modelada (ex.: "my friend", "listen closely", "in my 35 years of practice...", "now here's the part most folks miss"). A modelagem NUNCA entrega copy genérica: sempre na voz da persona do projeto.
- Entrega de voz: calma, ~135-145 wpm, ênfase dinâmica nas palavras-chave (nunca monotone), pausa de meio segundo antes de revelar "o segredo", final de frase descendo (quem conta um fato, não quem vende).

---

## 7. REGRAS DE LINGUAGEM DA COPY

- Beats de **máx ~1,5 linha (~8s de fala, ~20-25 palavras)** — limite dos motores de vídeo. Se o beat ficar curto, adicionar filler words naturais (o modelo distribui a fala pelo tempo do take).
- Inglês simples, conversacional, nível fácil de ler — frases curtas, verbos concretos, zero jargão técnico sem tradução imediata em imagem mental.
- Especificidade numérica sempre ("half a cup", "sixty seconds on each foot", "3am").
- Sem em-dash (—) na copy falada/legendas.
- Cada copy nasce em EN (a que será falada) + tradução PT (pra aprovação do dono).
- Congruência Hook–Body–CTA é validação obrigatória: o CTA precisa "escorrer" do corpo (vídeo sobre sono → CTA de guia de sono; nunca CTA de outro tema).

---

## 8. COMPLIANCE — E A REGRA QUE VEM ANTES DELE

### 8.0 FIDELIDADE AO BENCHMARK (regra máxima, vence qualquer outra)

**A estrutura e o conteúdo do benchmark são preservados INTEIROS. Nada é removido, suavizado, encurtado ou "limpo" na modelagem.**

Se o vídeo original **nomeia uma doença, explica uma condição, dá contexto clínico ou faz uma afirmação forte sobre o tema**, isso é CONTEÚDO, é parte do que faz o vídeo funcionar, e **permanece na modelagem**. O benchmark está validado: ele já rodou, já entregou e já vendeu. Quem decide o que pode ser dito é ele, não o bom senso de quem está modelando.

O que muda na modelagem, e só isso:
- **Ingredientes, receita e objetos** → trocados pelos equivalentes do produto do aluno (§9, regra da troca)
- **Nicho, dor e persona** → os do aluno
- **Keyword do CTA** → a do funil do aluno

O que NUNCA muda: a quantidade de beats, a ordem dos blocos, a profundidade da explicação, a força da afirmação, o tom da acusação do vilão.

**Na dúvida entre "cortar por segurança" e "manter como no original", mantém como no original.** Cortar o que o benchmark fala sobre o tema é o erro mais caro da modelagem: tira o motivo pelo qual o vídeo prendia.

### 8.1 Onde o cuidado continua valendo: no PRODUTO, não no conteúdo

A fronteira de risco não é falar do tema. É ligar o **produto** a uma promessa clínica.

- Conteúdo grátis (receitas, demos, explicações) **não menciona o produto**. O produto entra só na DM, na bio ou no plug, e aí sim em linguagem de structure/function: "o que eu uso pra facilitar".
- Ao falar do PRODUTO: nada de "FDA approved" (só "made in an FDA-registered facility"), nada de licença médica ou board específico, nada de resultado garantido com prazo.
- Vilão no terreno "não há lucro no simples" — a menos que o benchmark vá além; nesse caso, segue o benchmark.
- Disclaimer da conta na bio: "Educational only — not medical advice".

---

## 9. O PROCESSO DE MODELAGEM (o algoritmo passo a passo)

**Entrada:** vídeo de benchmark (qualquer nicho) + config do projeto (produto, persona com léxico e guardrails, keyword de CTA, lead magnet, plataformas).

1. **Transcrever** com timestamps (palavra a palavra, EN ou idioma original).
2. **Decupar a copy** nos blocos do formato (§2): marcar início/fim, % do vídeo, e classificar cada frase (HOOK / AUTORIDADE / VILÃO / RECEITA / GATILHO / BENEFÍCIOS / CTA).
3. **Decupar o visual** take a take: o que aparece, tipo do take (§5.1), duração, ritmo de cortes, legenda, som, inserts.
4. **Identificar o formato** (§5.2) e as métricas de forma.
5. **Extrair os pontos fortes** da copy: POR QUE o hook segura, onde estão os loops abertos, qual emoção dispara, qual o mecanismo de prova, por que o CTA converte. Cada ponto forte vira um requisito da modelagem ("preservar: dor com hora exata no hook").
6. **Extrair a ESTRUTURA INVISÍVEL:** o esqueleto abstrato numerado, sem nenhuma palavra do nicho original (teste de contaminação da §1).
7. **Mapear pro projeto:** pra cada item do esqueleto, escolher o equivalente no universo do produto/persona (objeto banal de cozinha do benchmark → objeto banal do nosso nicho; "melatonina" como vilão → a solução mainstream do NOSSO nicho).
8. **Reescrever beat a beat** na voz da persona (léxico §6, linguagem §7, compliance §8 — lembrando que a §8.0 manda PRESERVAR tudo que o benchmark diz sobre o tema), aplicando as regras fixas: microengajamento no meio (~50%, nunca comentário), CTA em 4 versões com a keyword como único pedido de comentário, beats ≤8s, ponte-ingrediente sutil com o produto. **A copy NÃO descreve a aparência do avatar** (se descrever, herda a aparência do apresentador do benchmark e o vídeo sai com outra pessoa).
9. **Validar congruência e conformidade** (checklist §11) antes de liberar pro gate de aprovação humana.

**Saída:** roteiro em takes (tipo + copy EN + tradução PT + duração estimada + prompt de cena sugerido por take) + rastreabilidade ("modelado de {benchmark X}", esqueleto preservado item a item).

---

## 10. EXEMPLO COMPLETO DE MODELAGEM (real, executado e publicado)

**Benchmark (REF 5, nicho dor lombar/acupressão):** ice cube no pé → Liver One → "healed patient is a lost customer" → comment recipe.

**Esqueleto extraído (abstrato):**
1. Comando físico hiperespecífico com objeto banal do freezer/cozinha
2. Mecanismo com nome técnico-místico que dá "porquê" simples
3. Alívio rápido sem remédio ("no pills, no medicine, just...")
4. Vilão financeiro: quem lucra não ensina o simples
5. Recompensa extra condicionada na DM

**Modelado para um projeto-exemplo (nicho de dor/formigamento nos pés, persona de médico de consultório, keyword RELIEF):**
| Beat | Tipo | Copy EN |
|---|---|---|
| 1 HOOK | AVATAR_FALANDO (na cena do procedimento) | "If your feet burn or tingle at night, grab one ice cube from your freezer and listen closely, my friend." |
| 2 AUTORIDADE | AVATAR_FALANDO | "In my 35 years of practice, I've seen thousands of folks lose sleep over that burning feeling — and nobody ever taught them this." |
| 3 VILÃO | AVATAR_FALANDO closeup | "Your doctor won't tell you this. Not because they're bad people — there's just no profit in something this simple." |
| 4 RECEITA | POV_DEMO mudo | "Before bed, glide the ice cube slowly along the arch of your foot for thirty seconds, then switch feet. The cold contrast gently wakes up those sleepy nerve endings." |
| 5 GATILHO | AVATAR_FALANDO desk | "Save this one so you don't lose it. Folks tell me they feel that calm, quiet relief the very first night." |
| 6 CTA ×4 | AVATAR_FALANDO desk | "And this is just step one of my daily evening ritual. Follow me and comment the word RELIEF — [frase da plataforma]." |

O que foi preservado: comando físico com objeto do freezer (1→beat 1), porquê mecânico simples (2→"wakes up sleepy nerve endings"), sem-remédio implícito, vilão financeiro literal adaptado (4→beat 3), recompensa condicionada (5→beat 6). O que foi trocado: nicho, dor, persona, keyword. **Correção aprendida na produção:** o beat 5 deste exemplo originalmente pedia "comment YES". Em 01/10/2026 o pedido de comentário no meio foi PROIBIDO (quebra o roteamento da automação de DM) e virou microengajamento sem comentário, como está acima. A ordem do formato segue: hook → história → vilão → receita pt1 → **engajamento de meio** → receita pt2 → CTA com a keyword.

---

## 11. CHECKLIST DE QA DA MODELAGEM (validar ANTES de apresentar pro humano)

**Estrutura:**
- [ ] Esqueleto do benchmark preservado item a item (rastreável)
- [ ] Blocos obrigatórios presentes: HOOK, RECEITA, ENGAJAMENTO DE MEIO (~50%), CTA
- [ ] Engajamento de meio NÃO pede comentário; a keyword do CTA é o único comentário do vídeo
- [ ] CTA em 4 versões de plataforma, com "follow + comment" juntos (nunca "comente X OU me siga")
- [ ] Beats ≤ ~8s / ~25 palavras cada; duração total livre (nunca cortar beat para caber em tempo)
- [ ] Aberturas variadas entre vídeos do mesmo canal (quatro vídeos abrindo igual cansa, mesmo modelando 1:1)
- [ ] Parâmetros visuais do benchmark registrados: tipografia e cor de headline e legenda, cenários, enquadramentos, ritmo de troca de cena

**Copy:**
- [ ] Hook identificável em ≤2s e funciona SEM som (cena para o scroll sozinha)
- [ ] Especificidade numérica nas instruções
- [ ] Congruência Hook–Body–CTA (mesmo tema do início ao fim)
- [ ] Voz da persona (léxico presente, ritmo 135-145 wpm, zero copy genérica)
- [ ] Ponte-ingrediente sutil com o produto (sem citar o produto)

**Fidelidade e compliance:**
- [ ] **Estrutura e conteúdo do benchmark preservados inteiros** — nenhum beat cortado, nenhuma explicação encurtada, nenhuma afirmação suavizada
- [ ] Se o original nomeia a condição ou explica o tema, a modelagem mantém
- [ ] Zero menção ao PRODUTO nos takes (o produto vive na DM/bio, não no vídeo grátis)
- [ ] Sem em-dash

**Visual:**
- [ ] Tipo de take definido por beat; POVs marcados como MUDOS com áudio em off separado
- [ ] Hook encenado NA cena mais visual/bizarra
- [ ] Motion prompt em todo take de avatar; 9:16 com respiro inferior; nenhum texto queimado

---
---

# PARTE II — ARSENAL DE COPY (metodologia proprietária de direct response)

> A Parte I é o formato-mãe validado (vídeo orgânico estilo "receita + autoridade"). A Parte II é o arsenal completo de copy por trás: use na DECUPAGEM (pra classificar hooks, ângulos e mecanismos de QUALQUER benchmark, mesmo fora do formato-mãe) e na MODELAGEM (pra enriquecer hooks, provas, benefícios e CTAs). Quando houver conflito, as regras da Parte I (formato orgânico + compliance) vencem.

## 12. FRAMEWORKS DE COPY (estruturas de blocos)

### 12.1 Estrutura canônica do vídeo curto
```
HOOK (intrigante/curioso)
BODY:
  - Reason Why / Conexão com dores e desejos
  - Picture / Teasing do Mecanismo
  - Desqualificar outras soluções / mostrar que é fácil
  - Quebrar ceticismo
  - Elementos de credibilidade
CTA
```
Regra-mãe: o vídeo não vende o produto — **vende a próxima ação** (o comentário, o follow, o clique). Todo criativo é **individualista**: fala com UMA persona específica, não com várias.

### 12.2 Estrutura completa expandida (blocos numerados do body)
```
HOOK — curiosidade / identificação / resultado / choque / visual (primeiro frame que para o scroll)
BODY:
  1. Identificação — espelhar a situação atual do prospect
  2. Agitação — amplificar a dor, mostrar que é pior do que pensa
  3. Jornada — apresentar a história da descoberta
  4. Revelação — nomear a causa raiz (MUP)
  5. Solução — apresentar o mecanismo (MUF) de forma superficial
  6. Mecanismo — teaser do MUS ("nome chiclete")
  7. Prova — testemunho, dado científico, autoridade
CTA — Escassez + Urgência + Future Pacing + FOMO
```

### 12.3 Estruturas invisíveis como SEQUÊNCIA DE ESTADOS EMOCIONAIS
A estrutura invisível não é o texto — é a sequência de estados emocionais que o texto provoca.

**Padrão 1 — Prova Social + Problema + Solução Fácil:** 1) resultado de alguém real (identificação) → 2) o problema que essa pessoa tinha → 3) a solução é surpreendentemente fácil → 4) CTA pra descobrir como.

**Padrão 2 — História Pessoal + Dor + Prova Social:** 1) situação pessoal com dor específica → 2) dor aprofundada com detalhes sensoriais → 3) virada: encontrou algo que funcionou → 4) resultado concreto com número → 5) CTA com senso de missão ("quero que outras pessoas também tenham acesso").

### 12.4 Narrativa de venda (monomito aplicado)
Herói (o prospect) encontra obstáculo (o problema) → tenta soluções que falham → encontra mentor (o apresentador/persona) → recebe o conhecimento secreto → obtém a transformação.

### 12.5 Microlead (os primeiros segundos, comprimidos pro vídeo curto)
4 elementos em sequência: 1) **Congruência** com o que trouxe o espectador (mesma imagem/frase do gancho); 2) **Abertura de loop** ("O que vou revelar vai contradizer tudo que seu médico te disse sobre..."); 3) **Qualificação** ("Este vídeo é para [persona] que já tentou de tudo e..."); 4) **Promessa central** (grande o bastante pra justificar o tempo, plausível o bastante pra não parecer fraude).

### 12.6 Escada de Prioridade (onde investir esforço)
| Posição | Elemento | Por quê |
|---|---|---|
| 1º | **Formato** (= atenção) | Sem formato certo ninguém para; captura nos primeiros 2s |
| 2º | **Gancho** | Decide se assiste ou rola; único elemento testável isoladamente com velocidade |
| 3º | **Corpo (copy)** | A persuasão real mora aqui |
| 4º | **Edição** | Potencializa bom copy, não salva copy ruim |
Implicação: nunca gastar horas em produção antes de validar o gancho.

## 13. HOOKS — SISTEMA, REGRAS E TIPOS

### 13.1 Fórmula base
```
Ângulo + Benefício = Hook
```
O hook é o 80/20 do criativo — é ele que define pra qual público o algoritmo entrega.

### 13.2 Sistema de 3 camadas
- **H1 — Hook Primário:** texto/overlay na tela. Primeiro elemento que para o scroll. **Deve funcionar sem som.**
- **H2 — Hook Secundário:** primeira frase falada. Confirma e aprofunda a curiosidade do H1.
- **H3 — Hook Terciário:** segunda frase falada. Ponte pro body, aumenta o comprometimento.
(No formato-mãe da Parte I, o H1 é a própria CENA bizarra + a legenda; H2/H3 = o beat de hook falado.)

### 13.3 As 7 regras do hook
1. Máximo de **12 palavras** no H1; 2. Parecer **nativo ao feed** (não anúncio); 3. Gatilho psicológico claro; 4. Funcionar como overlay E legenda; 5. Conter **interrupção de padrão**; 6. **Teasar o mecanismo sem revelá-lo**; 7. **Especificidade** (número, nome, lugar, tempo).

### 13.4 Os 9 tipos de hook (estrutura + exemplo)
1. **Conspiração** — "[Autoridade/indústria] não quer que você saiba que [revelação]". Ex: "A indústria farmacêutica está furiosa com essa descoberta caseira…" (conspiradores críveis: farmacêuticas, corporações alimentícias, mídia).
2. **Contrarian** — "Ao contrário do que [autoridade/maioria] diz, [verdade oposta]". Ex: "Universidade americana provou que exercícios são um dos piores jeitos de emagrecer…"
3. **Pergunta Paradoxal** — "Como [grupo] consegue [resultado] mesmo [fazendo o oposto]?". Ex: "Como as japonesas se mantêm magras mesmo comendo arroz e peixes gordurosos todos os dias?" (grupos/culturas > indivíduos).
4. **Problema/Solução** — "Se você [problema], [solução simples] pode [resultado específico]". Ex: "Se você engorda só de olhar pro prato, essa frutinha da geladeira pode derreter 0,5kg por dia…"
5. **Listagem/Fascinations** — "[Número] [itens] que [benefício surpreendente]". Ex: "3 frutas que toda mulher acima dos 40 deveria comer para pausar o envelhecimento…" (número específico, nunca "alguns").
6. **Confissão** — "[Autoridade/insider] finalmente admitiu que [verdade bombástica]". Ex: "Dermatologista confessa: 9 em 10 mulheres cometem esse erro que destrói a pele…" (o confessante precisa ter credibilidade E interesse anterior em esconder).
7. **Truque** — "O truque [adjetivo] que [persona] usou para [resultado com número]". Ex: "O truque bobo que essa mulher de 62 anos usou para limpar as rugas em 3 semanas!"
8. **Teaser do Mecanismo Único** — "Descobriram que [nome chiclete] é a causa real de [problema]". Ex: "Cientistas descobriram que a 'bactéria gordurosa' é a causa real do acúmulo de gordura abdominal…"
9. **Segredo Antigo** — "O segredo [origem] que [cultura] usa há [tempo] para [resultado]". Ex: "O segredo coreano que mulheres asiáticas usam há séculos para manter a pele jovem após os 50…"

### 13.5 Banco de Ganchos — 13 categorias de fórmula EN (substituir colchetes)
**Curiosidade:** "What happened when I [tried] [X] for [N] days straight…" · "I tried [X] for [N] days… here's what happened" · "What doctors don't tell you about [topic]" · "Why [common belief] is actually [opposite truth]" · "The real reason [problem] keeps happening to you" · "What happens to your [body part] when you [action]" · "[Number] things I wish I knew before [experience]" · "Nobody talks about [topic] but here's why you should care" · "I asked [authority] about [topic] and the answer shocked me"
**Fofoca/Celebrity:** "[Celebrity] just revealed [shocking habit]" · "How [celebrity] manages to [impressive result] at [age]" · "The [topic] trick [celebrity] uses that nobody talks about"
**Resultado/Transformação:** "I lost [N] pounds without [common sacrifice]" · "From [negative state] to [positive state] in [time]" · "My [doctor] couldn't believe my [result] after I [action]" · "[Result] in [time] without [sacrifice 1], [sacrifice 2] or [sacrifice 3]"
**Contrarian:** "Stop [common advice] if you want to [desired result]" · "[Common advice] is actually making your [problem] worse" · "Everything you know about [topic] is wrong" · "Doctors are [finally] admitting that [contrarian truth]"