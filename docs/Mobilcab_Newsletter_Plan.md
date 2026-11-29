# Plan newsletter — noutăți Mobilcab

Document de lucru pentru implementare ulterioară. Newsletter lunar pentru lista de noutăți (separat de comunicarea cu Partenerii Fondatori).

## Scop

Un email lunar, scurt și util, care spune ce e nou, de ce s-a ales așa, ce urmează, și cere o singură acțiune clară. Ton prietenos, nu corporatist.

## Cum se diferențiază abonații noi de cei vechi

Newsletterul lunar este **broadcast**, nu o secvență drip pe vârstă de abonat.

- **Welcome** (confirmare + emailul de bun venit la adăugarea pe listă): o dată per persoană, indiferent când se înscrie — orientare, nu arhivă de ediții.
- **Ediția lunară:** campanie către **toată** lista Noutăți la data trimiterii. Cine se înscrie azi și cine se înscrie peste un an primesc **următoarea** ediție din calendar, nu newsletterele pe care le-au primit deja ceilalți.
- **„Lunile 1–6”** de mai jos sunt **calendar editorial al produsului** (teme pe luna X de la startul ritmului), nu „capitolul 1–6” pe care îl parcurge fiecare contact. Un abonat nou nu reia Luna 1–5; intră în fluxul curent.
- Conținut vechi util rămâne pe site / blog / FAQ; în newsletter se poate pune cel mult o linie „dacă ești nou, începe aici”, nu re-trimiterea arhivei.

## Frecvență

- **Un email principal pe lună**, trimis **marți dimineața**.
- **Un al doilea email scurt** doar pentru:
  - lansări urgente, sau
  - probleme rezolvate care merită anunțate imediat.
- Nimic în plus: nu există ediții „de umplutură” și nu se trece la ritm săptămânal pe acest canal.

## Structura fiecărui email principal

1. **Subiect** — cu o promisiune concretă (cititorul știe ce câștigă dacă deschide).
2. **3–4 paragrafe scurte**:
   - ce e nou, cu un rezultat sau un număr;
   - context scurt: de ce s-a făcut alegerea;
   - ce urmează.
3. **Un singur call to action clar.**
4. **Fără** liste de cinci linkuri.
5. **Fără** atașamente.
6. **Ton** prietenos, nu corporatist.

## Conținut pe primele șase luni

### Luna 1

Conținutul ediției principale:

- un caz de utilizare real sau un testimonial timpuriu;
- o întrebare sau o cerere frecventă deja rezolvată;
- un semnal de direcție: ce se construiește.

Restul lunii: dacă e nevoie, o **ediție scurtă de follow-up doar cu noutăți** (nu o a doua ediție lungă).

### Luna 2

- o funcționalitate livrată, cu un exemplu concret de folosire;
- un număr de creștere;
- o notă personală: o decizie grea sau o lecție dintr-o greșeală.

### Lunile 3–4

- actualizare de roadmap: ce s-a mișcat și ce a rămas pe loc;
- o analiză scurtă a ce a funcționat și ce nu, cu numere.

### Luna 5

- o poveste mai lungă de client: început, obstacol, rezultat.

### Luna 6

- recapitulare de jumătate de an: unde eram, unde suntem, ce urmează.

## Îmbunătățire: canal ușor de răspuns

Fiecare ediție (sau fluxul aferent) include:

- un canal de răspuns ușor (reply la email), **sau**
- un formular scurt de feedback pe o singură linie.

Scopul: cititorul să poată reacționa fără fricțiune; răspunsurile alimentează măsura de engagement, nu doar open/click.

## Măsurare

| Metrică | Stare în proiect (la data planului) |
|---|---|
| **Open rate** | Disponibilă platform-side în Brevo (privacy + README: Brevo vede deschiderile). Nu există pixel custom în repo. |
| **Click rate** | Disponibilă platform-side în Brevo. Nu există pipeline custom de click tracking în repo. |
| **Replies** | De măsurat (cine răspunde și la ce). **Reply tracking lipsește din repo** — de implementat odată cu canalul de reply / formularul pe o linie. |

La implementare:

- open și click se citesc din Brevo;
- reply-urile se evidențiază separat (inbox dedicat, etichetă, sau formular), până există un tracking explicit în proiect.

## Relația cu alte canale

| Canal | Rol |
|---|---|
| Newsletter noutăți (acest plan) | Email lunar de produs pentru lista de noutăți |
| Follow-up activare ziua 3 | Email one-shot per cont din app ([Mobilcab_Activation_Followup_Plan.md](./Mobilcab_Activation_Followup_Plan.md)); nu e broadcast pe Noutăți |
| Comunicare Partener Fondator | Ritm de transparență separat; nu se amestecă conținutul |
| Al doilea email din lună | Doar lansări urgente sau probleme rezolvate |

## Checklist pentru implementare ulterioară

- [ ] Trimitere marți dimineața, o ediție principală pe lună.
- [ ] Șablon: subiect cu promisiune concretă → 3–4 paragrafe → un CTA → fără liste lungi de linkuri, fără atașamente.
- [ ] Regulă: al doilea email doar pentru lansări urgente sau probleme rezolvate.
- [ ] Canal de reply ușor sau formular pe o linie de feedback.
- [ ] Calendar conținut luni 1–6 = teme pe lună de produs (broadcast); abonații noi primesc următoarea ediție, nu arhiva (welcome separat).
- [ ] Open/click din Brevo; evidență separată pentru reply-uri până există tracking în repo.
- [ ] Separare clară față de lista și ritmul Partener Fondator.
