# MySeries — especificação funcional

Documento de referência do que a app faz hoje. Atualizar sempre que o comportamento mudar
(é daqui que se parte em cada nova alteração). Última revisão: 2026-12-23.

## 1. Objetivo e contexto
- App pessoal, de um único utilizador, para gerir séries: o que já viu, o que está a ver, o que vai estrear.
- Design: menu em baixo, abas "Lista para ver" e "Brevemente", perfil com estatísticas e grelhas de posters.
- Dados do utilizador vivem no Supabase (Postgres + Auth). Metadados, pesquisa, posters e episódios vêm do TMDB
  (em `pt-PT`); a **hora** de emissão de cada episódio vem do TVmaze (o TMDB só tem o dia). Os dados históricos foram importados uma vez por um script local
  (em `local/`, fora do repo). **As datas `watched_at` dessa importação são todas do mesmo dia**
  e não refletem o hábito real — ver §5.3.

## 2. Stack e infraestrutura
- Angular 19 standalone + signals, PWA (service worker `ngsw`), SCSS global em `src/styles.scss` (tema escuro; o amarelo `--accent` é a cor de destaque:
  aba ativa, item ativo da barra de baixo, seta da temporada aberta, códigos de episódio, botões principais).
- Supabase JS v2; sessão por email + palavra-passe. RLS: tudo permitido a `authenticated`, nada a anónimos.
- TMDB API v3 com *API Read Access Token* (Bearer). Imagens: poster `w342`, backdrop `w780`, still `w300`.
- TVmaze API (sem chave, ~20 pedidos/10 s — o `TvmazeService` espaça os pedidos 550 ms e repete após 429): `lookup/shows?imdb=|thetvdb=`
  para encontrar a série a partir dos ids externos do TMDB, e `shows/{id}/episodes` para o `airstamp` (instante com fuso do canal) e, como segunda fonte,
  o título do episódio (§6).
- Deploy: push em `main` → GitHub Actions escreve `environment.ts` a partir dos *secrets* (`SUPABASE_URL`,
  `SUPABASE_ANON_KEY`, `TMDB_TOKEN`, `VAPID_PUBLIC_KEY`), `ng build --base-href /<repo>/`, copia `index.html` → `404.html`, publica em GitHub Pages.
- Identidade: ícone "ecrã com visto" (fundo amarelo `#ffd400`, televisor preto com ✓ amarelo), fonte em `public/icons/icon.svg`;
  PNGs 72–512 (maskable) + `apple-touch-icon.png` (180) + `favicon.ico` gerados a partir dele. Manifest: nome "MySeries", `theme_color`/`background_color` pretos, retrato.
