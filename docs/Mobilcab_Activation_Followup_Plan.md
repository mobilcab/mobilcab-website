# Plan follow-up activare — feedback one-tap

Document de lucru și sursă de adevăr editorială. Primul email din secvență: automat la **+3 zile** după crearea contului, personalizat pe stadiul din funnel, cu răspuns prin **un click**. „Ziua 3” e doar momentul primului mesaj, nu numele canalului.

Separat de newsletterul lunar ([Mobilcab_Newsletter_Plan.md](./Mobilcab_Newsletter_Plan.md)) și de ritmul Partener Fondator ([Mobilcab_Founding_Partner_Communication_Plan.md](./Mobilcab_Founding_Partner_Communication_Plan.md)).

Panou admin în app: **Feedback din follow-up** (nu „ziua 3”).

## Scop

Aflăm unde s-au oprit utilizatorii noi, de ce au instalat / creat contul, și ce i-a blocat — cu fricțiune minimă.

**Implementat acum:** touch 1 (+3 zile) + **re-check la 30 de zile după răspuns** dacă stadiul e la fel/mai jos (max 1 / trimestru; tăcere după re-check → stop). Reminder-urile touch 2–3 (fără răspuns) rămân pe roadmap.

## Ce e și ce nu e

| Canal | Rol |
|---|---|
| Newsletter noutăți | Broadcast lunar pe lista Brevo **Noutăți** |
| Comunicare Partener Fondator | Transparență FP, ritm separat |
| **Acest plan** | Email produs către **conturi din app**, la +3 zile, via outbox Neon → Brevo transactional |

T0 = **crearea contului** (app în browser; „descărcat” = cont / prim acces, nu install nativ).

## Funnel (stadiu maxim)

Aliniat la tracking-ul M1 din app (Umami + persistență Neon per user):

`app_opened` → `project_created` → `part_added` → `cutlist_viewed` → `export_attempted`

(`cabinet_added` în limbaj informal = **`part_added`**.)

Umami rămâne pentru agregat; **stadiul din Neon** decide varianta de email.

Dacă nu există evenimente înregistrate până la trimitere, varianta e **`app_opened`**.

## Cadence (cât de des / când ne oprim)

Publicul (producători / ateliere) tolerează puțin spam. Regula fixată pentru acest canal:

