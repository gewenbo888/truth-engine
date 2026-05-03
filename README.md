# Truth Engine · 真理引擎

A computable, evidence-based model of truth. Five interactive modules that turn truth from a verdict into a structured probability.

## Modules

1. **Claim Parser** — break composite statements into atomic propositions, each independently verdict-able
2. **Evidence Graph** — interactive SVG with claim at center, supporting/refuting studies as orbiting nodes
3. **Credibility Engine** — 10 source classes scored on accuracy / bias / consistency, composite weight visible
4. **Belief Update System** — full Bayesian playground: set prior, adjust likelihood ratios on 4 evidence pieces, watch posterior move
5. **Conflict Resolver** — 4 live debates (carbon tax vs cap-and-trade, minimum wage, consciousness, AI risk) with both positions, evidence, weaknesses, and best synthesis

## Features

- **Bilingual EN ↔ 中文** instant toggle, localStorage-persisted, no reload
- **`Belief(t+1) = Update(Belief(t), Evidence)`** core equation rendered live
- **All-paper / ink** editorial-scholarly aesthetic (Crimson Pro display, JetBrains Mono numerics)
- **Procedural fallback** in claim parser for arbitrary input
- **5 verdict colors** (true / false / uncertain / evidence / source) consistently applied across every module

## Stack

Plain HTML + CSS + vanilla JS — single-file, zero build, Vercel static hosting.

## Links

- **Live:** [truth.psyverse.fun](https://truth.psyverse.fun)
- **Vercel:** [truth-engine.vercel.app](https://truth-engine.vercel.app)
- **GitHub:** [github.com/gewenbo888/truth-engine](https://github.com/gewenbo888/truth-engine)

## About

Part of the [Psyverse](https://psyverse.fun) portfolio by [Gewenbo](https://psyverse.fun) — a constellation of bilingual instruments for thinking at planetary scale.
