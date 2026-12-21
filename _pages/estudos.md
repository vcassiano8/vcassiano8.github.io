---
layout: page
title: Estudos
permalink: /estudos/
nav: true
nav_order: 2
description: Biblioteca de estudos organizada por área do conhecimento.
---

A biblioteca reúne **171 estudos**. Durante a migração, as páginas existentes são mantidas nos seus caminhos originais; esta página funciona como índice temático.

{% assign categories = "Biologia,Filosofia,História,Literatura,Metodologia científica" | split: "," %}
{% for category in categories %}
  {% assign items = site.data.studies | where: "category", category | sort: "title" %}
  {% if items.size > 0 %}
## {{ category }} ({{ items.size }})

<ul class="list-unstyled">
  {% for item in items %}
  <li class="mb-2"><a href="{{ item.url | relative_url }}">{{ item.title }}</a></li>
  {% endfor %}
</ul>
  {% endif %}
{% endfor %}
