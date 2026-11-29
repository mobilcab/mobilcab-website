---
title: "Listă de debitare mobilier: ce trebuie să conțină (și cum o scoți din 3D)"
description: "Ce pui pe o listă de debitare PAL pentru depozit sau atelier: lungime × lățime, cant, fibră, material. Cum o generezi din proiectul 3D în Mobilcab (CSV JQ / Darel / nesting)."
date: "2026-11-29"
published: true
---

O **listă de debitare mobilier** e documentul pe care îl dai centrului de debitare, depozitului sau fierăstrăului din atelier: ce piese se taie, din ce material, cu ce cant și pe ce fibră. Dacă lipsește o coloană, depozitul te sună — sau ghicește.

## Ce trebuie să aibă fiecare rând

Pentru fiecare piesă, de regulă:

- **Material** și grosime (ex. PAL 18 mm, decor)
- **Lungime × lățime** în mm (convenția depozitului: deseori lungimea pe direcția fibrei)
- **Bucăți**
- **Fibră** (da/nu sau direcție)
- **Cant** pe muchii (față / spate / stânga / dreapta, sau L1/L2/l1/l2)
- **Denumire** piesă + corp (ca să știi ce e pe etichetă)

Întreabă depozitul dacă cotele sunt **finite** (după cant) sau **de tăiere**. Nu presupune.

Detalii despre greșelile clasice pe hârtie: [cum faci lista fără calcul manual](/ro/blog/cutlist-cnc-fara-calcule-manuale/).

## De unde iese lista

| Surse | Risc |
|---|---|
| Caiet / Excel rescris de mână | Transcriere, cant uitat, modificare pe jumătate |
| Export din program de croi (nesting) | Ai nevoie deja de cote — programul doar așază pe placă |
| **Din proiect 3D** | Dimensiunile se recalculează când schimbi corpul |

[Mobilcab](https://mobilcab.com/ro/) pornește din corpuri parametrice în browser. Lista de debitare e generată din model: cote, cantități, cant, materiale, totaluri pe proiect.

## Exporturi utile în RO

Din Debitare poți:

- alege layout **JQ / Darel / Salice** (formate cerute de centre) → **CSV layout curent**
- sau **CSV pentru nesting** → îl imporți în RomCut, OptimCut, DebOptim, Astra etc.

Nu trebuie să arunci uneltele de croi pe care le ai. Fluxul e: proiectezi aici → trimiți lista acolo. Mai mult despre diferență: [program debitare PAL vs listă din 3D](/ro/blog/program-debitare-pal/).

## Pași scurți în Mobilcab

1. Proiectezi corpul (sau încarci demo).
2. Deschizi **Debitare**.
3. Alegi layout-ul (JQ / Darel / Salice) sau CSV nesting.
4. Descarci și trimiți la depozit / nesting.

Ghid pas cu pas: [listă din 3D — pașii concreți](/ro/blog/de-la-proiect-la-lista-de-debitare/).

## Pe scurt

Lista bună e completă și pe convenția depozitului. Cea mai sigură e cea **din același model 3D** din care ai proiectat — nu dintr-o a treia rescriere.