- Local: `npm start` (`ng serve`); `src/environments/environment.ts` preenchido a partir do `environment.example.ts` (ignorado pelo git).
- Notificações: Web Push com chaves VAPID (pública em `environment.vapidPublicKey` / secret `VAPID_PUBLIC_KEY`; privada só nos secrets da Edge Function).
  Edge Function `supabase/functions/notify-releases` (Deno, `npm:web-push`) chamada pelo pg_cron + pg_net de 5 em 5 min com `Authorization: Bearer CRON_SECRET`
  (deploy com `--no-verify-jwt`). A função precisa de quatro segredos: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` e `CRON_SECRET`; o par de chaves
  está guardado em `local/vapid-keys.txt` (fora do repo). A chave pública tem de ser a mesma nos três sítios (função, secret do GitHub, `environment.ts`).
  Instalação passo a passo no README.

## 3. Modelo de dados (Supabase, `supabase/schema.sql`)
| Tabela | Chave | Campos relevantes |
|---|---|---|
| `shows` | `tmdb_id` | `name`, `original_name`, `poster_path`, `backdrop_path`, `overview`, `status` (texto TMDB: Returning Series / Ended / Canceled / In Production / Planned), `first_air_date`, `episode_run_time`, `genres[]`, `networks[]`, `season_posters` (jsonb `{"1": "/x.jpg"}`, poster por temporada), `followed` (default true), `favorite` (default false), `added_at`, `last_synced_at`, `tvmaze_id` (null = ainda não procurado, 0 = não existe no TVmaze) |
| `episodes` | `tmdb_id` | `show_id` → shows (cascade), `season`, `number`, `name`, `air_date`, `air_at` (instante de emissão do TVmaze; null = só se sabe o dia), `runtime`, `overview`, `still_path`; único `(show_id, season, number)` |
| `watched` | `episode_id` → episodes (cascade) | `show_id`, `watched_at` (default now) |
| `push_subscriptions` | `endpoint` | `subscription` (jsonb, `PushSubscription.toJSON()`), `created_at` — um registo por dispositivo |

`episodes.notified_at` — quando foi enviada a notificação do lançamento (null = ainda não; a migração marca todos os já lançados).

Função `release_at(air_at, air_date)`: instante em que o episódio fica disponível — `air_at` ou, se não houver, **as 00:00 de Lisboa**
do `air_date` (`at time zone 'Europe/Lisbon'`; é o Postgres que trata do UTC/UTC+1). É a única referência ao fuso no servidor.

Vistas:
- `episode_releases` — `episodes` + `release_at`. A app **lê** episódios daqui (Brevemente, página da série, ✓ de temporada) e escreve em `episodes`.
- `next_to_watch` — por série **seguida**, o primeiro episódio já lançado (`release_at <= now()`, `season > 0`) e não visto.
  Colunas: `show_id, episode_id, season, number, name, air_date, release_at, runtime, remaining` (nº de episódios lançados por ver),
  `last_watched_at` (data em que viu o último episódio da série), `last_watched_air_date` (data de emissão desse episódio).
- `releases_to_notify` — episódios de séries seguidas lançados nas últimas 24 h (`release_at` entre `now() - 1 day` e `now()`), não vistos e com
  `notified_at` null; colunas `tmdb_id, show_id, show_name, season, number, name, release_at`. Lida pela Edge Function com a service role.
- `stats` — `episodes_watched`, `minutes_watched` (runtime do episódio, senão da série, senão 45), `shows_followed`,
  `shows_favorite`, `shows_ended`, `shows_canceled`, `shows_completed` (seguidas, Ended/Canceled e sem nada por ver).

Regras gerais: temporada 0 (especiais) é ignorada em todas as listas e contagens. Alterações ao schema depois da criação
ficam em ficheiros datados em `supabase/` (ex.: `2026-10-09-next-to-watch-last-watched.sql`), a correr por ordem no SQL Editor;
o `schema.sql` é mantido também atualizado para instalação de raiz.

## 4. Conceitos
- **Seguir** (`followed`): o único estado de relação com uma série. Seguir = entra nas listas (Lista para ver, Brevemente),
  na sincronização e no Perfil a cores. Desseguir mantém a série e o histórico, mas sai das listas e fica esbatida no Perfil.
- Não existe "favorita": a coluna `favorite` ficou na BD por legado (sempre false para séries novas) e não aparece na UI.
- **Remover**: apaga a série e, por cascata, episódios e histórico (pede confirmação).
- **Estado de uma série** (`LibraryService.stateOf`), por ordem de prioridade:
  1. `pending` — tem episódios emitidos por ver (está em `next_to_watch`);
  2. `ended` — `status` Ended ou Canceled e nada por ver;
  3. `done` — tudo visto e ainda em emissão.
  Cores: pending = amarelo (`--accent`), done = verde (`--ok`), ended = roxo `#8e44ff`.

## 5. Ecrãs

### 5.1 Login (`/login`)
Email + palavra-passe (Supabase). Erro genérico "Email ou palavra-passe incorretos.". Rotas protegidas por `authGuard`
(sem sessão → `/login`). Após login → `/series`. Rota desconhecida → `/series`.

