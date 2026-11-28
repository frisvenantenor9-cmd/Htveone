# HTEV — Etap 2, 3, 4 (entèvyou IA, imel, Google Meet)

## A. Baz done
SQL Editor > egzekite `supabase/schema2.sql` (apre schema.sql etap 1).

## B. Kle sekrè (Supabase > Edge Functions > Secrets, oswa `supabase secrets set`)
- OPENAI_API_KEY  (platform.openai.com > API keys; li peye selon itilizasyon)
- OPENAI_MODEL    (opsyonèl, default gpt-4o-mini)
- RESEND_API_KEY  (resend.com > API Keys)
- RESEND_FROM     (egz: "HTEV <rezilta@domen-ou.com>"; ou dwe verifye domèn nan nan Resend.
                   San domèn verifye, Resend sèlman voye bay pwopriyetè kont lan.)
- GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, GOOGLE_REFRESH_TOKEN
  (Google Cloud: kreye pwojè > aktive Google Calendar API > OAuth client "Web" >
   jwenn refresh token ak scope https://www.googleapis.com/auth/calendar.events
   avèk kont Google ofisyèl HTEV a, pa egzanp nan OAuth Playground.)
SUPABASE_URL ak SUPABASE_SERVICE_ROLE_KEY disponib otomatikman nan fonksyon yo. Yo PA janm antre nan `public/`.

## C. Deplwaye fonksyon yo (Supabase CLI sou òdinatè)
    supabase login
    supabase link --project-ref <REF>
    supabase functions deploy register
    supabase functions deploy interview
    supabase functions deploy approve-debate

## D. Teste an premye (obligatwa anvan lansman)
1. Enskri sou sit la > entèvyou a kòmanse > reponn 8 kesyon > verifye imel la.
2. /admin.html: wè nòt la ak rapò a.
3. Voye yon demann deba > Apwouve > verifye evènman Google Calendar ak lyen Meet la.
