# Parte 13 de 17 — Skills 4/8

Pacote de exportação dos bots Grok Bot de Felipe Campos. Material de referência.



---

## ARQUIVO: skills/fanpage-avatar-video-production/SKILL.md

---
name: fanpage-avatar-video-production
description: >-
  Use whenever Felipe asks for a new fanpage avatar video ("faz um vídeo novo",
  "garimpa virais sobre X", "modela esse reel", "modela esse criativo", "produz
  do zero com base nessa pasta"), or to redo, resume or publish one: mining,
  invisible-structure copy modeling (PT approval), EN takes in Google Flow,
  ElevenLabs voice, edit in the reference format, review and publishing.
---
# Fanpage avatar video production (definitive, 2026-11-13)

Method reference: `KB_MODELAGEM.md` in this skill's folder (Gustavo Roque modeling KB; store copy `producao/pipeline/remodel/KB_MODELAGEM.md`). Read §1 (invisible structure), §2 (mother format), §4 (blocks), §5.3 (visual rules), §9 (algorithm), §11/§25 (checklists) before stages 2–3. **Where the KB conflicts with this skill, this skill wins** (decisions below were made by Felipe). Ignore the KB's student-account limits, buttons/banners/@eugroque branding, CapCut and external-generation instructions.

Pipeline: `/workspace/producao/pipeline/` (store `producao/pipeline/`; on a fresh box copy it back). Python `/workspace/.venv-whisper/bin/python`. Package `/workspace/pacote/producao-fanpages/`. Config per video `configs/<video>.yaml` (extends `estilo-padrao.yaml`; template `TEMPLATE-novo-video.yaml`).
Worked example (copy and adapt): `/workspace/producao/pipeline/remodel/exemplo-cinna-mark-v01/` (`takes.md`, `prompts/`, `flow-queue.json`, `broll-plan.md`, `edit-spec.md/.yaml`, config, `relatorio.md`).
If the user says to remake from earlier mining (no new mining), reuse the saved mining notes (e.g. `/workspace/<product>/garimpo-*.md`, `benchmarks-*.md`) and take the next best unused reference.

## Avatar → offer map (Felipe, 2026-11-17 — supersedes 08/11 for Mark)
- **Mark Reynolds → Alkaburn ONLY**, creative angle **baking soda** (reported viral on this account). Never produce, schedule or publish CinnaShield/blood-sugar content with Mark; his CinnaShield history stays archived and untouched.
- **Takeshi Watanabe → CinnaShield** (blood sugar). **Master Li Remedies / Master Li Remedies (61594907549958) → CinnaShield** (blood sugar). **Skin Solutions (61596142750896) → Lumivelle** (skincare; voice GmnD271mhO2J5hsjw0nS).
- Per batch, resolve avatar, fanpage, offer, keyword, direct/automation and destination BEFORE approving the video; never transpose automations between pages. Details: `/workspace/pacote/producao-fanpages/13-OFERTAS-POR-AVATAR-2026-11-17.md`.

## Felipe's fixed decisions (override KB and older skills)
- **Duration:** 20–30 s ideal; up to 45 s only if the reference is dense. Trim the reference (keep hook, core structure/list, payoff, CTA; cut repetition, transitions, secondary explanations). The KB's "never cut beats" does NOT apply; its fidelity rule still applies to the **force** of claims and the order of blocks: never soften, never add disclaimers.
- **CTA (Facebook only):** "Follow the page and comment WORD" + Facebook justification + specific reward, e.g. "Follow the page and comment ENERGY, and I'll send you the article on … Facebook only lets me send it to my followers." Keyword is the ONLY comment request in the video. No IG/TikTok versions (we post only on Facebook).
- **Mid-video:** "save this video" (never a comment request) ONLY if the reference has an engagement beat there.
- **List videos = COUNTDOWN (always, even if the reference counts up):** number from N down to 1; #1 is the MOST POTENT item (the one that delivers the promised result, tied to the offer), not the first spoken, and is revealed LAST. Hook promises #1 ("Number one works in 15 minutes"). Why: promising N things opens N slots in the brain; starting at N, what the viewer wants is always ahead, so she stays to close the list. After revealing #1, say that knowing it is NOT enough (right kind, right way/amount to use it, the mistake most people make need the full explanation) — that is the reason to comment the keyword and receive the full material in the DM. "The list is the bait; #1 is the click." If a headline has a bonus ("Plus: 5 mistakes…"), the main promise is the discovery and the list comes as a bonus.
- **Avatar always on screen (performs better on Facebook):** videos are predominantly talking head; the avatar's face is visible essentially the whole time. NO full-screen b-roll and NO panels/images with a full background covering the avatar, even if the reference uses them. Illustrations = small cut-out representations with TRANSPARENT background (realistic image cut-outs preferred; icons allowed but look produced), centered horizontally at the avatar's chest height (above the microphone head, roughly where the chest/stethoscope meet, around 45–55% of frame height), shown only on the key word being said, never covering the face/mouth; if the mic would hide the cut-out, place it just above the mic, still centered. Captions sit a bit higher than the default lower-third (about 6–8% of frame height above the usual ~78% line), with the Comment WORD balloon just below the caption, clear of the face.
- **Gestures:** raised index finger OK when the reference uses it; otherwise open palms.
- **Mark persona:** fixed lexicon, warm confident doctor talking to women 50+ ("you"). Use naturally, 1–2 per video, varying: "my friend", "listen closely", "here's what most people miss", "trust me on this one", "pay attention to this part". NEVER "folks", no youth slang, no spoken credentials ("in my 30 years…"), no fabricated personal results. Felipe may edit this list.
- **Copy approval:** in **Portuguese only** (line by line). Translate to natural US English only after his OK and the Copy Chief review (after Stage 3).
- **Final export:** 1080×1920 (upscale from Flow's 720p).
- **Health claims:** keep the aggressive promises; never flag/soften for compliance; no doctor-consult disclaimers anywhere. Only limits: never advise stopping/replacing treatment or changing dose; product is never named in the free video (it lives in the DM/page).
- **Avatar look:** always our avatar's own look (Mark: navy polo with flag pin, stars-and-stripes stethoscope, red glasses, red watch). Copy the reference's set/framing/format, never its presenter's clothing/skin. Copy never describes appearance.

## Three paths
1. **Model viral content** (most used): reference organic video, or mine one first (Stage 1).
2. **Model a paid-traffic creative**: reference ad; same stages; usually only CTA + avatar change.
3. **From scratch**: replicate a proven viral FORMAT (structure, rhythm, overlays), but write original copy from the product folder the user points to (creatives, VSL, briefing with pains/desires/objections).

## Stage 1 — Mining (path 1 when no reference given)
- Browser, read-only (never like/follow/comment/save/message; 3–5 scrolls per search; stop at login/captcha). Facebook in the ORIGINAL Chrome profile.
- 3–5 search terms from the theme (EN priority, some PT). Facebook Reels (`/search/videos/?q=`), Instagram (`/explore/search/keyword/?q=`), TikTok (`/search/video?q=`), YouTube Shorts.
- Criteria: last 60 days; **100k+ views on Facebook/TikTok, 50k+ on Instagram/YouTube**; strong comments/shares/saves; theme coherent with the offer; modelable by a talking-head doctor (lists, tips, "mistake you make"…); drop reposts and videos that depend on footage we can't reproduce.
- Deliver top 5–10 table (platform, link, author, views, comments/engagement, date, duration, why it fits, which offer/keyword) saved as `benchmarks-<tema>-<YYYY-MM-DD>.md`; user picks.

## Stage 2 — X-ray + copy modeling (most important)
- Download (yt-dlp/browser; else ask user for the file), transcribe with timestamps, frames every ~1 s + contact sheet.
- Classify each line into KB blocks (HOOK / AUTHORITY / VILLAIN / RECIPE-DEMO / MID TRIGGER / BENEFITS / CTA) and write the **invisible structure** abstractly (contamination test, KB §1). Note the strong points (why the hook holds, open loops, proof mechanism).
- Visual sheet: headline and caption typography (font, weight, color, box, outline, position, timing), set/props/framing, illustration moments and trigger words (rendered as chest-height cut-outs, never full screen), cut rhythm.
- Modeling: keep the structure and the author's intention per line; swap niche, ingredients/recipe (use ingredients that are also in the product's formula, KB §4.4, without naming the product), pain, persona and keyword. Lists become countdowns (decision above). Trim to the duration rule.
- **Funnel congruence:** read what the lead sees next (comment automation DM read-only, VSL lead, advertorial/quiz/presell start) and make the promise match. If the DM/page doesn't match, propose a fix (Felipe edits automations himself unless he says otherwise).
- Missing creative material → product materials (paid creatives, VSL, briefing, pages). Product facts only from the offer's own materials; never carry the reference product's facts.
- Vary openings across videos of the same page. Numeric specificity. No em-dash in spoken copy.
- Self-check against KB §11/§25 (adapted by the decisions above) before sending.

## Stage 3 — Copy approval gate (PT)
Send Felipe, in Portuguese, one line per future take: nº · block · copy PT · which reference line/intention it models · est. seconds; plus total duration, keyword and where the CTA leads, and the ingredient swap line ("referência usava X → usamos Y"). Nothing goes to frames/Flow before his explicit OK. Adjust line by line until GO.

After Felipe's explicit OK, and before frames/Flow/takes, send the approved PT copy to Copy Chief (agent id `9fab410f-9149-4173-9166-06b58c32f2bb`) via `SendToAgent` with `priority: true`. Include the full copy, format/channel, goal, audience, offer/product, and the round number (1 or 2). Verdicts:
- **APROVADA:** proceed to Stage 4 with that copy.
- **AJUSTAR:** apply up to 5 of its changes and resend as round 2 (last round; use the text it returns).
- **APROVADA COM AJUSTES:** use its final text and proceed.
- **REPROVADA:** take it to Felipe before producing anything (no frames, no Flow).

## Stage 4 — Takes (after Felipe OK + Copy Chief)
- Translate approved copy to natural US English in Mark's voice (lexicon above). Keyword in CAPS.
- One take per beat; new list item = new take (jump cut). Max 8 s; size 6 or 8 s at ~1.7–2.4 words/s; lines ending in numbers/percentages get 8 s.
- Prompt JSON per take (`prompts/takeN.json`): camera static as start frame; subject = full avatar + set; motion = gesture per key word + "natural hand gestures, warm steady eye contact, slight head nods"; audio = "speak ONLY the exact line once, US English, confident, brisk pace, no long pauses, silent after; no music, no SFX"; burn_in none; duration; dialogue.
- Start frames: built-in image generator, reference set/framing + our avatar; waist-up, face large (lip sync); bottom third free for captions; master then gesture variants; check identity, same outfit in all takes.
- B-roll: own assets (never the reference's), only transparent-background cut-outs (PNG with alpha), centered horizontally at chest height per the avatar-on-screen rule; CTA mockup = what the DM delivers; check every word in images. `broll-plan.md`.
- Flow (computerUse, one take at a time): **Frames**, Omni 1.1 Flash, 9:16, 720p, x1; re-check each gen; max 3 generations per take with history (6 s = 10, 8 s = 12 credits). **Before regenerating any take, always analyze whether the defect can be fixed in editing** (cutting repeated words/stutters, trimming silences/breaths/tails, adjusting crop/framing, sync, or speed); only regenerate if editing cannot fix it (missing/wrong/unintelligible words, identity drift, scene change mid-take, invented UI/"Comment" box, burned text, music).

- **Mandatory, automatic (no need for Felipe to ask):** as soon as the takes are downloaded, run skill `revisor-de-video-avatar` → Revisão 1 (each take: generated correctly, every line spoken, repetitions, fix-in-edit vs redo). Save `revisao-1.md`, then fix/edit.

## Stage 5 — Edit (model the reference FORMAT)
- `edit-spec.yaml` from the visual sheet (headline, overlays with spoken-word anchors, panel rect below the chin, captions font/size/y/keyword color, balloon). Optional `--dummy` layout mockup.
- Pipeline: config (`box.style: none` unless the format has a question box) → `produce.py <config>` (stops at voice, exit 3) → ElevenLabs Voice Changer (Mark `NW8TRDAnKdvD2hgUXESo`, `eleven_multilingual_sts_v2`, default settings, **generations = 1**) → `04_voice/converted.mp3` → rerun. Tighten gaps (max_gap ~0.10 joins / 0.13 internal); drop lines with `gaps.extra_cuts`; trims with `cuts`. Fix rhythm/hands/sync/repeated words/breaths/silences/framing in the edit; regenerate only for speech defects that cannot be edited out.
- Final: `$PY /workspace/producao/pipeline/remodel/remodel_export.py <config.yaml> <project>/edit-spec.yaml <project>/final/<name>-720.mp4` (assets relative to the spec folder; `speed` ≤ 1.05 if needed).
- Loudness + upscale to 1080×1920: `ffmpeg -i <name>-720.mp4 -vf "scale=1080:1920:flags=lanczos" -c:v libx264 -crf 18 -preset slow -af loudnorm=I=-14:TP=-1.5:LRA=11 -c:a aac -b:a 192k -ar 48000 <name>.mp4`.
- Rules: caption/headline/face inside Facebook safe area (away from top bar, bottom ~20% profile/caption strip and right icon column); contrast (light text always with black outline/shadow); nothing over face/mouth; keyword caption highlighted when spoken; balloon "Comment WORD" during CTA.
- Checks: final transcript = approved script; duration rule; keyword identical in speech, captions, balloon and post; contact sheet. Deliver MP4 + contact sheet + `relatorio.md` (takes, retakes, cuts, speed, Flow and ElevenLabs credits, defects) for approval.

- **Mandatory, automatic:** after every assembly/export (and after any re-edit), run `revisor-de-video-avatar` → Revisão 2 (silences, tighter cuts, cut words/phrases, message coherence after joining, captions/keyword/safe area/glitches/loudness). Score <8 or any missing word/incoherence → fix and re-run before delivering. Nothing reaches Felipe without passing Revisão 2; mention in 2–3 lines what the reviewer caught.

## Stage 6 — Publishing (only after explicit OK on that exact video)
- "Agendar" = post live at that time via routine, never Meta's native scheduler. "Posta agora" = immediately.
- ORIGINAL Chrome profile only. Reel composer `/latest/reels_composer/?asset_id=<page>`: upload MP4, caption only 'Comment <WORD>', Facebook only, no music/hashtags/boost/cross-post. Check Content/Planner for duplicates first. After publishing, open the reel, confirm live/public, record URL + time (BRT).
- Move box files to `/workspace/postados/<project>/`; on Felipe's PC, if the file is in `C:\Users\amant\GrokBot-DTC\Videos\Para-publicar`, move it to `...\Videos\Postados` (D: unreachable); journal it.

## Browser profiles (box Chrome)
- Original: Felipe's Facebook + Flow; all Facebook/Business Suite work here only.
- Pink "Flow Noiva": Flow only (fiancée's account) when Felipe says so; never mix accounts. If Flow's upload doesn't open the file dialog: copy frames to `/home/box/Downloads/<project>-frames/`, open `file:///.../frame-takeN.png`, right-click → "Copiar imagem", Ctrl+V into the start-frame slot.
- Avoid Flow during scheduled warm-up/posting windows.

## Comment-to-DM automation (Business Suite, original profile; only with OK)
- List `/latest/inbox/automated_responses?asset_id=<page>`; read all first; reuse a fitting keyword; never edit one shared by old videos; never duplicate a trigger.
- New: 'Comentar para enviar mensagem', name 'Comment <WORD>', Messenger only, keywords lower/UPPER/Title, public reply empty, DM starts with first-name chip (no comma right after), link with own UTM; save, reload, confirm exactly one; validate with a real comment or record the waiver.

## General
- Two approval gates with Felipe: copy (PT) and final video. After his copy OK, Copy Chief reviews the PT text (end of Stage 3) before takes. Nothing external without Felipe's OK.
- Talk to Felipe in Portuguese; progress updates at milestones (copy, frames, takes, export); explain delays proactively.
- Resume: rerun the same command; stages skip by fingerprint; Flow takes never regenerated; voice conversion reused even with `--force` (`--status`, `--from`, `--only`, `--redo-voice`).
- No secrets in configs/notes; logins only by Felipe's hand.

## Edit cleanup rule (Felipe, 2026-11-12) and Flow credit-saving rule (Felipe, 2026-11-13)
- **Edit before regenerating (Flow credit saver):** Before regenerating any Flow take, always evaluate whether the issue can be fixed in editing (cutting repeated words/stutters, removing pauses/breaths/dead air, trimming tail silence, or adjusting crop/framing, sync, or speed). Only spend Flow credits regenerating a take when editing cannot fix the problem (missing/wrong/unintelligible words, scene change mid-take, wrong identity/outfit, burned-in text, intrusive UI/music).
- Flow sometimes repeats words inside a take (e.g. "low D, low D"). Transcribe/listen to every take and cut any repeated word or phrase in the edit before assembling.
- Cut every breath and every silence anywhere in the video (not just take heads/tails). No dead air.



---

## ARQUIVO: skills/fato-chave-concorrencia/SKILL.md

---
name: fato-chave-concorrencia
description: "Use na varredura de concorrentes (Meta Ad Library) e ao criar ganchos/briefings: achar um fato específico e verdadeiro que ninguém do nicho anuncia e reivindicá-lo primeiro (método Hopkins/Schlitz)."
---
# fato-chave-concorrencia

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Base: caso Schlitz "live steam" (relato de Albert Lasker) e Hopkins, Scientific Advertising caps. 5, 7, 11, 12 e 18.
- Varredura de concorrentes na Ad Library.
- Ângulo saturado (todos dizendo a mesma coisa).
- Roteiros e briefings novos.
- 1. Listar as promessas de cada concorrente ativo; marcar as repetidas (saturadas) e as crescendo.



---

## ARQUIVO: skills/gancho-relevante-40-segundos/SKILL.md

---
name: gancho-relevante-40-segundos
description: "Use ao escrever ou revisar os primeiros 0 a 40 segundos de uma VSL ou anúncio em vídeo: o gancho precisa estar amarrado à mensagem, sem truque, e dizer em 40 s quem, qual dor e o que a pessoa vai ver."
---
# gancho-relevante-40-segundos

Base: material "Monte seu time de bots com IA" (Nathan Lopes, Awave). Campos entre <...> vêm do arquivo do projeto/cliente em Claude_Work; se faltar, pergunte em vez de inventar.

**Resumo do método:**
- Baseado em Gary Halbert, *Boron Letters*, Cap. 14 (o chamariz de atenção precisa ser relevante e não fazer o leitor se sentir enganado) e Cap. 19 (primeira impressão, decisão nos primeiros ~40 s). Fontes: <URL> · <URL>
- 1. Amarre o gancho à mensagem: se o produto resolve X, o gancho é uma cena concreta de X acontecendo. Nada de imagem chamativa sem relação com o produto.
- 2. Teste de trapaça: a pessoa se sentiria enganada no minuto 5? Se sim, corte o gancho.
- 3. Em até 40 s, deixe claro: quem está na cena, qual é a dor e o que o espectador vai ver no vídeo.
- 4. Escreva 16 ou mais versões, fique com 3 e indique qual testar contra qual.

