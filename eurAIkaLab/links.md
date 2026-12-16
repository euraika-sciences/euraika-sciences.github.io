---
layout: page
title: Links between tools
permalink: /eurAIkaLab/links/
---

# Links between tools

[← eurAIkaLab](/eurAIkaLab/)

Both links are optional and need both ends installed. `/check-setup` reports each one as SKIP until they are.

## Julia → Wolfram: MathLink.jl

[MathLink.jl](https://github.com/JuliaInterop/MathLink.jl) lets Julia send expressions to a Wolfram kernel and get the results back, so you can keep your numerical work in Julia and hand the symbolic steps to Wolfram. The `/to-wolfram` skill writes this code for you, with a numeric spot-check against your Julia function.

1. In Julia: `] add MathLink`.
2. If loading it fails with `could not load library ""`, the build did not find Wolfram. Set the environment variables `JULIA_MATHKERNEL` (the path to `WolframKernel.exe`) and `JULIA_MATHLINK` (the path to the MathLink library, `ml64i4.dll` on Windows), then run `] build MathLink`.
3. Test it: `using MathLink; weval(W"Plus"(1, 1))` should return `2`. Or run `/check-setup -deep`.

**Kernel limit:** the free Wolfram Engine allows only a couple of kernels at once, and Wolfbook notebooks and MathLink.jl each use one. In Wolfram, `{$LicenseProcesses, $MaxLicenseProcesses}` shows how many are in use. If MathLink hangs, stop a Wolfbook kernel first (closing the notebook tab is not always enough).

## Wolfram → Lean: LeanLink

LeanLink is a Wolfram paclet that connects the Wolfram Language to Lean. Install it from Wolfram with `PacletInstall["Wolfram/LeanLink"]`; `/check-setup` then reports its version. It has not yet been tested in depth for eurAIkaLab, so check the paclet's own documentation (`PacletFind["Wolfram/LeanLink"]`, then its documentation pages) for what it supports.
