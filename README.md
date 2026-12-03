# Pacote de migração Grok Bot → outra ferramenta (OpenBot)

Exportação **somente leitura**, gerada em **2026-12-03 11:18 America/Sao_Paulo**. Nada foi alterado, apagado ou movido nos bots, rotinas, skills ou memória de origem.

Este zip serve para você **recriar** os agentes em outra ferramenta, colando prompts, skills e fatos. Não é um import automático do OpenBot (não existe exportação direta).

## O que vem no pacote

| Pasta / arquivo | Conteúdo |
|---|---|
| `README.md` | Este guia |
| `bots.json` | Os mesmos dados em JSON (prompts, rotinas, metadados) |
| `bots/<slug>.md` | Um arquivo por bot, com o prompt a colar |
| `skills/<slug>/` | 53 skills do usuário, copiadas como estão (54 arquivos; a skill `fanpage-avatar-video-production` traz também `KB_MODELAGEM.md`) |
| `memoria/` | Fatos compartilhados: perfil, regras, clientes/pessoas, projetos e notas de rotinas |

## Como recriar na outra ferramenta

1. Crie um bot por vez, na ordem sugerida: **Alfred primeiro** (canal único com você), depois Ferramenteiro, Produtor, dr eggbot, Copy Chief, Garimpeiro de Kits, Aquecedor e Gestor de Directs.
2. Cole o bloco «Prompt / descrição» de `bots/<slug>.md` no campo de instrução/sistema do bot novo.
3. Importe ou cole as skills de `skills/` como procedimentos reutilizáveis. Se a ferramenta não tiver skills, anexe os `SKILL.md` relevantes ao prompt do bot que as usa, ou a uma base de conhecimento compartilhada.
4. Grave a memória de `memoria/` na base de fatos/conhecimento da ferramenta (perfil + regras no bot principal; clientes e projetos acessíveis a quem for trabalhar neles).
5. Recrie as rotinas no agendador **de lá**, com o texto de `memoria/rotinas.md`. Confira no painel do Grok Bot quais das 5 pausadas ainda existem antes de copiá-las.
6. Reconecte as ferramentas manualmente (lista abaixo). **Não há tokens neste pacote.**
7. Faça um teste curto com o Alfred (uma decisão em 2 opções, sem ação externa) antes de ligar rotinas.

### Alfred · CEO - Braço Direito
- Cole o prompt de `bots/alfred.md`.
- Carregue `memoria/perfil.md` e `memoria/regras-de-comportamento.md` como memória/regras.
- Recrie o lembrete do GoHighLevel (18/12/2026, 9h, America/Sao_Paulo, uma vez só, sem mexer na conta), se a data ainda fizer sentido.
- Só o Alfred deve falar com você; os outros reportam a ele.

### Produtor
- O prompt salvo é só «Conteúdo - Marketing e Criação». Complete na ferramenta nova com o papel que você quiser, ou deixe curto e apoie-se nas skills de produção/vídeo.
- Skills típicas: `fanpage-avatar-video-production`, `variacoes-de-video-por-edicao`, `revisor-de-video-avatar`, `dtc-organico-criar-fanpage-eua`.

### Ferramenteiro
- O prompt salvo é só «CTO - Tecnologia e Segurança». Complete se quiser; as regras de PR, produção só leitura e «nunca imprimir credencial» estão em `memoria/regras-de-comportamento.md`.

### Copy Chief
- Cole o prompt completo de `bots/copy-chief.md`.
- Skills típicas: `revis-o-de-copy`, `produ-o-de-copy`, `revisao-em-voz-alta`, `titulo-e-oferta-ogilvy`, `gancho-relevante-40-segundos`, e as demais de copy.

### Garimpeiro de Kits
- Cole o prompt completo de `bots/garimpeiro-de-kits.md`.

### Aquecedor · Aquecimento de Fanpages
- Cole o prompt completo de `bots/aquecedor.md`.
- Skill típica: `dtc-organico-aquecer-fanpage`.

### Gestor de Directs
- Cole o prompt completo de `bots/gestor-de-directs.md`.
- Confira as keywords de automação em `memoria/projetos.md` (ex.: CinnaShield = Energy).

### dr eggbot
- Cole o prompt de `bots/dr-eggbot.md` (392 caracteres).

## Conexões para reconectar manualmente

Nenhum login, token, senha, chave de API, `.env` ou dado de cofre foi exportado. Na ferramenta nova, conecte de novo, com as contas do Felipe:

