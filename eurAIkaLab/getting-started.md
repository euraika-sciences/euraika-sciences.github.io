---
layout: page
title: Getting started
permalink: /eurAIkaLab/getting-started/
---

[← eurAIkaLab](/eurAIkaLab/)

## 1. Install Antigravity

Download the Antigravity IDE from [antigravity.google](https://antigravity.google/) and sign in. Antigravity is built on VS Code, so the editor, terminal, extensions and keyboard shortcuts will be familiar if you have used VS Code. Its addition is an AI agent that can read your project, run commands and write code, in a chat pane on the right.

## 2. Find your way around

![The Antigravity window with six labelled areas: left bar, side panel, editor, plot pane, terminal and agent chat](/assets/img/eurAIkaLab/antigravity-window.png)

*Antigravity during a Julia session: the [Anscombe example](https://github.com/euraika-sciences/eurAIkaLab/tree/main/examples/julia-data-analysis) in the editor, its plot beside it, and the `/plot` skill's answer in the agent chat.*

1. **Left bar:** switches the side panel between the file explorer, search, source control, extensions (search for and install language support; each language page says which extension to install) and the panels that extensions add, such as Julia's.
2. **Side panel:** here the Julia panel, with the variables in the REPL, a documentation search and the plot navigator.
3. **Editor:** your files, in tabs.
4. **Plot pane:** plots, notebooks and previews open beside the code.
5. **Terminal:** shells and REPLs, one tab each.
6. **Agent chat:** ask questions, or run a skill by typing `/` and its name. To hide or show it, press **Ctrl+Alt+B** or click its icon in the top bar. Hiding it gives side panels such as Lean's Infoview the full width.

Also useful:

- **Command palette** (Ctrl+Shift+P): every command, searchable by name.
- **Terminal** (Ctrl+`): opens or hides the terminal.

Install only the languages you need; the [Languages](/eurAIkaLab/languages/) page covers each one.

## 3. Add skills

A skill is a folder holding a `SKILL.md` file of instructions (and sometimes scripts) that teaches the agent one task, run with a slash command. To install the eurAIkaLab skills:

1. Download or clone [the repository](https://github.com/euraika-sciences/eurAIkaLab).
2. Copy the skill folders you want from `skills/` into `~/.gemini/config/skills/` (on Windows, `C:\Users\<you>\.gemini\config\skills\`). Each skill keeps its own folder, e.g. `~/.gemini/config/skills/plot/SKILL.md`.
3. **Restart Antigravity.** Skills are loaded when it starts.

The [Skills](/eurAIkaLab/skills/) page describes each one.

## 4. Add rules (optional)

Rules are standing instructions the agent follows in every chat. Antigravity reads global rules from `~/.gemini/GEMINI.md`. The repository's `rules/` folder holds three you can copy into that file, in whole or in part:

| File | What it does | Recommended? |
|---|---|---|
| `verify-before-claim.md` | The agent checks menu paths, settings, flags and function names against local docs or the web before stating them, and names its source | Yes |
| `working-agreement.md` | The agent asks before every install, file write or config change, and shows the command or diff first | If you want more control at the cost of more confirmations |
| `toolchain-notes.template.md` | A template for notes about your own machine (paths, versions, known fixes) | Fill in only what applies |

Read a rule before you add it: rules change how the agent behaves everywhere, and nothing is installed for you. All rules share a limited space in the agent's context, so keep them short.

## 5. Check your setup

With the `check-setup` skill installed, type `/check-setup` in the agent chat. It runs a read-only script and reports each component as **INSTALLED**, **NOT INSTALLED** or **BROKEN**, including the links between tools and the Antigravity extensions. NOT INSTALLED is fine for anything you don't use. Add `-deep` to also test the Julia–Wolfram link live.
