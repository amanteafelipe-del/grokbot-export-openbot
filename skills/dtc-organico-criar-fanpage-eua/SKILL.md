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