- **Gmail** (conta pessoal e a outra conta Gmail conectada)
- **Google Drive** (conta pessoal e a outra conta Drive)
- **Google Calendar**
- **Notion** (conta pessoal; o Board de Decisões está descrito em `memoria/projetos.md`, sem tokens)
- **X (Twitter)**
- **Vercel**
- **Supabase**
- **ElevenLabs**
- **GitHub** e **Cursor Origin**, se a nova ferramenta tiver conector equivalente
- **Stripe** (o conector nesta conta estava com sessão encerrada; é preciso entrar de novo)
- **Finance / xAI**, se ainda for usar (conector nesta conta estava sem login)
- **Meta / Graph API:** os tokens de system-user ficam no `.env` de cada pasta de cliente em `C:\Users\amant\Desktop\Claude_Work`. Reconecte por cliente, só como variável de ambiente, **sem colar o token em prompt, skill ou chat**. Nunca misture tokens entre clientes.
- **H&W Affiliate (hwaffiliate.com):** o acesso, quando existe, é pelo login do cofre. Não foi exportado. Reconecte no cofre/vault da ferramenta nova, nunca em texto.
- **GoHighLevel:** trabalho só via API, nunca pelo navegador. Reconecte a API com credencial no cofre.
- **WhatsApp / Evolution API + n8n (self-hosted):** a memória cita o host `api.adapte-c.com` e a automação Notion → n8n → grupo de WhatsApp do cliente. Reconecte essas contas; não há tokens aqui.
- **Stape, GTM, Meta CAPI, Pagar.me, Hotmart/Guru, ManyChat, Typebot, Greenn, Circle, Stripe (e-books):** entram quando o projeto precisar; também sem credencial neste pacote.

## O que não entrou / o que não deu para ler

- Histórico completo das conversas (só se usou transcript se necessário; neste box as conversas dos outros bots não estavam acessíveis a este subagente).
- O texto **exato** das rotinas no servidor (pastas `automations/` vazias; 5 rotinas pausadas sem ids confirmados; o lembrete do GHL foi reconstruído).
- 1 fato de `/bot/rules` (o índice tinha 25; 24 foram lidos).
- Memória própria dos 7 bots especialistas (não havia biblioteca legível além da memória compartilhada).
- Prompts longos de **Produtor** e **Ferramenteiro** (o `profile.json` só tem o título curto).
- Credenciais, tokens, senhas, chaves, conteúdos de `.env`, cookies, cofre/vault, `box-secrets` e chaves internas de banco.
- Pastas de cliente no PC (`C:\Users\amant\Desktop\Claude_Work`), inclusive `_SENSIVEL - Credenciais e Certificados` e `dtc-second-brain\08-credenciais` — **não abertas e não copiadas**.
- Anexos binários (vídeos, imagens, zips de trabalho) e ligações de voz.
- Skills de plataforma/gerenciadas (viagens, compras, etc.) — só as 53 skills **do usuário**.
- A rotina já apagada de monitor de passagens.

## Regras operacionais que devem ir para o ambiente novo

Além dos fatos em `memoria/`, estas regras valem no dia a dia e precisam ser regravadas (algumas já estão no prompt do Alfred ou em `/bot/rules`):

- Pastas de cliente: não apagar, mover ou modificar nada — apenas ler e relatar.
- Nunca imprimir credenciais nem misturá-las entre clientes.
- Nada é enviado, publicado, comprado ou alterado sem OK literal para aquela ação.
- Tokens Meta só como variável de ambiente, do `.env` daquele cliente.
- Não abrir pastas de credenciais (`_SENSIVEL` e `08-credenciais`).
- No DTC Second Brain, não bloquear conteúdo por disclaimer.
- Horário de silêncio: 22:00–06:00 America/Sao_Paulo, salvo urgência.
- Decisão em 2 opções, com recomendação em uma linha; uma decisão por mensagem.
- Sensibilidade a custo de uso: só fazer o que for pedido, sem disparar sozinho cadeias multi-bot.

## Contagens

- **8 bots** (Alfred com prompt completo; 5 especialistas com prompt longo; Produtor e Ferramenteiro só com título curto; dr eggbot com prompt médio).
- **53 skills** do usuário (54 arquivos).
- **Rotinas:** 1 ativa reconstruída no Alfred; 5 pausadas não lidas item a item; 0 nos outros bots (neste box).
- **Memória:** 70 fatos (24 perfil + 24 regras + 14 world + 8 workstreams). 1 fato de regras não recuperado.
- **Segredos:** nenhum token ou credencial incluído. Onde um padrão de segredo aparecesse, o texto teria sido trocado por `[REMOVIDO]`.