### 5.1b Nova versão
O service worker verifica atualizações ao arrancar e sempre que a app volta ao primeiro plano. Quando uma nova versão está
descarregada (`VERSION_READY`), aparece um aviso amarelo fixo acima da barra de navegação, "Há uma nova versão da app." com
botão **Atualizar** que recarrega a página. Só em produção (o service worker está desligado em `ng serve`).

### 5.2 Navegação
Barra fixa em baixo (só com sessão): **Séries** (`/series`), **Explorar** (`/explorar`), **Perfil** (`/perfil`).
Ao abrir qualquer página, se a biblioteca ainda não carregou, `loadAll()`; na página Séries corre também `syncFollowed()`.

### 5.3 Séries (`/series`) — abas sticky no topo
**Lista para ver**
1. Histórico (últimos 80 episódios vistos), do mais antigo em cima para o mais recente em baixo, cartões a 60% de opacidade; o ✓ desmarca.
2. Âncora `#first-to-watch`: ao abrir a página (e ao voltar a esta aba) o scroll é posicionado aqui, descontando a altura das abas
   sticky (segunda passagem aos 300 ms para esperar pelas imagens).
3. Episódios por ver — um cartão por série (o próximo), com `+N` quando faltam mais. Divididos em duas secções:
   - **A acompanhar** — a série cumpre uma de duas condições:
     a) viu um episódio nos últimos `RECENT_DAYS` (30) dias, considerando só `watched_at >= MIGRATION_DATE` (2026-10-09),
        porque as datas da importação inicial são todas iguais;
     b) está em dia com uma série em emissão: `last_watched_air_date` há menos de `CURRENT_AIR_DAYS` (90) dias
        e `remaining <= CURRENT_MAX_REMAINING` (3).
   - **Há algum tempo sem ver** — as restantes, incluindo séries seguidas mas nunca começadas.
   Dentro de cada secção a ordem é a da vista (`release_at` do próximo episódio, ascendente).
   Um episódio só entra aqui **quando chega a hora de lançamento** (não à meia-noite do dia, se a hora for conhecida). Com a app aberta,
   um temporizador (`scheduleReleaseCheck`, no máximo de hora a hora) recarrega as listas quando o próximo lançamento acontece.
   Se não houver nada por ver: "Tudo visto".
   O ✓ marca o episódio como visto (`watched_at = agora`) e recarrega next/histórico/stats.

Se a sincronização ao abrir tiver erros (§6), aparece por baixo das abas uma faixa vermelha "A sincronização teve erros — …" com o primeiro erro
(`LibraryService.syncError`); desaparece na abertura seguinte que corra bem.

**Brevemente**
Todos os episódios ainda não lançados (`release_at > agora`) das séries seguidas, até 200, agrupados pelo dia **em hora de Lisboa**
("quinta-feira, 29 de outubro"), do mais próximo para o mais distante; cada cartão mostra sempre a hora de Lisboa no formato `02:00h`
(`00:00h` quando o TVmaze não tem a hora, porque é a essa hora que o episódio entra na Lista para ver). Formatação com `Intl` e `timeZone: 'Europe/Lisbon'` (`shared/time.ts`), por isso a
mudança de hora (UTC ↔ UTC+1) é automática e as horas são sempre as de Lisboa mesmo com o telemóvel noutro fuso. Ao mudar para esta aba o scroll vai ao topo.
O ✓ também existe (marca como visto). Vazio: "Nada agendado".

**Cartão de episódio** (`app-episode-card`): poster da **temporada** do episódio (`season_posters`, senão o da série), nome da série em *pill* (link para a página da série), `Sxx | Exx` (+N), título (só quando o episódio tem um — §6), botão ✓.
O ✓ responde de imediato (estado otimista + vibração curta no Android + animação *pop*); a lista real atualiza quando o servidor responder.

### 5.4 Explorar (`/explorar`)
Campo de pesquisa (debounce 350 ms) sobre `search/tv` do TMDB; sem pesquisa mostra "Em alta esta semana" (`trending/tv/week`).
Grelha 3 colunas de posters com nome; ✓ verde se a série já está a ser seguida. Clique → página da série.

