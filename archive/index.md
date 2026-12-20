---
layout: page
title: Archive
permalink: /archive/
---

These pages and posts record the first version of **eurAIka** (2023–2024): a planned research platform built on Obsidian, with three modules (The Whiteboard, The Librarian and The Coder). That platform was not released. They are kept here for reference. The current work is [eurAIkaLab](/eurAIkaLab/).

![The 2024 eurAIka interface](/assets/img/site/eurAIka-main.webp)

The planned 2024 eurAIka interface.
{:.figcaption}

## The 2024 modules

- [The Whiteboard](/archive/the-whiteboard/): concept mapping, equations, citations and collaboration
- [The Librarian](/archive/the-librarian/): literature search, summaries and bibliographies
- [The Coder](/archive/the-coder/): natural-language coding across languages
- [FAQ](/archive/faq/): questions and answers about the 2024 plan

## Posts

{% for post in site.posts %}{% assign y = post.date | date: "%Y" %}{% if y == "2024" %}
- {{ post.date | date: "%-d %b %Y" }}: [{{ post.title }}]({{ post.url | relative_url }}){% endif %}{% endfor %}

© eurAIka sciences 2024
