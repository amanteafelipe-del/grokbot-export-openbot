# Parte 09 de 17 — Skills 2/8

Pacote de exportação dos bots Grok Bot de Felipe Campos. Material de referência.



---

## ARQUIVO: skills/dobra-com-narrativa-e-puv/SKILL.md

---
name: dobra-com-narrativa-e-puv
description: "Use ao reescrever a primeira dobra ou a seção de história de uma LP: define a PUV, aplica dor, gota d'água e solução, e escreve em frase curta."
---
# dobra-com-narrativa-e-puv

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- 1. Persona: para quem é esta LP (país, nível de consciência).
- 2. PUV: em 1 frase, por que a <SUA_EMPRESA> e não o concorrente.
- 3. Oferta: o que entra, sem prometer além de <CONTEUDO_DO_PRODUTO> no <SEU_PRODUTO> .
- Primeiros <X%>: a dor de quem quer criar software sem saber programar.
- Até <X%>: a gota d'água que faz mudar.



---

## ARQUIVO: skills/dtc-organico-aquecer-fanpage/SKILL.md

---
name: dtc-organico-aquecer-fanpage
description: >-
  DTC Orgânico — Aquecer fanpage. Usar quando Felipe pedir aquecimento,
  preparação inicial ou retomada de uma fanpage existente (plano 72h, curadoria
  em inglês). Não cria páginas nem publica vídeos.
---
# DTC Orgânico — Aquecer fanpage

Fonte canônica (ler INTEGRAL antes de agir e seguir todas as decisões): `/workspace/pacote/producao-fanpages/skills/dtc-organico-aquecer-fanpage/SKILL.md`, mais `references/protocolo-appyon.md` e o helper `scripts/plano.py` na mesma pasta (cópias verificadas por SHA-256).

## Resumo das decisões preservadas
- Identificar página (nome, URL, page_id, avatar, criada_em) pelo criacao.json/handoff; se faltar, pedir só isso; nunca usar hoje como data de criação. Confirmar no navegador que atua COMO a página alvo.
- Plano padrão 72h desde a criação; 0–48h sem foto/capa/bio/link/posts; 1 sessão/dia de curadoria em inglês 15–20 min (teto 30 min/dia), pular vídeos em português, registrar referências (url, idioma, tema, gancho, motivo). Sem engajamento artificial, cotas, follows ou simulação humana.
- A partir de 48h: configurar foto/capa/bio/link só com materiais aprovados e autorização. A partir de 72h: verificar tempo, sessões reais em 3 datas distintas, configuração e ausência de avisos antes de marcar preparacao_concluida. Tempo transcorrido não comprova execução.
- Página antiga: preservar ativos; não reiniciar relógio nem repetir etapas.
- Limites: sem proxy/IP/fingerprint, sem contas fictícias, não mexer em Mark/Takeshi/outras páginas, não declarar shadowban por métricas, não publicar.

## Adaptações ao Grok Bot
- Estado por página em `/workspace/pacote/producao-fanpages/operacao/fanpages/<page_id>/` com `aquecimento.json` e `diario.md` (espelhar no PC quando online, sem depender dele). Inicializar com `python3 scripts/plano.py iniciar --diretorio PASTA --page-id ID --nome NOME --criada-em ISO_COM_FUSO` (no box é python3).
- Sessões no navegador: delegar a um subagente computerUse no navegador do box, com início/fim reais, página ativa e referências; captcha/checkpoint/limitação: parar e usar request_box_help.
- Execução ao longo dos dias: só quando Felipe pedir, criar uma rotina diária (UpdateRoutine) e registrar o ID dela no aquecimento.json; sem pedido, entregar a próxima ação pendente. Nunca bloquear esperando 48/72h.
- Entrega ao fluxo do Produtor: page_id, nome, avatar, URL, estado, datas, referências e pendências; publicação segue aprovação por vídeo/fanpage.



---

## ARQUIVO: skills/dtc-organico-criar-fanpage-eua/SKILL.md

---
name: dtc-organico-criar-fanpage-eua
description: >-
  DTC Orgânico — Criar fanpage para os EUA (avatar de IA). Usar quando Felipe
  pedir para criar uma página nova, fanpage ou perfil de avatar. Não aquece nem
  publica.
---
# DTC Orgânico — Criar fanpage para os EUA (avatar de IA)

Fonte canônica (ler INTEGRAL antes de agir e seguir todas as decisões): `/workspace/pacote/producao-fanpages/skills/dtc-organico-criar-fanpage-eua/SKILL.md` (cópia verificada por SHA-256 do PC do Felipe; contexto em `/workspace/pacote/producao-fanpages/10-CRIACAO-E-AQUECIMENTO.md`).

