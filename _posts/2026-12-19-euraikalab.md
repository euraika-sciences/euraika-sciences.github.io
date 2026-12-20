---
layout: post
title: "eurAIkaLab"
description: "A one-line /plot command in an AI-assisted editor replaced my JuliaLab plotting ribbon. Here's the workbench built around it, with three worked examples."
date: 2026-12-19
permalink: /2026-12-19-euraikalab/
image:
  path: /assets/img/2026-12-19-euraikalab/tesseract-classroom.webp
canonical_url: https://wildpeaches.xyz/blog/2026-12-19-euraikalab/
---

*A scientific workbench with agentic skills.* Originally published on [Wild Peaches](https://wildpeaches.xyz/blog/2026-12-19-euraikalab/).
{:.note}

[Ask Gemini Notebook](https://notebook.google.com/notebook/39f91c0a-1583-4264-84c2-9c9617ad359c)

## Abstract

JuliaLab gave Julia a MATLAB-style ribbon of plotting buttons, but a short instruction file for an AI agent did the same job, and it writes code for four languages. Its successor, eurAIkaLab, is a set of instructions, agent skills and examples that turn the Antigravity editor into a scientific workbench. eurAIkaLab was tested against three examples: Anscombe's quartet, one result checked by three algebra systems, and a Lean proof. The article ends with what doesn't work yet.

## Introduction

In July I wrote about [JuliaLab](https://www.wildpeaches.xyz/blog/2026-07-25-julialab), an integrated development environment (IDE)<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**IDE** (integrated development environment): a program that puts a code editor, a command line and other programming tools in one window.</span> that I built to make Julia feel like MATLAB. Its most MATLAB-like part was the ribbon, the strip of buttons across the top of the window. On the FIGURES tab you picked variables from a list, chose a plot type such as Line, Scatter or Bar, and clicked Plot (Figure 1).

![The JuliaLab FIGURES tab, a ribbon of buttons for choosing plot type, axes and style above a list of variables to plot.](/assets/img/2026-12-19-euraikalab/julialab-figures.webp)

Figure 1. JuliaLab's FIGURES tab: select variables, pick a plot type and style, then click Plot.
{:.figcaption}

Later I wrote a short instruction file that taught an AI agent<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**AI agent**: a program built on a large language model that reads your project, writes code and runs commands when you ask it to in plain language.</span> to do the same job from one line of text. Typing `/plot x3,y3 -scatter` returns a few lines of plotting code in a consistent house style, in Julia, Python, R or the Wolfram Language. You paste the code into the command line, look at the plot and change whatever you like. That covered most of what the FIGURES tab did, and each new kind of plot is a line in a text file instead of another button to design.

In place of a custom IDE with a fixed set of buttons, I put together eurAIkaLab: instructions, small agent skills and examples for Antigravity, Google's AI-assisted editor. You choose the languages you need from Julia, Python, R, Octave, Lean and the Wolfram Engine, install each from its own site, and copy the pieces you want. Online documentation for setting up each part is on the [eurAIka sciences site](https://euraika-sciences.github.io/eurAIkaLab/).

JuliaLab is still a reasonable choice if you want an interface that looks like MATLAB. This article takes the other path. It covers the workbench and three worked examples: a data set whose summary statistics hide its shape, one result checked by three computer algebra systems, and a proof in Lean. It ends with what doesn't work yet.

## Agent skills run complex commands

A skill is a folder with a text file called `SKILL.md` that tells the agent how to do one job.<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**Skill**: a folder holding a `SKILL.md` file of instructions, and sometimes scripts, that teaches an AI agent one task. You run it by typing `/` and its name in the agent chat.</span> The `/plot` skill reads the command, looks at the file you have open to decide the language and the variable names, and replies with a code block. For `/plot x3,y3 -scatter` in a Julia file, the reply is

```julia
isdefined(Main, :WPPlot) || include("STYLE/adapters/julia/WPPlot.jl"); using .WPPlot, CairoMakie
fig, ax = wp_figure(:main)
scatter!(ax, x3, y3; wp_series(1)...)
ax.xlabel = "x3 (units?)"; ax.ylabel = "y3 (units?)"
display(fig)
# wp_save(fig, "y3-vs-x3"; alt = "<what is plotted against what>", project = raw"WS", script = raw"WS/plots/y3-vs-x3.jl")
```

where `STYLE` is the folder holding the skill and `WS` is your project folder, both filled in by the agent. The `(units?)` is the agent admitting it couldn't find units in the code. The save line is commented out until you've looked at the plot and written alt text, a one-sentence description of the figure for readers who can't see it.

Typing `/plot -help` prints the whole command. The first name goes on the horizontal axis and the second on the vertical, and everything else is optional:

| Option | What it does |
|---|---|
| `t,v` | Plots `v` against `t`: the first name goes on the horizontal axis. One name alone is plotted against its index |
| `t,v1+v2` | Several series on the same axes |
| `-scatter` | Chart type. The others are `-line` (the default), `-step`, `-hist`, `-bar`, `-heat` and `-contour`; `-hist` takes one name, and `-heat` and `-contour` take a matrix `Z` or `Z,x,y` |
| `-surface` | 3D surface of a matrix `Z,x,y` (Julia) |
| `-gl` | Interactive GLMakie window (Julia); saved files still come from CairoMakie |
| `-run` | Writes the code to `plots/_inbox.jl` so your Julia REPL runs it |
| `-preset margin` | Figure size: `main` (the default), `main_tall`, `main_square`, `margin`, `full` or `hero` |
| `-logx` | Log axes; `-logy` for the vertical axis |
| `-dash` | Line styles as well as colors, for three or more series; `-marker` adds markers |
| `-y "Speed (m/s)"` | Axis label with units; `-x` labels the other axis |
| `-name speed-time` | File name for the save line (the default is `<y>-vs-<x>`) |
| `-- <text>` | Anything else, in words, such as `-- highlight the cold series` or a change to the last plot |

The language comes from the file open in the editor: `.py` or `.ipynb` means Python, `.jl` Julia, `.R`, `.Rmd` or `.qmd` R, and `.wl`, `.wls` or `.nb` the Wolfram Language. Octave's `.m` files aren't covered yet, because the house style has no Octave version.

JuliaLab's ribbon also produced code: clicking Plot typed a short `Plots.plot(...)` block into the Julia REPL<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**REPL** (read-eval-print loop): an interactive prompt where you type an expression, the language runs it and prints the result, the same role as MATLAB's Command Window.</span> and ran it. The ribbon's options couldn't grow: every figure type needed its own button, and every button worked only in Julia. A skill is text, so a new kind of plot is a new paragraph in `SKILL.md`. The same command writes code for Python with matplotlib, R with ggplot2 and the Wolfram Language, and each language's own plotting library does the drawing.

My first version had a cost the ribbon didn't: `/plot` answered in the chat and you copied the code into the REPL. The agent can't fix that directly, because none of its tools can type into your REPL or trigger an editor command, but it can write a file.

With `-run`, the skill writes its code to `plots/_inbox.jl`, and a small watcher in your REPL runs the file each time it changes, with your variables, just as the ribbon did. A few lines added to Julia's startup file define `plotlab()`, which loads the house style and starts the watcher. The price is one command per session, and anything saved to that file runs in your session, so the inbox stays off unless you're plotting.

The look of every plot comes from one file, `wp_style.yaml`.<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**YAML**: a plain-text format for settings, written as `name: value` lines that are easy for people to read and edit.</span> It sets a cream background to match the Wild Peaches pages, the ET Book typeface, six preset sizes and the eight-color palette that Okabe and Ito designed to stay distinct for readers with the common forms of color blindness ([Okabe and Ito 2008](https://jfly.uni-koeln.de/color/)). Seven of its colors are used for lines and points; the yellow is kept for filled areas because it is hard to see against cream.

A script turns that file into a style file for each language, so changing one color changes it everywhere. If you don't like the Wild Peaches look, edit the YAML and regenerate.

The save helper also checks the figure before it writes anything. It refuses a plot with an unlabeled axis, a color outside the palette, a title inside the plot (the caption does that job) or missing alt text. Alongside the image it writes a small record of the script, the data files with a checksum of each,<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**Checksum**: a short fingerprint computed from a file's contents. If the file changes, the fingerprint changes.</span> and the style version, so a figure can be traced back to the code that made it.

## The workbench

Antigravity looks and works much like VS Code, with an agent chat added on the right. Figure 2 shows it during a Julia session. The left bar switches the side panel between files, search, extensions and the panels that extensions add, such as Julia's list of variables in the REPL. Plots open beside the editor, and the terminal below holds the REPLs.

![The Antigravity window with six numbered areas: left bar, side panel showing Julia's workspace variables, editor with analysis.jl, plot pane with a scatter plot, terminal and agent chat.](/assets/img/2026-12-19-euraikalab/antigravity-window.webp)

Figure 2. Antigravity during a Julia session: (1) left bar, (2) side panel, (3) editor, (4) plot pane, (5) terminal, (6) agent chat.
{:.figcaption}

The agent chat takes up a good part of the screen, which gets in the way when an extension needs the room. Ctrl+Alt+B hides it and shows it again. It matters most for Lean, whose goal display sits on the same side (Example 3).

### Picking the parts

Nothing in eurAIkaLab is required except Antigravity, which is free to [download](https://antigravity.google/download/) for Windows, macOS and Linux. Its agent uses Gemini's free tier unless you have a paid subscription. Each language installs from its own site,<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**juliaup** and **elan**: version managers that install Julia and Lean and switch between versions without editing system paths.</span> and each has an extension you add from Antigravity's extensions panel.

| Language | Good for | Install | Extension |
|---|---|---|---|
| Julia | Fast numerical work, a MATLAB-like syntax | `juliaup` from julialang.org | Julia |
| Python | Data science, machine learning, SymPy | python.org | Python |
| R | Statistics | CRAN | R, optionally R Lab |
| Octave | Running existing MATLAB `.m` files | octave.org | Octave Execution (optional) |
| Wolfram Engine | Symbolic math | wolfram.com/engine | Wolfbook |
| Lean 4 | Machine-checked proofs | `elan` from lean-lang.org | Lean 4, Paperproof |

Everything in the table is free. The Wolfram Engine is [free for personal use](https://www.wolfram.com/legal/terms/wolfram-engine.html) but not open source; SymPy and Symbolics.jl are the open alternatives, and Example 2 compares all three.

Many R users come from RStudio, the IDE built for R. The R Lab extension rearranges Antigravity into a similar layout, with an R console, a workspace browser, a data viewer and a package list, switched on and off from the command palette with *Toggle R Lab* (Figure 3).

![Antigravity with the R Lab layout: an R script in the editor, the R console at top right, and a workspace panel with Global Env, Packages and Attached Objects tabs below it.](/assets/img/2026-12-19-euraikalab/r-lab.webp)

Figure 3. R Lab gives Antigravity an RStudio-style layout: script, console, and a workspace panel with tabs for the environment, packages and attached objects.
{:.figcaption}

### Skills and rules

The eurAIkaLab repository holds four skills. `/check-setup` reports what is installed, `/plot` writes the code to generate plots, `/to-wolfram` sends Julia expressions to Wolfram for symbolic work, and `/help` opens the documentation for a function. Installing one means copying its folder into `~/.gemini/config/skills/` and restarting Antigravity.

Rules are different. They are standing instructions the agent reads in every chat, kept in one file, `~/.gemini/GEMINI.md`.<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**Rule**: a standing instruction to the agent, such as "ask before installing anything", that applies to every conversation rather than to one task.</span> The repository has three, and none is installed for you, because a rule changes how the agent behaves everywhere. The one I'd recommend to anyone asks the agent to check menu paths, settings and function names against documentation before stating them, and to say where it looked.

### Checking the setup

`/check-setup` runs a read-only script and reports every component as INSTALLED, NOT INSTALLED or BROKEN, including the links between tools. NOT INSTALLED is fine for anything you don't use. Part of the report from my machine:

| Component | Status | Version |
|---|---|---|
| Julia | INSTALLED | `julia version 1.12.6` |
| Python: sympy | INSTALLED | `1.14.0` |
| R | INSTALLED | `Rscript (R) version 4.6.1` |
| Octave | INSTALLED | `GNU Octave ... version 11.1.0` |
| Wolfram kernel | INSTALLED | `15.0.0` |
| Lean (default toolchain) | INSTALLED | `Lean (version 4.36.0, ...)` |
| Link: Julia → Wolfram (MathLink.jl) | INSTALLED | `0.6.6` |
| Extension: R | INSTALLED | `reditorsupport.r-3.6.0-universal` |

The R and Octave rows show why the check is worth having. Both were installed but not on the system path, because their Windows installers don't add them there, and the script found them in their usual folders.

## Example 1: Anscombe's quartet

In 1973 the statistician Francis Anscombe published four small data sets, eleven points each, to argue that data should be plotted before it is summarized ([Anscombe 1973](https://doi.org/10.1080/00031305.1973.10478966)). The four sets share almost every number you would usually report. The `julia-data-analysis` example reads them from a CSV file using only Julia's standard library ([Bezanson et al. 2017](https://doi.org/10.1137/141000671)) and prints the summary for each set:

| Set | Mean $$x$$ | Var $$x$$ | Mean $$y$$ | Var $$y$$ | $$r$$ | Fitted line |
|---|---|---|---|---|---|---|
| I | 9.00 | 11.00 | 7.50 | 4.127 | 0.816 | $$y = 3.00 + 0.500x$$ |
| II | 9.00 | 11.00 | 7.50 | 4.128 | 0.816 | $$y = 3.00 + 0.500x$$ |
| III | 9.00 | 11.00 | 7.50 | 4.123 | 0.816 | $$y = 3.00 + 0.500x$$ |
| IV | 9.00 | 11.00 | 7.50 | 4.123 | 0.817 | $$y = 3.00 + 0.500x$$ |

The fitted line in the last column is the least-squares line $$y = a + bx$$, the line that makes the sum of the squared vertical distances from the points to the line as small as possible, with

$$
b = \frac{\operatorname{cov}(x, y)}{\operatorname{var}(x)}, \qquad a = \bar{y} - b\;\bar{x}. \tag{1}
$$

Here $$\bar{x}$$ and $$\bar{y}$$ are the means, $$\operatorname{var}(x)$$ is the sample variance of $$x$$, and $$\operatorname{cov}(x, y)$$ is the sample covariance, the sum of $$(x_i - \bar{x})(y_i - \bar{y})$$ over the $$n$$ points divided by $$n - 1$$. The slope says how much $$y$$ changes, on average, for each unit of $$x$$, and the intercept makes the line pass through the point of means $$(\bar{x}, \bar{y})$$.

The correlation coefficient $$r$$ measures how close the points lie to that line:

$$
r = \frac{\operatorname{cov}(x, y)}{s_x\; s_y}, \tag{2}
$$

where $$s_x$$ and $$s_y$$ are the standard deviations of $$x$$ and $$y$$. Dividing by both spreads turns the covariance into a number between $$-1$$ and $$1$$, so $$r = 0.816$$ reads as "a fairly strong straight-line relationship". All four sets earn that verdict.

The numbers say the four sets are the same; Figure 4 says they aren't. Set (a) is the noisy line the statistics describe. Set (b) is a smooth curve that a straight line fits badly, (c) is an exact line knocked off by one outlier, and in (d) a single far point creates the whole slope.

![Anscombe's quartet as four scatter plots sharing the fitted line y = 3 + 0.5x: (a) a noisy straight line, (b) a curve, (c) a straight line with one outlier, (d) ten points at x = 8 and one far point at x = 19.](/assets/img/2026-12-19-euraikalab/anscombe-quartet.webp)

Figure 4. Anscombe's quartet. Each panel has 11 points and the same least-squares line, $$y = 3 + 0.5x$$ (gray), from Equation (1). Made with the house-style plotting code.
{:.figcaption}

With `analysis.jl` open, giving the command `/plot x3,y3 -scatter -run` tells the Antigravity agent to write the code to the inbox. The scatter plot appears in the plot pane a moment later. For a closer look at the outlier in (c), add `-gl` and the same plot opens in an interactive GLMakie window, where you can zoom and pan with the mouse. Makie, the plotting library behind both, draws to files and to interactive windows from the same code ([Danisch and Krumbiegel 2021](https://doi.org/10.21105/joss.03349)).

The same window handles three-dimensional plots. Figure 5 is a surface plotted with `-surface -gl`, which you can rotate by dragging. The saved file always comes from the static renderer, so a figure looks the same in an article whichever window you used to explore it.

![A bell-shaped surface z = exp(-(x squared plus y squared)) in an interactive 3D window, colored from dark purple at the base to yellow at the peak, on a cream background.](/assets/img/2026-12-19-euraikalab/gl-surface.webp)

Figure 5. The surface $$z = e^{-(x^2 + y^2)}$$ in an interactive GLMakie window, in the house style.
{:.figcaption}

## Example 2: One result, three algebra systems

A computer algebra system (CAS) works with formulas instead of numbers: it differentiates, integrates and simplifies symbolically.<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**CAS** (computer algebra system): software that manipulates mathematical expressions exactly, as symbols, rather than evaluating them as floating-point numbers.</span> eurAIkaLab can run three, and the `symbolic-check` example asks all of them the same two questions. Agreement between independent systems is good evidence that a result is right.

The first question is about the logistic function $$\sigma(x) = 1/(1 + e^{-x})$$, the S-shaped curve used in logistic regression and in neural networks. Its derivative is

$$
\sigma'(x) = \sigma(x)\;\bigl(1 - \sigma(x)\bigr). \tag{3}
$$

The right-hand side says the slope is largest where $$\sigma = 1/2$$ and falls to zero as $$\sigma$$ approaches 0 or 1, which is why the curve flattens at both ends. The second question is an integral,

$$
\int x^2 e^{-x}\;dx = -\left(x^2 + 2x + 2\right)e^{-x}, \qquad \int_0^\infty x^2 e^{-x}\;dx = 2. \tag{4}
$$

The antiderivative comes from integrating by parts twice, and each pass lowers the power of $$x$$ by one. The definite integral is $$\Gamma(3) = 2! = 2$$, where $$\Gamma$$ is the gamma function, which extends the factorial to non-integers.

SymPy, the Python CAS, confirms both ([Meurer et al. 2017](https://doi.org/10.7717/peerj-cs.103)). It simplifies $$\sigma' - \sigma(1 - \sigma)$$ to $$0$$ and returns the antiderivative and the value 2 in Equation (4). Symbolics.jl, the Julia CAS, also reduces the difference in Equation (3) to $$0$$ ([Gowda et al. 2021](https://doi.org/10.1145/3511528.3511535)). The Julia script then checks the result numerically at three points anyway, because a simplifier can fail to recognize zero without the identity being wrong.

The third system is the Wolfram Language, through the Wolfbook extension, which runs Wolfram notebooks inside Antigravity (Figure 6). It agrees with the other two: `True` for Equation (3), the same antiderivative written in a different order, and 2 for the definite integral.

![A Wolfbook notebook with four cells: a Simplify of the logistic derivative identity returning True, an indefinite integral returning e to the minus x times (minus x squared minus 2x minus 2), a definite integral returning 2, and a plot of x squared e to the minus x peaking near x = 2.](/assets/img/2026-12-19-euraikalab/wolfbook.webp)

Figure 6. The same checks in a Wolfbook notebook, with a plot of the integrand from Equation (4).
{:.figcaption}

The `/to-wolfram` skill covers the case where the function already lives in Julia code. Asked for `/to-wolfram f2 -op integrate`, it translates the Julia function into the Wolfram Language, sends it to Wolfram through the MathLink.jl package, and differentiates the answer to compare it with the original at three points. The translation is the step most likely to go wrong, so the skill never skips that check.

## Example 3: A proof in Lean

Lean is a programming language and a proof assistant in which you write a proof and Lean checks every step ([de Moura and Ullrich 2021](https://doi.org/10.1007/978-3-030-79876-5_37)). The `lean-proof` example proves that the sum of the first $$n$$ odd numbers is a square,

$$
\sum_{k=1}^{n} (2k - 1) = 1 + 3 + 5 + \dots + (2n - 1) = n^2. \tag{5}
$$

The proof is by induction on $$n$$. For $$n = 0$$ both sides are 0. If the formula holds for $$n$$, adding the next odd number gives $$n^2 + (2n + 1) = (n + 1)^2$$, so it holds for $$n + 1$$ as well.

In Lean the same argument takes a definition and a few lines of tactics, the commands that build a proof step by step:

```lean
def sumOdd : Nat → Nat
  | 0 => 0
  | n + 1 => sumOdd n + (2 * n + 1)

theorem sumOdd_eq_sq (n : Nat) : sumOdd n = n * n := by
  induction n with
  | zero => rfl
  | succ k ih =>
    rw [sumOdd, ih]
    simp only [Nat.add_mul, Nat.mul_add, Nat.mul_one, Nat.one_mul]
    omega
```

`rw [sumOdd, ih]` unfolds the sum one step and uses the induction hypothesis `ih`. The `simp only` line multiplies out $$(k + 1)(k + 1)$$. What remains is a linear equation in $$k$$ once Lean treats $$k \cdot k$$ as a single unknown, and the `omega` tactic, a decision procedure for linear arithmetic over the integers, closes it. The example uses only Lean's core library, so there is nothing large to download.

Put the cursor on any line of the proof and Lean's Infoview shows the goal at that point. The Paperproof extension draws the whole proof as a tree, with the hypotheses in green and the goals in red (Figure 7). Both open on the right, where the agent chat lives, so this is where Ctrl+Alt+B pays off.

![Antigravity with SumOdd.lean on the left and Paperproof on the right: a tree showing the hypothesis n : Nat, the induction into zero and successor cases, and the goals rewritten by rw, simp only and closed by omega.](/assets/img/2026-12-19-euraikalab/lean-paperproof.webp)

Figure 7. The proof of Equation (5) in Lean, with Paperproof's tree of hypotheses (green) and goals (red) beside it.
{:.figcaption}

## What doesn't work yet

Everything above was tested on one Windows 11 machine. The languages and Antigravity run on macOS and Linux too, but two of the skills don't: `/check-setup` and `/help` are PowerShell scripts. Porting them should be within the agent's reach, with the Windows version to start from, but nobody has done it yet.

Some parts have only been checked as far as "installed". The Wolfram version of the `/plot` style has never drawn a figure. LeanLink, the package that connects the Wolfram Language to Lean, shows up in `/check-setup` but hasn't been used for anything. For Octave in Jupyter notebooks, Xeus Octave looks like the better kernel,<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**Kernel**: the background process that runs the code a notebook or another program sends it.</span> but [conda-forge](https://anaconda.org/conda-forge/xeus-octave)<sup class="sn-ref"></sup><span class="sidenote" markdown="span">**conda-forge**: a community-run collection of ready-built scientific packages for the conda package manager.</span> only builds it for Linux and macOS, and its Windows alternative, `octave_kernel`, is untested here too.

The skills are code that an agent helped write,<sup class="sn-ref"></sup><span class="sidenote" markdown="span">The skills, the examples and a first draft of this article were written with help from Claude (Anthropic) and the agent built into Antigravity.</span> and they were wrong in ways nobody noticed until they ran. The Julia plotting code had never been run before this article. A stray `$` in its documentation stopped it loading, its tick labels called a library Makie doesn't have, its 3D axes ignored the house style, and the first inbox ran every plot twice. Each bug was found by running the code, none by reading it.

The free Wolfram Engine allows only a couple of kernels at once, and Wolfbook and MathLink.jl each need one. If a MathLink call hangs, a Wolfbook notebook is probably holding the other kernel. Closing its tab isn't always enough; you may have to stop the kernel.

`-run` removes the copy and paste but not every step. You start the inbox once per session, it works only in Julia so far, and it runs whatever is saved to that file. If your agent rules ask for confirmation before every file write, as mine do, each plot also needs one click to approve. That is the price of seeing every change before it happens, and I'd rather do that than turn the rule off.

## Conclusion

I built JuliaLab because I missed MATLAB's ribbon and the look and feel of the MATLAB IDE. It turned a choice of plot into code and ran the code. An agent that reads a one-line request can do that too, in any language it can write, and each new kind of plot is a short set of instructions instead of a button.

eurAIkaLab replaces the custom JuliaLab IDE. The Antigravity editor already exists, and the languages install from their own sites. What's new are four small skills, a few optional rules and three examples. Use whichever components you like: take the plotting style without the rules, or Lean without Julia, or skip Antigravity's agent and use the examples on their own.

The next step is to stop thinking in plot types at all. `/plot` still takes chart names and options. What I want is to describe the figure I need, such as "set III with the outlier marked and the fit with and without it", and have the agent write it and the REPL draw it. The inbox already makes the second half work.

JuliaLab remains a reasonable choice for anyone who wants MATLAB's look, and its code is still on GitHub, but eurAIkaLab is the next step in the evolution to agent-assisted computing.

## Experiments

1. **Make the style yours.** Change two colors in `style/wp_style.yaml`, run `python scripts/gen_adapters.py style/wp_style.yaml`, and redraw Figure 4. The script refuses colors that are too close together or too faint against the background, so try a bad one too.
2. **Same plot, another language.** Open an R or Python file, load Anscombe's data there, and ask for `/plot x4,y4 -scatter`. The figure should match Figure 4(d) closely.
3. **Cubes in Lean.** Prove $$1^3 + 2^3 + \dots + n^3 = \bigl(n(n+1)/2\bigr)^2$$. `omega` won't finish this one, because the equation stays nonlinear; proving $$2 \sum_{k=1}^{n} k = n(n+1)$$ first helps, and Mathlib's `ring` tactic does the algebra if you add Mathlib to the project.
4. **Port a skill.** Ask the agent to write a bash version of `/check-setup` for macOS or Linux, using the PowerShell script as the specification. Then run both on the same machine and compare the reports row by row.
5. **Check your own formula.** Take a function from your own Julia code and run `/to-wolfram` on it with `-op simplify` or `-op integrate`. Note whether the spot check passes, and if it fails, whether the translation or the math was wrong.

## Glossary

- **AI agent:** a program built on a large language model that reads your project, writes code and runs commands when you ask in plain language.
- **CAS** (computer algebra system): software that manipulates mathematical expressions exactly, as symbols.
- **Checksum:** a short fingerprint computed from a file's contents that changes when the file changes.
- **conda-forge:** a community-run collection of ready-built scientific packages for the conda package manager.
- **Correlation coefficient:** the number $$r$$ in Equation (2), between $$-1$$ and $$1$$, measuring how close points lie to a straight line.
- **IDE** (integrated development environment): a program that puts a code editor, a command line and other programming tools in one window.
- **Induction:** proving a statement for $$n = 0$$, then showing that if it holds for $$n$$ it holds for $$n + 1$$.
- **Kernel:** the background process that runs the code a notebook or another program sends it.
- **Least squares:** fitting a line by making the sum of squared vertical distances from the points to the line as small as possible.
- **REPL** (read-eval-print loop): an interactive prompt that runs each expression and prints the result.
- **Rule:** a standing instruction to the agent that applies to every conversation.
- **Skill:** a folder holding a `SKILL.md` file of instructions, and sometimes scripts, that teaches an agent one task.
- **Tactic:** a command in Lean that transforms the current goal, building a proof step by step.
- **YAML:** a plain-text format for settings, written as `name: value` lines.

## Code for this article

The skills, optional rules and the three examples (Anscombe's quartet in Julia, the symbolic check in Python, Julia and Wolfram, and the Lean proof) are in the eurAIkaLab repository on GitHub, [euraika-sciences/eurAIkaLab](https://github.com/euraika-sciences/eurAIkaLab), under the MIT license. The Anscombe example also holds the Python script that drew Figure 4. Setup instructions for each component are on the [eurAIkaLab documentation pages](https://euraika-sciences.github.io/eurAIkaLab/).

### Software

- [Julia](https://julialang.org/)
- [Python](https://www.python.org/)
- [R](https://www.r-project.org/)
- [Lean](https://lean-lang.org/)
- [Wolfram Language](https://www.wolfram.com/language/)
- [Antigravity](https://antigravity.google/)
- [Makie](https://docs.makie.org/)
- [SymPy](https://www.sympy.org/)
- [Symbolics.jl](https://docs.sciml.ai/Symbolics/)

## References

- Anscombe, F. J. (1973). [*Graphs in Statistical Analysis*](https://doi.org/10.1080/00031305.1973.10478966). *The American Statistician*.
- Bezanson, J., Edelman, A., Karpinski, S., et al. (2017). [*Julia: A Fresh Approach to Numerical Computing*](https://doi.org/10.1137/141000671). *SIAM Review*.
- Danisch, S., Krumbiegel, J. (2021). [*Makie.jl: Flexible high-performance data visualization for Julia*](https://doi.org/10.21105/joss.03349). *Journal of Open Source Software*.
- de Moura, L., Ullrich, S. (2021). [*The Lean 4 Theorem Prover and Programming Language*](https://doi.org/10.1007/978-3-030-79876-5_37). *Automated Deduction – CADE 28*.
- Gowda, S., Ma, Y., Cheli, A., et al. (2021). [*High-performance symbolic-numerics via multiple dispatch*](https://doi.org/10.1145/3511528.3511535). *ACM Communications in Computer Algebra*.
- Meurer, A., Smith, C. P., Paprocki, M., et al. (2017). [*SymPy: symbolic computing in Python*](https://doi.org/10.7717/peerj-cs.103). *PeerJ Computer Science*.
- Okabe, M., Ito, K. (2008). [*Color Universal Design (CUD) / Colorblind Barrier Free*](https://jfly.uni-koeln.de/color/).

### Image credits

All figures and screenshots are by the author. The title image was generated by the author with Google Gemini.