### 5.5 Página da série (`/serie/:id`)
- Hero com backdrop, nome, ano, estado traduzido (Em emissão / Terminada / Cancelada / Em produção / Planeada) e canais.
- Ações: se não está na biblioteca, **+ Seguir série** (`addShow`: grava série + todos os episódios de todas as temporadas e abre a aba Episódios;
  se a gravação falhar mostra um `alert` com o erro);
  se está, **A seguir ✓ / Seguir** (toggle `followed`) e **Remover**.
- Abas **Sobre** (géneros, duração, sinopse) e **Episódios** (só se a série está na biblioteca): acordeão por temporada, cada cabeçalho com
  poster da temporada (TMDB, em runtime, não guardado), "Temporada N", `vistos/emitidos` (+ "N por estrear") e seta que roda ao abrir;
  cada episódio em linha larga com imagem (`still_path`), código `S01 E01` em amarelo, título por baixo (só quando existe) e data com hora de Lisboa
  (`29 out 2026 · 21:00h`; `00:00h` quando a hora não é conhecida); episódios ainda não lançados (`release_at` no futuro) a 45% e sem ✓.
  Cada temporada com episódios emitidos tem o seu próprio ✓ no cabeçalho: verde quando todos os emitidos estão vistos; tocar marca
  todos os emitidos dessa temporada (só dessa) como vistos, ou desmarca todos se já estava completa (`setSeasonWatched`, otimista, confetis ao marcar).
  (`markUpTo`, que marca até um episódio inclusive e todos os anteriores, continua no serviço mas sem botão na UI.)

### 5.6 Perfil (`/perfil`)
- Cabeçalho com botão **Sair**.
- **Notificações** (só quando o browser suporta push, o service worker está ativo — não em `ng serve` — e há chave VAPID): cartão com botão
  **Ativar / Desativar**. Ativar pede a permissão, subscreve via `SwPush` e guarda em `push_subscriptions`; desativar apaga o registo e cancela a subscrição.
  Se a permissão foi bloqueada no browser, mostra "Bloqueadas nas definições do browser" e o botão fica desativado. Ao abrir a app, uma subscrição existente é reenviada (upsert).
  `enabled` só fica true quando o upsert em `push_subscriptions` correu bem ("Ativas neste dispositivo"); se falhar, o cartão mostra o erro a vermelho (`PushService.error`)
  e volta a oferecer Ativar — assim nunca parece ativo sem a Edge Function conhecer o dispositivo.
  Se a subscrição existente foi criada com outra chave VAPID (`options.applicationServerKey` ≠ `environment.vapidPublicKey`, depois de uma troca de chaves),
  a app apaga-a e subscreve de novo com a chave atual ao abrir, sem pedir nada (`PushService.renew`).
- Tempo total a ver séries (`d h m` a partir de `minutes_watched`) em cartão amarelo.
- Seis estatísticas: episódios vistos, séries a seguir, séries completas, terminadas, canceladas, episódios por ver (soma de `remaining`).
- **As minhas séries**: grelha de todas as séries da biblioteca com o poster mais recente de cada uma (última temporada com poster; senão o da série), cada poster com **barra de 4 px no topo** na cor do estado (§4),
  ordenadas por estado (por ver → tudo visto → terminadas) e alfabeticamente (`pt`) dentro de cada grupo; séries não seguidas a 45% de opacidade.

## 5.7 Animações e feedback
- Mudança de página: cross-fade curto (router `withViewTransitions`). Mudança de aba: o conteúdo entra com *fade-up*.
- Listas: cada item entra com *fade-up* escalonado pela posição (`--i`, máx. 12 × 28 ms).
- Botões: encolhem ligeiramente ao toque; o ✓ faz *pop* ao ficar verde. `prefers-reduced-motion` desliga as animações.
- Na página da série, marcar/desmarcar um episódio é otimista (muda logo, grava em segundo plano, sem spinner).
- **Confetis** (`shared/confetti.ts`, canvas sem dependências) quando uma temporada fica completa: ao marcar na Lista para ver o último
  episódio por ver de uma temporada (o próximo por ver passa a ser de outra temporada, ou não há), ou na página da série ao marcar o último
  episódio emitido da temporada / ✓ da temporada.

