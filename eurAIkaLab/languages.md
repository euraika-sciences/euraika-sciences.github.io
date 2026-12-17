---
layout: page
title: Languages
permalink: /eurAIkaLab/languages/
---

[← eurAIkaLab](/eurAIkaLab/)

Every language here is optional. Install each one from its own site, which always has the current instructions, then add its extension in Antigravity.

## Julia

Fast numerical computing with a syntax close to MATLAB's; a good first choice for anyone moving from MATLAB.

- **Install:** [julialang.org/install](https://julialang.org/install/) (the `juliaup` installer manages versions).
- **Extension:** *Julia* (julialang). Start a REPL from the command palette with *Julia: Start REPL*.
- **Julia panel:** the three-circles icon in the left bar opens the **Workspace** (the variables in your REPL), a **Documentation** search, and the **Plot Navigator**, which keeps every plot you have made in the session.
- **Pluto notebooks:** reactive notebooks that run in the browser. In the REPL: `import Pkg; Pkg.add("Pluto")` once, then `import Pluto; Pluto.run()` each time.
- **Symbolic math:** [Symbolics.jl](https://docs.sciml.ai/Symbolics/stable/) (`] add Symbolics`).
- **Plots:** [Makie](https://docs.makie.org/stable/): `] add CairoMakie` for figures in the plot pane and in files, `] add GLMakie` for interactive windows. In a GLMakie window, scroll to zoom, right-drag to pan and Ctrl+click to reset; 3D plots rotate with a left-drag. The `/plot` skill writes Makie code in the house style, with `-gl` for an interactive window.
- **Example:** [julia-data-analysis](https://github.com/euraika-sciences/eurAIkaLab/tree/main/examples/julia-data-analysis), Anscombe's quartet.

## Python

The most widely used language for data science and machine learning. Python is not bundled with Antigravity.

- **Install:** [python.org/downloads](https://www.python.org/downloads/). On Windows, typing `python` before installing may open the Microsoft Store instead; that is only a shortcut, not Python.
- **Extension:** *Python* (ms-python).
- **Symbolic math:** [SymPy](https://docs.sympy.org/latest/) (`pip install sympy`).
- **Plots:** matplotlib (`pip install matplotlib`), used by `/plot`.

## R

Statistics and data analysis, with a huge library of packages on CRAN.

- **Install:** [cran.r-project.org](https://cran.r-project.org/). On Windows the installer does not add R to the PATH; the R extension and `/check-setup` find it anyway.
- **Extension:** *R* (REditorSupport). Its README lists the R packages it uses, such as `languageserver`. Install the full *R* extension, not only *R Syntax*, which adds colouring alone.
- **An RStudio-like layout:** the [R Lab](https://github.com/oridwanbello/r-lab) extension adds an R console, workspace browser, data viewer and package list. Run *Toggle R Lab* from the command palette to switch the window layout to it and back.
- **Plots:** ggplot2, used by `/plot`.

## Octave

A free language largely compatible with MATLAB, useful for running existing `.m` code. For new work, Julia is usually the better choice.

- **Install:** [octave.org/download](https://octave.org/download).
- **Jupyter notebooks:** [Xeus Octave](https://blog.jupyter.org/posts/2023/a-jupyter-kernel-for-gnu-octave/) gives a polished notebook kernel, but conda-forge builds it only for Linux and macOS. On Windows, the older `octave_kernel` (`pip install octave_kernel`) runs your installed Octave behind a Jupyter notebook. Neither has been tested for eurAIkaLab yet.

## Wolfram Language

Symbolic mathematics: integrals, simplification, equation solving and special functions.

- **Install:** the free [Wolfram Engine](https://www.wolfram.com/engine/) (sign up for a Wolfram ID and activate it once). Mathematica is the paid desktop product built on the same engine. The free Engine allows only a couple of kernels running at once, so close notebooks you are not using.
- **Extension:** *Wolfbook*, for Wolfram notebooks inside Antigravity.

![A Wolfbook notebook with four cells: a derivative identity returning True, an indefinite integral, a definite integral equal to 2, and a plot of x squared times e to the minus x](/assets/img/eurAIkaLab/wolfbook.jpg)

*A Wolfbook notebook from the symbolic-check example: the same derivative and integrals that SymPy and Symbolics.jl check, plus a plot.*

- **Free alternatives:** SymPy (Python) and Symbolics.jl (Julia) cover much of the same ground; see the [symbolic-check example](https://github.com/euraika-sciences/eurAIkaLab/tree/main/examples/symbolic-check), which checks one result with all three.

## Lean

A proof assistant: write a mathematical proof and have the computer check every step.

- **Install:** [lean-lang.org/install](https://lean-lang.org/install/) (the `elan` installer manages Lean versions; each project names its version in a `lean-toolchain` file).
- **Extension:** *Lean 4*. Put the cursor inside a proof and the **Infoview** panel shows the current goal. Hide the agent chat (Ctrl+Alt+B) to give the Infoview room beside the code.
- **Paperproof:** the *Paperproof* extension draws a proof as a tree of goals and hypotheses.
- **Mathlib**, the large community library of mathematics, is added per project; its download is several gigabytes, so start without it.
- **Example:** [lean-proof](https://github.com/euraika-sciences/eurAIkaLab/tree/main/examples/lean-proof), the sum of the first n odd numbers.
