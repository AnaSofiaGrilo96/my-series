# MySeries

App pessoal (PWA, Angular 19) para gerir séries: o que já vi, o que estou a ver e o que vai estrear.
Dados próprios no Supabase; metadados, pesquisa e episódios vêm do TMDB; a hora de emissão vem do TVmaze.

## Estrutura
- `supabase/schema.sql` — tabelas `shows`, `episodes`, `watched` + vistas `next_to_watch` e `stats`. Correr uma vez.
  Alterações posteriores ao schema ficam em ficheiros datados na mesma pasta (ex.: `2026-10-09-next-to-watch-last-watched.sql`), a correr por ordem.
- `src/app/core` — `supabase.service` (auth), `tmdb.service` (API), `tvmaze.service` (hora de emissão), `library.service` (listas, vistos, sincronização), `push.service` (notificações).
- `supabase/functions/notify-releases` — Edge Function que envia as notificações push (chamada pelo pg_cron de 5 em 5 min).
- `src/app/pages` — `series` (Lista para ver / Brevemente), `explorar` (pesquisa + detalhe da série), `perfil` (estatísticas e grelha das séries), `login`.
- `local/` — scripts locais (migração). **Não vai para o repo.**
- `.github/workflows/deploy.yml` — build e deploy automático para GitHub Pages (chaves vêm dos *secrets*).

## Como funciona
- Ao abrir, `syncFollowed()` atualiza os episódios das séries seguidas ainda em emissão (no máximo de 12 em 12 h).
- **Lista para ver**: histórico (mais antigo em cima) → âncora → próximo episódio por ver de cada série (com `+N` restantes). O scroll abre na âncora, logo abaixo das abas (que são *sticky*).
  Os episódios por ver estão divididos em duas secções:
  - **A acompanhar** — viu um episódio da série nos últimos `RECENT_DAYS` (30) dias, contando só visualizações feitas na app depois de `MIGRATION_DATE`
    (as da importação inicial têm todas a mesma data e não dizem nada sobre o hábito); **ou** está em dia com uma série em emissão: o último episódio visto
    foi emitido há menos de `CURRENT_AIR_DAYS` (90) dias e faltam no máximo `CURRENT_MAX_REMAINING` (3). Constantes em `library.service.ts`.
  - **Há algum tempo sem ver** — as restantes (incluindo séries seguidas mas nunca começadas).
  A vista `next_to_watch` fornece `last_watched_at` e `last_watched_air_date` para este cálculo.
- **Brevemente**: todos os episódios futuros das séries seguidas, agrupados por dia, da data mais próxima para a mais distante. Ao mudar de aba o scroll é reposto (Brevemente no topo; Lista na âncora).
- **Estado de uma série** (`LibraryService.stateOf`): `pending` (há episódios emitidos por ver) → `ended` (terminada/cancelada, nada por ver) → `done` (tudo visto, ainda em emissão). Por esta ordem de prioridade.
- **Perfil → As minhas séries**: mostra o poster mais recente de cada série (o da última temporada que tem poster; senão o da série). Cada poster tem uma barra no topo com a cor do estado — amarelo = por ver, verde = tudo visto, roxo = terminada — e a grelha está ordenada por estado (por ver → tudo visto → terminadas), alfabeticamente dentro de cada grupo.
- **Seguir** = aparece nas listas e no Perfil a cores; desseguir mantém o histórico mas tira a série das listas. Não há favoritas.
- **Nome dos episódios**: por baixo do `S01 | E01` aparece o título oficial — em pt-PT se o TMDB o tiver, senão o original em inglês, senão o do TVmaze; se o episódio não tem
  título não aparece nada (nunca "Episódio 3"). Os nomes genéricos já gravados são corrigidos sozinhos ao abrir a app (`LibraryService.fixGenericNames`).