| Touch | Când | Condiție |
|---|---|---|
| **1** (acum) | +3 zile de la cont | Toți eligibili (consent); personalizat pe stadiu |
| **2** | +10–14 zile de la cont (~1 săptămână după #1) | Doar dacă **nu** au răspuns one-tap și **nu** au avansat în funnel (ex. încă sub `export_attempted`) |
| **3** | +21–28 zile | La fel: tăcere + stadiu încă jos |

**Maxim 3 emailuri de follow-up pe cont** pe acest canal. Apoi **stop** pe outreach de activare — rămân doar newsletterul lunar (dacă e pe listă) și mesajele tranzacționale.

- **Nu** săptămânal la nesfârșit. Un reminder pe săptămână, de cel mult două ori după primul mesaj.
- Dacă răspund (orice motiv one-tap) → **oprim** secvența v1 (touch 1–3); eventual un mesaj **uman**, nu automat.
- Dacă avansează în funnel (ex. ajung la export) → **oprim** reminder-urile de „unde te-ai oprit”.
- Dacă se dezabonează / withdraw marketing → **oprim** imediat.
- Între touch-uri: **≥ 7 zile**. Sub asta e prea agresiv pentru atelier.

### După ce au răspuns — când îi mai verificăm

Răspunsul închide secvența scurtă. Re-check = **alt ciclu**, nu continuare imediată.

1. **Urmărim stadiul în Neon** (fără email): dacă au avansat față de stadiul de la răspuns → nu mai întrebăm „unde te-ai oprit”.
2. **Re-întrebare automată** (one-tap, alt unghi: „încă ești aici?”) doar dacă **după 30 de zile** de la răspuns stadiul e **la fel sau mai jos**, și nu au mai răspuns între timp.
3. Maxim **încă 1** astfel de check post-răspuns pe trimestru; dacă iar tăcere → stop pe outreach de activare până la contact uman sau newsletter.
4. Dacă motivul a fost blocaj concret (`cant_find_*`, `stuck_on_dims`, etc.) → în primele zile merită **mesaj uman / fix**, nu un al doilea survey automat.

## Eligibilitate (v1)

- Cont creat acum **≥ 72 ore** și **≤ 14 zile** (fereastra prinde cohorta recentă fără a maila conturi vechi la deploy).
- Email verificat.
- `marketing_consent.status = confirmed` (GDPR: cerem feedback pe canal de marketing).
- Nu a mai primit / nu e deja în coadă pentru acest email (`day3_queued_at` null).

## Structura emailului

1. **Subiect** — promisiune concretă pe stadiu.
2. **3–5 propoziții** — ce am observat (fără judecată), o întrebare.
3. **Motive one-tap** — fiecare motiv = link distinct către landing.
4. **Fără** liste lungi de alte linkuri; **fără** atașamente.
5. Ton fondator, prietenos; semnătură Fineas & Ștefan.
6. Footer: de ce primesc emailul + cum se dezabonează (preferințe cont / marketing).

## Variante (RO — EN în implementare)

### `app_opened` (sau fără evenimente)

- **Subiect:** Ai deschis Mobilcab — unde te-ai oprit?
- **Unghi:** Ai intrat, dar nu ai salvat încă un proiect al tău.
- **Motive:** `didnt_know_where` · `just_looking` · `no_time` · `looking_for_something_else` · `other`

### `project_created`

- **Subiect:** Ai proiectul — ce te-a oprit la următorul pas?
- **Unghi:** Următorul pas e o piesă (corp).
- **Motive:** `cant_add_part` · `demo_confused` · `waiting_feature` · `exploring_ok` · `other`

### `part_added`

- **Subiect:** Ai piese în proiect — ai ajuns la Debitare?
- **Unghi:** Lista de debitare e următorul pas util.
- **Motive:** `cant_find_cutlist` · `no_need_cutlist_yet` · `stuck_on_dims` · `all_ok` · `other`

### `cutlist_viewed`

- **Subiect:** Ai văzut lista — ai exportat CSV / .mcab?
- **Unghi:** Exportul e pasul care duce lista în fluxul tău.
- **Motive:** `no_need_csv` · `dont_trust_numbers` · `cant_find_export` · `all_ok` · `other`

### `export_attempted`

- **Subiect:** Ai ajuns la export — cum ți s-a părut?
- **Unghi:** Impresie scurtă după primul export.
- **Motive:** `works_well` · `missing_features` · `ui_hard` · `curiosity` · `other`

## Landing one-tap

URL tip: `{APP_ORIGIN}/…/activation-day3/feedback?token=…&reason=…`

- Un click salvează `stage` × `reason` (și user-ul din token).
- Pagină „Mulțumim”; câmp liber **opțional** după alegere.
- Fără login pe landing (token semnat / hash în DB).

## Măsurare

| Metrică | Cum |
|---|---|
| Trimise / delivery | Brevo tags `activation-day3` |
| Răspunsuri | Rânduri în `activation_day3_feedback` — **metrica principală** |
| Distribuție | `stage` × `reason` |
| Open / click Brevo | Secundar; Umami funnel rămâne agregat |

## Relația cu alte canale

Nu se amestecă conținutul cu newsletterul lunar sau cu actualizările FP. Nu se adaugă contactul pe lista Noutăți doar pentru acest flow (consent-ul de marketing e deja confirmat separat).

## Checklist implementare

- [x] Doc editorial (acest fișier).
- [x] Tabel stadiu + feedback + token; RPC `bump_activation_stage` (`mobilcab-cad` migration `0018`).
- [x] Sync stadiu din aceleași call sites ca analytics (`AnalyticsService` → Neon).
- [x] Kind outbox `activation_day3` + template RO/EN pe variantă.
- [x] Enqueue din cron `/drain-outbox` (≥72h, consent, fereastră 14 zile).
- [x] Landing one-tap + mulțumire + notă opțională (`GET/POST /activation-day3/feedback`).
- [x] Tags Brevo `activation-day3`; evidență răspunsuri în Neon.
