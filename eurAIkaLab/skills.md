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

Writes plotting code in the language of the file you have open (Python, Julia, R or Wolfram), in one consistent house style: a cream background, the ET Book typeface and the color-blind-safe Okabe–Ito palette. By default it answers with the code for you to paste into your REPL; in Julia, `-run` sends it straight to the REPL instead (below).

```
/plot t,v                     (v against t, as a line: x first, then y)
/plot x3,y3 -scatter          (a scatter plot)
/plot t,v_wild+v_cold -dash   (two series, with dashes as well as colors)
/plot x3,y3 -scatter -gl      (Julia: in an interactive GLMakie window)
/plot Z,x,y -surface -gl      (Julia: a 3D surface you can rotate)
/plot x3,y3 -scatter -run     (Julia: runs in your REPL, no copy and paste)
/plot -help                   (every option, with an example of each)
```

The agent can't type into your REPL, but it can write a file. With `-run`, it writes the code to `plots/_inbox.jl`, and your REPL runs that file each time it changes. Start the inbox once per session. The easiest way is to paste the function in the skill's `adapters/julia/startup-snippet.jl` into Julia's startup file (`~/.julia/config/startup.jl`), then type this in the REPL, from your project folder:

```julia
plotlab()            # loads the plot style and starts the inbox for ./plots/_inbox.jl
wp_inbox_stop()      # turns it off
```

Without the startup snippet, load the style the way the skill's code does and call `wp_inbox_start("plots/_inbox.jl")` yourself.

While the inbox runs, anything saved to that file runs in your session, so start it only while you are plotting.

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
