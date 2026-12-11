---
layout: page
title: IT
permalink: /categories/IT/
---

<ul class="card-list">
{%- for post in site.categories['IT'] -%}
{%- include post-card.html post=post -%}
{%- endfor -%}
</ul>
