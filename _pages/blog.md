---
layout: page
title: Blog
permalink: /blog/
nav: true
nav_order: 3
description: Ensaios e anotações sobre ciência e humanidades.
---

{% if site.posts.size > 0 %}
<ul class="post-list">
  {% for post in site.posts %}
  <li class="mb-4">
    <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
    <p>{{ post.description | default: post.excerpt | strip_html | truncate: 240 }}</p>
    <small>{{ post.date | date: "%d/%m/%Y" }}</small>
  </li>
  {% endfor %}
</ul>
{% else %}
Ainda não há artigos publicados nesta seção. Os estudos temáticos estão disponíveis no [índice da biblioteca](/estudos/).
{% endif %}
