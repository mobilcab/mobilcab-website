---
title: "Proiectare bucătărie 3D cu listă de debitare, din browser"
description: "Program de proiectare bucătării 3D: corpuri parametrice, listă de debitare din același model, export CSV. Ce e gata acum în Mobilcab — și ce rămâne pe Plan (nesting, CNC)."
date: "2026-11-29"
published: true
---

Cauți un **program de proiectare bucătării** sau **proiectare bucătărie 3D** cu listă de piese pentru atelier? Pe SERP apar CAD-uri desktop scumpe, unelte de nesting și aplicații browser. Întrebarea utilă e: vrei o poză pentru client, sau o **listă de debitare** din același model?

## Ce înseamnă „bucătărie 3D + debitare”

1. Modelezi corpurile (bază, suspendate, colț, coloane) la cote reale.
2. Schimbi o lățime — piesele și cantul se recalculează.
3. Scoți **lista de debitare** (material, L×l, bucăți, fibră, cant) pentru depozit sau fierăstrău.
4. (Mai târziu) nesting pe placă și fișier CNC — dacă produsul le are.

Fără pasul 3, 3D-ul e showroom. Fără pasul 1–2, nesting-ul doar optimizează cote introduse de mână.

## Ce face Mobilcab acum

[Mobilcab](https://mobilcab.com/ro/) rulează în **browser**, pe laptop:

- proiectare 3D parametrică (inclusiv colț, sertare, blaturi pe demo)
- **Debitare**: listă live din model
- export CSV pe layout-uri **JQ / Darel / Salice** și **CSV pentru nesting** către RomCut / OptimCut / DebOptim
- **Deviz & Ofertă** din aceleași numere

Nesting-ul pe placă *în* aplicație și exportul CNC sunt pe [Plan](/ro/roadmap/) — etape ulterioare. Până atunci croiești cu uneltele pe care le ai, din CSV.

## Cum începi în 15 minute

1. Cont + proiect (sau **Fișier → Demo** / seed după login).
2. Ajustezi cotele bucătăriei.
3. Deschizi Debitare → verifici lista → export.
4. Opțional: Deviz & Ofertă pentru client.

Pași detaliați: [prima sesiune](/ro/blog/prima-sesiune-in-mobilcab/) și [de la proiect la listă](/ro/blog/de-la-proiect-la-lista-de-debitare/). Ce trebuie pe o listă pentru depozit: [listă debitare mobilier](/ro/blog/lista-debitare-mobilier/).

## Față de alte opțiuni

| Tip | Exemple pe piață | Notă |
|---|---|---|
| Desktop + pachet ofertă/nesting | PRO100 + AACOM + CUT (~18k RON tipic pe pachete RO) | Matur, instalat pe Windows |
| Nesting-only online | OptimCut, RomCut App | Plan de croi; nu proiectează corpul |
| Browser CAD + cutlist | Mobilcab (Debitare), alții | Mobilcab: focus listă din 3D + CSV RO acum |

Comparație mai largă: [CAD mobilă](/ro/blog/comparatie-cad-mobila/). Nesting vs listă: [program debitare PAL](/ro/blog/program-debitare-pal/).

## Pe scurt

**Proiectare bucătărie 3D** merită atelierului dacă din ea iese **lista**. Mobilcab livrează asta pe Debitare, din browser, fără instalare — nesting-ul în-app vine pe drumul din Plan.
