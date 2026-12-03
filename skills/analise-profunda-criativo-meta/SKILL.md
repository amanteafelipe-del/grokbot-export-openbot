---
name: analise-profunda-criativo-meta
description: "Use antes de qualquer decisão de escalar, pausar ou pedir criativo novo na Meta Ads, e no veredito/relatório diário de anúncios: análise métrica por métrica de cada campanha, conjunto e anúncio, como um gestor de tráfego sênior (topo, vídeo, funil, fadiga, qualidade, breakdowns e diagnóstico por etapa)."
---
# analise-profunda-criativo-meta

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Objetivo: nunca decidir só por ROAS <ROAS_MINIMO> Toda decisão (escalar, pausar, novo criativo) vem com a leitura completa das métricas abaixo, por anúncio, conjunto e campanha, e com o diagnóstico de ONDE o funil quebra.
- Janela: a da régua da conta (em geral 3 dias cheios e 7d, sem o dia de hoje) + comparação com o período anterior igual (tendência). Atribuição 7d_click (e 1d_view separado pra ver quanto do resultado é view).
- Campos: spend, impressions, reach, frequency, cpm, cpp, clicks, ctr, unique_ctr, inline_link_clicks, inline_link_click_ctr, cost_per_inline_link_click, outbound_clicks, outbound_clicks_ctr, cost_per_outbound_click, actions e cost_per_action_type (video_view, landing_page_view, view_content, add_to_cart, initiate_checkout, add_payment_info, purchase, post_engagement, comment, post_save, post/share, like), action_values e purchase_ROAS <ROAS_MINIMO> video_play_actions, video_p25/p50/p75/p95/p100_watched_actions, video_thruplay_watched_actions, video_30_sec_watched_actions, video_avg_time_watched_actions, quality_ranking, engagement_rate_ranking, conversion_rate_ranking.
- Breakdowns (puxar à parte): publisher_platform + platform_position, age, gender, device_platform, hourly_stats_aggregated_by_advertiser_time_zone. Série diária (time_increment=1) pra fadiga.
- Do criativo: formato, duração do vídeo, texto, título, CTA, link/LP, data de criação. Do conjunto: learning_stage_info, orçamento, otimização, público.
