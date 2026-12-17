---
layout: page
title: Skills
permalink: /eurAIkaLab/skills/
---

[← eurAIkaLab](/eurAIkaLab/)

Install a skill by copying its folder into `~/.gemini/config/skills/` and restarting Antigravity ([details](/eurAIkaLab/getting-started/#add-skills)). Run it by typing its name in the agent chat. Each skill does one job and says what it will and won't do; none of them installs anything.

## /check-setup

A read-only report of what is installed: Julia, Python, R, Octave, Wolfram and Lean (with key packages), the two links between them, and the Antigravity extensions. Each row is INSTALLED, NOT INSTALLED, BROKEN or SKIP, with the reason. The agent adds a one-line fix for anything broken or missing that you want.

```
/check-setup
/check-setup -deep                      (also tests Julia → Wolfram live)
/check-setup -lean C:\path\to\project   (checks a Lean project's Paperproof setup)
```

Windows only (PowerShell).

## /plot

Writes paste-ready plotting code, in the language of the file you have open (Python, Julia, R or Wolfram), in one consistent house style: a cream background, the ET Book typeface and the colour-blind-safe Okabe–Ito palette. It returns code only; you paste it into your REPL, look, and adjust.

```
/plot v,t                     (v against t, as a line)
/plot y3,x3 -scatter          (a scatter plot)
/plot v_wild+v_cold,t -dash   (two series, with dashes as well as colours)
/plot y3,x3 -scatter -gl      (Julia: in an interactive GLMakie window)
/plot Z,x,y -surface -gl      (Julia: a 3D surface you can rotate)
```

The style lives in one file, `style/wp_style.yaml`. Change it there and regenerate the language files with the included script to make the style your own. A save helper checks each figure (axis labels, palette, alt text) before writing it. Saved files always come from the same renderer, so a figure looks the same whether you viewed it in the plot pane or an interactive window. Tested with matplotlib, ggplot2, CairoMakie and GLMakie; the Wolfram version is not yet tested.

## /to-wolfram

Takes a Julia function from the open file and writes Julia code that sends it to Wolfram through MathLink.jl to simplify, integrate, differentiate or solve it. Every snippet ends with a numeric spot check against your Julia function, because translating by hand is where errors creep in.

```
/to-wolfram f2 -op integrate
/to-wolfram sigma -op diff
```

Needs Julia, the Wolfram Engine and MathLink.jl ([setup](/eurAIkaLab/links/)).

## /help

Opens the documentation page for a function or topic in your browser: Julia, Makie, Python, R, Lean, Mathlib, Wolfram, Wolfbook, Paperproof, Symbolics.jl or SymPy.

```
/help -wolfram Integrate
/help -mathlib Nat.succ_le
/help -sympy integrate
```

Windows only (it opens pages with PowerShell's `Start-Process`).
