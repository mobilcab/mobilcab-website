---
title: "Program debitare PAL vs listă din 3D — nesting sau proiectare?"
description: "Cauți optimizare / nesting PAL online (RomCut, OptimCut) sau listă de debitare din proiect 3D? Ce e fiecare, cum le folosești împreună, și unde intră Mobilcab."
date: "2026-11-29"
published: true
---

Când cauți „program debitare PAL” pe Google, apar două tipuri de unelte. Se amestecă ușor. Nu sunt același lucru.

## Doar nesting (plan de croi)

Programe precum [RomCut](https://romcut.ro/), [OptimCut](https://optimcut.ro/) sau DebOptim2D primesc **lista de piese deja măsurată** (manual sau din Excel) și calculează cum se așază pe placă: kerf, fibră, etichete, uneori DXF către circular.

Sunt bune când ai deja cotele. Nu proiectează corpul în 3D și nu recalculează piesele când schimbi lățimea dulapului.

## Listă din proiect 3D

[Mobilcab](https://mobilcab.com/ro/) pornește din **corpuri parametrice** în browser: dimensiuni, cant, materiale. Lista de debitare iese din același model. Export CSV pe formate folosite de centre din RO (**JQ**, **Darel**, **Salice**), plus Deviz & Ofertă din proiect.

Nesting-ul pe placă și exportul CNC vin pe etape ulterioare ale Planului. Până atunci, din Debitare poți exporta un **CSV pentru nesting** și îl importi în RomCut, OptimCut sau DebOptim — proiectezi aici, croiești acolo.

## Cum alegi

| Ai nevoie de… | Unealtă tipică |
|---|---|
| Așezare pe placă / etichete / DXF circular, ai deja lista | RomCut, OptimCut, DebOptim, Astra |
| Proiectare 3D + listă care se actualizează + cloud, fără instalare | Mobilcab |
| Ambele | Mobilcab → CSV nesting → uneltele de croi pe care le ai |

## Vs PRO100 pe desktop

PRO100 (+ AACOM + CUT) e standardul de atelier pe Windows — pachete locale de ordinul a **~18k RON** pe revânzători (nov. 2026; reconfirmă pe sursă). Mobilcab acoperă pe M1 proiectarea și lista în browser, fără trei programe și fără licență desktop de mii de euro. Detalii în [comparația CAD](/ro/blog/comparatie-cad-mobila/).

## Pe scurt

Nesting-only optimizează tăierea. Mobilcab produce **lista din 3D**. Dacă ai deja un program de croi, nu trebuie să-l arunci — legătura e CSV-ul.

Vezi și: [program debitare PAL — ce unealtă ți se potrivește](/ro/blog/program-debitare-pal/), [ce conține o listă de debitare mobilier](/ro/blog/lista-debitare-mobilier/).