## 5.8 Notificações de lançamento
De 5 em 5 min o pg_cron chama `notify-releases`. A função lê `releases_to_notify` e `push_subscriptions`, envia a cada dispositivo uma notificação
por episódio — título = nome da série, corpo `S03 E04 já saiu — Título`, ícone da app, `tag` `ep-<id>` (não duplica) — no formato que o ngsw mostra sozinho;
tocar abre `/series` (`navigateLastFocusedOrOpen`). Depois marca `notified_at` **só nos episódios que chegaram a pelo menos um dispositivo** — sem subscrições
ou com todos os envios falhados o episódio fica por notificar e volta a tentar na corrida seguinte (dentro da janela de 24 h) — e apaga subscrições que respondam 404/410 (expiradas).
Episódios vistos antes de a função correr não são notificados. A janela de 24 h evita avalanches se a função estiver parada algum tempo.
A função só conhece os episódios que estão na BD, e quem os lá põe é a sincronização da app (§6): um episódio anunciado depois da última vez que a app
foi aberta só é notificado se a app for aberta entretanto.
A resposta JSON (`episodes, devices, sent, notified, removed, errors`) fica em `net._http_response` e serve de diagnóstico; secrets em falta ou erros de leitura
devolvem 500 com `error`. Body `{"test": true}` envia uma notificação de teste a todos os dispositivos sem tocar nos episódios. O pg_cron chama com timeout de 30 s.
Diagnóstico numa única query em `supabase/diagnostico-notificacoes.sql` e teste de envio em `supabase/testar-notificacoes.sql` (lê url/secret do `cron.job`); ver README.
No painel do Supabase vê-se o mesmo sem SQL: Edge Functions → `notify-releases` → Logs (código de cada chamada), Edge Functions → Secrets (os quatro nomes)
e Integrations → Cron (agendamento e última execução).

## 6. Sincronização com o TMDB e TVmaze (`syncFollowed`)
Ao abrir a página Séries: para cada série seguida cujo `status` não seja Ended/Canceled e com `last_synced_at` há mais de
12 h (ou nulo), **ou ainda sem `tvmaze_id`**, volta a buscar a série e todos os episódios ao TMDB e faz upsert. Na mesma passagem (e ao seguir uma série nova):
se `tvmaze_id` ainda é null, procura a série no TVmaze pelos ids externos do TMDB (IMDb, depois TVDB) e guarda o id (0 se não existir —
não volta a procurar); se existe, vai buscar os `airstamp` dos episódios e grava `air_at` nos que têm hora (emparelhados por temporada+número;
os restantes ficam a null → 00:00 de Lisboa). Falhas do TVmaze não impedem a sincronização do TMDB. Séries sem `season_posters` (anteriores à coluna)
recebem só a ficha da série. As séries que esta sincronização não toca (terminadas/canceladas ou não seguidas) recebem também só a ficha —
posters, estado — de `RECORD_REFRESH_DAYS` (7) em 7 dias, para os posters do Perfil não ficarem parados; voltar a seguir uma série põe `last_synced_at`
a null para os episódios sincronizarem na abertura seguinte. Sinal `syncing` durante o processo.
Consequência: uma data de estreia acabada de anunciar pode demorar até ~12 h a aparecer no Brevemente.

