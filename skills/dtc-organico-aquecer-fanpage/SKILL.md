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
