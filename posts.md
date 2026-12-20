---
layout: page
title: Posts
permalink: /posts/
---

All eurAIka articles and updates, newest first. The 2024 posts describe the first version of eurAIka and are also listed in the [archive](/archive/).

{% assign current_year = "" %}{% for post in site.posts %}{% assign y = post.date | date: "%Y" %}{% if y != current_year %}{% assign current_year = y %}

## {{ y }}
{% endif %}
- {{ post.date | date: "%-d %b %Y" }}: [{{ post.title }}]({{ post.url | relative_url }}){% if post.description %}. {{ post.description }}{% endif %}{% endfor %}
