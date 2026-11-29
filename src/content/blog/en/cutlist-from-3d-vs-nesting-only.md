---
title: "Cut list from 3D vs nesting-only — what you’re actually searching for"
description: "RomCut, OptimCut, and DebOptim nest sheets. Mobilcab builds the cut list from a 3D project. Different jobs — and they work together."
date: "2026-11-29"
published: true
---

Search for “panel cutting software” and you’ll hit two product types. They’re easy to confuse. They aren’t the same.

## Nesting only (cutting maps)

Tools like [RomCut](https://romcut.ro/), [OptimCut](https://optimcut.ro/), or DebOptim2D take an **already measured parts list** (typed or Excel) and pack it on sheets: kerf, grain, labels, sometimes DXF for a panel saw.

They’re right when you already have sizes. They don’t design the cabinet in 3D or recalc parts when you change a width.

## Cut list from a 3D project

[Mobilcab](https://mobilcab.com/) starts from **parametric cabinets** in the browser: sizes, edge banding, materials. The cut list comes from the same model. CSV export uses formats common in Romanian cutting centres (**JQ**, **Darel**, **Salice**), plus quote & offer from the project.

Sheet nesting and CNC export come later on the Roadmap. Until then, from Cutlist you can export a **nesting CSV** and import it into RomCut, OptimCut, or DebOptim — design here, nest there.

## How to choose

| You need… | Typical tool |
|---|---|
| Sheet layout / labels / saw DXF, list already done | RomCut, OptimCut, DebOptim, Astra |
| 3D design + live cut list + cloud, no install | Mobilcab |
| Both | Mobilcab → nesting CSV → your existing croi tool |

## Short version

Nesting-only optimises cutting. Mobilcab produces the **list from 3D**. If you already nest elsewhere, keep it — the bridge is CSV.
