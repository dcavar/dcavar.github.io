---
layout: default
title: "Blog - Damir Cavar"
date: 2026-12-21
author: Damir Cavar
description: "Blog posts by Damir Cavar covering Quantum AI, Quantum Computing, Natural Language Processing, Machine Learning, Knowledge Graphs, and research updates."
keywords: "Damir Cavar, Blog, Quantum AI, Quantum Computing, Natural Language Processing, NLP, Machine Learning, Knowledge Graphs, Computational Linguistics"
---

## Blog

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      ({{ post.date | date: "%Y-%m-%d" }})
    </li>
  {% endfor %}
</ul>