**Robustez da sincronização**: as escritas no Supabase passam por `ok()` (o supabase-js não lança exceções; sem isto um erro ficava calado).
Cada série é sincronizada num `try` próprio, das há mais tempo por sincronizar para as mais recentes; primeiro gravam-se os episódios e só depois a série
(`last_synced_at`). O primeiro erro fica em `LibraryService.syncError` e aparece numa faixa vermelha no topo da página Séries. Seguir uma série que falhe mostra um `alert`.
**Ids trocados no TMDB** (`saveEpisodes`): a tabela só aceita um episódio por `(show_id, season, number)`; quando o TMDB troca dois ids de posição (E5 ↔ E6) ou
substitui o id de um episódio, o upsert é recusado em bloco (`23505`) e a série deixava de receber episódios e nomes. Nesse caso os episódios que ocupam a posição
de outro id são tirados do caminho (`number = PARKED - number`), repete-se o upsert e um id que já não existe no TMDB passa o "visto" ao episódio que ficou no
lugar dele e é apagado. Se o segundo upsert falhar, as posições são repostas e o erro segue para a faixa.

**Nome dos episódios** (`TmdbService.episodes`, `shared/episode-name.ts`): quando um episódio não tem título em pt-PT o TMDB devolve a numeração no lugar do nome
("Episódio 3"). Nas temporadas onde isso acontece faz-se um segundo pedido em inglês (`NAME_FALLBACK_LANGUAGE`) e grava-se, por ordem: o título pt-PT, senão o
original, senão o do TVmaze (só para o mesmo SxxExx com o mesmo dia de emissão, para não misturar numerações diferentes), senão `null` —
`episodes.name` nunca guarda a numeração nem "TBA" (`GENERIC_EPISODE_NAME`). Na interface (cartões das listas e página da série) por baixo do
`S01 | E01` aparece o título só quando existe; sem título não aparece nada (deixou de haver "Sem título").
Depois da sincronização normal, `fixGenericNames` procura episódios ainda gravados com nome genérico (vistos ou por ver, de qualquer série — seguida ou não,
terminada ou não), volta a pedir essas séries inteiras e grava-as por `saveEpisodes` (resolve ids trocados) sem tocar em `air_at`; o que já não existir no TMDB
fica sem nome. Uma vez corrigido tudo, é só uma leitura vazia a cada abertura.

## 7. Constantes afináveis
Em `src/app/core/library.service.ts`: `SYNC_HOURS = 12` (séries seguidas em emissão), `RECORD_REFRESH_DAYS = 7` (ficha das restantes), `RECENT_DAYS = 30`,
`CURRENT_AIR_DAYS = 90`, `CURRENT_MAX_REMAINING = 3`, `MIGRATION_DATE = '2026-10-09'`, `RELEASE_CHECK_MAX_MS` (1 h, verificação de lançamentos com a app aberta),
`NAME_FIX_MAX_ROUNDS = 30` e `PAGE_ROWS = 1000` (correção dos nomes genéricos), `PARKED = -1 000 000` (número provisório na troca de ids).
Em `tmdb.service.ts`: `NAME_FALLBACK_LANGUAGE = 'en-US'`. Em `tvmaze.service.ts`: `MIN_GAP_MS = 550`. Em `shared/episode-name.ts`: `GENERIC_EPISODE_NAME`.
Na Edge Function: `APP_PATH = '/my-series/'`; a janela de 24 h está na vista `releases_to_notify`.

## 8. Ideias em aberto (não implementadas)
- Toggle manual "a acompanhar" por série, caso a divisão automática da Lista para ver não bata certo.
- Barra de estado também na grelha do Explorar.
- Botão para forçar atualização de uma série a partir do TMDB na página da série.
- Trocar o `CRON_SECRET` por um valor aleatório longo (o atual é fácil de adivinhar): mudar o secret da função e o `command` do trabalho no pg_cron.
- Sincronizar episódios no servidor (Edge Function agendada) para as notificações não dependerem de a app ser aberta.