- **Erros de sincronização**: se o Supabase recusar uma escrita ou o TMDB falhar, aparece uma faixa vermelha no topo da página Séries com o erro (antes ficava calado).
  Uma série com erro não impede as outras; trocas de ids de episódios no TMDB são resolvidas sozinhas (`LibraryService.saveEpisodes`).
- **Notificações**: Perfil → Ativar guarda a subscrição Web Push deste dispositivo em `push_subscriptions`. De 5 em 5 min o pg_cron chama a Edge Function
  `notify-releases`, que envia "Série — S03 E04 já saiu" por cada episódio lançado nas últimas 24 h (vista `releases_to_notify`) e marca `episodes.notified_at`
  só nos episódios que chegaram a algum dispositivo (os outros voltam a tentar na corrida seguinte). O service worker do Angular mostra a notificação; tocar abre a Lista para ver.
  O cartão no Perfil só diz "Ativas" quando a subscrição ficou mesmo guardada no Supabase; se a gravação falhar mostra o erro.

## Instalar as notificações (uma vez)
1. Chaves VAPID: estão em `local/vapid-keys.txt` (fora do repo), já no formato `NOME=valor`. Para gerar um par novo: `npx web-push generate-vapid-keys`.
2. Secrets no GitHub (Settings → Secrets → Actions): `VAPID_PUBLIC_KEY` (a chave pública). Localmente, a mesma em `environment.ts` (`vapidPublicKey`).
3. A função precisa de **quatro** segredos — `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` (um `mailto:` ou o URL da app) e `CRON_SECRET`.
   No painel do Supabase (Edge Functions → Secrets) pode colar-se o conteúdo de `local/vapid-keys.txt` de uma vez; ou pelo CLI:
   ```
   supabase secrets set VAPID_PUBLIC_KEY=... VAPID_PRIVATE_KEY=... VAPID_SUBJECT=https://... CRON_SECRET=<uma string aleatória longa>
   supabase functions deploy notify-releases --no-verify-jwt
   ```
   Confirmar na lista de segredos que ficaram os quatro: de 19/10 a 23/12/2026 faltaram a chave privada e o subject e a função respondia sempre 500.
   Trocar de par de chaves: mudar os três sítios (Supabase, GitHub, `environment.ts`) e publicar; cada dispositivo renova a subscrição sozinho ao abrir a app
   (`PushService.renew`), porque uma subscrição só aceita envios assinados com a chave com que foi criada.
4. SQL Editor: correr `supabase/2026-10-19-notificacoes.sql` e depois `supabase/2026-10-19-notificacoes-cron.sql` (substituir `<PROJECT_REF>` e `<CRON_SECRET>`).
5. Na app (versão publicada, no telemóvel): Perfil → Notificações → **Ativar** e aceitar a permissão. No iPhone a app tem de estar instalada no ecrã inicial.
6. Testar sem esperar por um lançamento: correr `supabase/testar-notificacoes.sql` no SQL Editor (vai buscar o URL e o secret ao trabalho do cron, não há nada a
   substituir) — envia uma notificação de teste a todos os dispositivos registados, sem mexer nos episódios. A resposta da função (quantos dispositivos, `sent`, erros)
   aparece ~10 s depois no passo 4 do diagnóstico.

## Se as notificações não chegarem
Correr `supabase/diagnostico-notificacoes.sql` no SQL Editor (só leituras): sai uma única tabela com um passo por linha, pela ordem da cadeia — dispositivos registados →
cron agendado → cron a correr → resposta da função → episódios lançados → o que falta notificar. O primeiro passo vazio ou com erro aponta a causa (o cabeçalho do ficheiro
diz o que significa cada resultado; o secret sai tapado, por isso o resultado pode ser copiado para o Claude). Depois de corrigir, `testar-notificacoes.sql` confirma a entrega.

## Correr localmente
```
npm install
cp src/environments/environment.example.ts src/environments/environment.ts   # e preencher
npm start
```