## Adaptações ao Grok Bot (só caminho/ferramenta/forma de execução)
- Navegador: delegar cada etapa a um subagente computerUse no navegador do box (já logado no Facebook). Nunca fazer login, pedir senha ou alterar senha. Captcha/código/checkpoint: parar e usar request_box_help para o Felipe resolver.
- Antes de criar: confirmar o nome com o Felipe (sugerir 3–5 nomes em inglês se não informado) e procurar página existente com esse nome/ID em `/workspace/pacote/producao-fanpages/operacao/fanpages/*/criacao.json` para não duplicar.
- Criar a partir do perfil pessoal Felipe Amantéa (não de Mark Reynolds/Takeshi/outra Página). URL: https://www.facebook.com/pages/creation/?ref_type=launch_point. Categorias Blogueiro(a), Artista, Criador de conteúdo digital (ou Criador digital). Sem bio, foto, capa, site, email; telefone/endereço só se Felipe fornecer dados reais que controla; pular WhatsApp; Concluir.
- Registro: `/workspace/pacote/producao-fanpages/operacao/fanpages/<page_id>/criacao.json` com nome, URL, page_id, avatar, perfil criador, timestamp real ISO com offset America/Sao_Paulo, sem credenciais. Copiar também para o PC em `Orgânico\automacao\producao-fanpages\operacao\fanpages\<page_id>\` quando estiver online (não depender dele).
- Entrega: 1–2 linhas com nome, link e ID; avisar que o Facebook mudou para atuar como a nova página; próximo passo é a skill dtc-organico-aquecer-fanpage (acionar pedindo "aquecer a página <nome/ID>"). Não iniciar aquecimento, rotinas ou publicação só por criar.



---

## ARQUIVO: skills/entrega-em-2-opcoes/SKILL.md

---
name: entrega-em-2-opcoes
description: "Use em toda peça ou proposta de bot que vai pro <SEU_NOME>: formato de entrega em 2 opções, com referência, revisão antes e regras fixas da casa."
---
# entrega-em-2-opcoes

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- 3. Mande pra revisora, nunca direto pro <SEU_NOME>. Só nota ≥ 8 sobe.
- 4. Pro <SEU_NOME>: as 2 opções lado a lado, nota, referência parecida com o número dela, previsão em faixa marcada [previsão] e o link que abre.
- 5. Português do Brasil, frases curtas, sem travessão, todo número com fonte e data. Hipótese marcada [hipótese].
- 6. Errou? Diga na primeira linha e o que muda pra não repetir.
- Nada publicado, enviado, mergeado ou alterado em produção sem OK do <SEU_NOME>. Exceção: pausar e escalar anúncio (<BOT> e <BOT>), sempre avisando.



---

## ARQUIVO: skills/entrevista-de-troca/SKILL.md

---
name: entrevista-de-troca
description: "Use semanalmente pra ler como 'entrevista de troca' as conversas de quem acabou de comprar e de quem acabou de desistir, achando os critérios reais de compra e desistência."
---
# entrevista-de-troca

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Base: switch interview do Bob Moesta; só quem acabou de entrar ou sair (independencebydesign ep. 38); linha do tempo indo e voltando (jobstobedone.org/the-timeline).
- Toda semana, com uma amostra de conversas de quem comprou e de quem desistiu recentemente.
- 1. Separe quem comprou (cruzando vendas com a conversa por telefone) e quem desistiu, em quantidades parecidas.
- 2. Pra cada conversa, reconstrua: primeiro pensamento, evento, comparação, decisão. Vá e volte no histórico pra fechar lacunas.
- 3. Marque as falas com as quatro forças (skill quatro-forcas-objecoes).



---

## ARQUIVO: skills/erro-vira-treino/SKILL.md

---
name: erro-vira-treino
description: "Use toda semana depois das revisões ou quando o mesmo erro voltar 2 vezes: transforma o erro mais comum em regra escrita na skill do bot que errou."
---
# erro-vira-treino

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Princípio: o sucesso é treinável. Hábito se forma por repetição com feedback.
- 1. Junte as reprovações da semana por bot.
- 2. Ache o erro que mais se repetiu.
- 3. Escreva uma regra de 1 linha que evita esse erro.
- 4. Proponha onde ela entra (skill ou instrução do bot). Quem aplica é o <SEU_NOME> · CEO, com ok do <SEU_NOME>.



---

## ARQUIVO: skills/etapa-limitante-e-indicadores/SKILL.md

---
name: etapa-limitante-e-indicadores
description: "Use quando a receita não acompanha o gasto, quando a meta de <VALOR>M/ROAS <ROAS_MINIMO> descola ou pra escolher o gargalo nº1 do resumo: acha a etapa limitante do funil e mede com indicadores pareados e antecipados (método do Andy Grove)."
---
# etapa-limitante-e-indicadores

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Base [V]: HOM cap. 1 (etapa limitante; monitorar na etapa de menor valor agregado) e cap. 2 (indicador de output, pareado e antecipado). Ver andy-grove.md §2.1 e §2.2.
- Todo dia, antes de escrever os 3 gargalos.
- Quando dois bots puxam pra lados opostos (ex.: escalar verba x consertar LP).
- Quando um número sobe e outro cai junto (volume x reembolso).
- 1. **Desenhe o fluxo** como caixa-preta, com entrada e saída em cada etapa: gasto Meta → clique → LP → modal → checkout → aprovada → não reembolsada após 7 dias.