## 9. Histórico de alterações
- 2026-10-08 — Projeto criado; importação inicial do histórico.
- 2026-10-09 — ✓ por temporada na página da série (marca/desmarca todos os emitidos).
- 2026-10-09 — Posters por temporada nos cartões das listas (coluna `season_posters`).
- 2026-10-09 — Animações, feedback imediato no ✓, confetis ao completar temporada, nome da série em pill.
- 2026-10-09 — Aviso de nova versão (service worker) com botão Atualizar.
- 2026-10-09 — Página da série: aba Episódios redesenhada (posters de temporada, stills, S01 E01, seta de expandir).
- 2026-10-09 — Removido o conceito de favorita (só existe seguir); Perfil com uma única grelha "As minhas séries" e estatística de episódios por ver; ✓ no Explorar para séries seguidas.
- 2026-10-09 — Ícone e nome da app (manifest, favicon, apple-touch-icon); correção YAML do workflow.
- 2026-10-09 — Barra de estado e ordenação em "Todas as séries"; Lista para ver dividida em "A acompanhar" / "Há algum tempo sem ver"
  (vista `next_to_watch` com `last_watched_at` e `last_watched_air_date`); scroll correto nas duas abas.
- 2026-10-13 — Correção: barra de estado dos posters deixava de ficar por baixo do menu inferior ao fazer scroll (`.tabbar` sem z-index).
- 2026-10-14 — Hora de lançamento dos episódios (TVmaze → `episodes.air_at`, `shows.tvmaze_id`; função `release_at` e vista `episode_releases`;
  `next_to_watch`/`stats` por instante em vez de dia). Lista para ver só a partir da hora; Brevemente e página da série mostram a hora de Lisboa.
  Correr `supabase/2026-10-14-hora-de-lancamento.sql`.
- 2026-10-15 — Hora mostrada sempre, no formato `00:00h` (também quando é a meia-noite por omissão); séries sem `tvmaze_id` sincronizam logo.
- 2026-10-19 — Notificações push quando um episódio sai (tabela `push_subscriptions`, `episodes.notified_at`, vista `releases_to_notify`, Edge Function
  `notify-releases` + pg_cron, `PushService` e cartão Notificações no Perfil). Correr os dois SQL de 2026-10-19 e seguir o README para o deploy da função.
- 2026-10-23 — Notificações mais robustas: a app só dá a subscrição como ativa depois de gravada no Supabase (e mostra o erro se falhar); a Edge Function só marca
  `notified_at` quando o envio chegou a um dispositivo, devolve erros/contagens na resposta e aceita `{"test": true}`; timeout do pg_net a 30 s;
  `supabase/diagnostico-notificacoes.sql` com as perguntas pela ordem da cadeia. Voltar a fazer deploy da função e (se houver timeouts) correr o SQL do cron.
- 2026-11-16 — Nome real dos episódios: título pt-PT, senão o original em inglês, senão nada (nunca "Episódio 3"); correção automática dos nomes já gravados
  ao abrir a app. Sem alterações ao schema.
- 2026-11-17 — Sincronização deixa de falhar em silêncio: descobriu-se que a coluna `shows.season_posters` nunca tinha sido criada na BD (o update da série dava 400,
  `last_synced_at` nunca avançava e todas as séries eram sincronizadas de novo em cada abertura) e que Chicago Med / Chicago P.D. estavam bloqueadas por uma troca de
  ids no TMDB. Erros visíveis (`ok()`, `syncError`), `saveEpisodes` resolve trocas de ids, TVmaze como segunda fonte do título. Correr `2026-10-09-season-posters.sql`.
- 2026-11-17 — Perfil → As minhas séries mostra o poster mais recente de cada série (o da última temporada com poster, `LibraryService.latestPoster`);
  a ficha das séries terminadas/não seguidas passa a ser atualizada de 7 em 7 dias. Sem alterações ao schema.
- 2026-12-23 — Notificações: a causa de nunca terem chegado era a função não ter os segredos `VAPID_PRIVATE_KEY` e `VAPID_SUBJECT` (respondia 500 a todas as
  chamadas do cron). Par de chaves novo (guardado em `local/vapid-keys.txt`), renovação automática da subscrição quando a chave muda, cron com timeout de 30 s.
