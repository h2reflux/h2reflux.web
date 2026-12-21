---
title: Eventi
permalink: /eventi/
---
{% assign oggi = site.time | date: "%Y-%m-%d" %}
{% assign eventi = site.eventi | sort: "date" %}

## Prossimi eventi
<ul class="list">
{% for e in eventi %}{% assign d = e.date | date: "%Y-%m-%d" %}{% if d >= oggi %}
  <li><span class="meta">{{ e.date | date: "%d/%m/%Y" }}{% if e.luogo %} · {{ e.luogo }}{% endif %}</span><br><a href="{{ e.url | relative_url }}">{{ e.title }}</a></li>
{% endif %}{% endfor %}
</ul>

## Eventi passati
<ul class="list">
{% for e in eventi reversed %}{% assign d = e.date | date: "%Y-%m-%d" %}{% if d < oggi %}
  <li><span class="meta">{{ e.date | date: "%d/%m/%Y" }}{% if e.luogo %} · {{ e.luogo }}{% endif %}</span><br><a href="{{ e.url | relative_url }}">{{ e.title }}</a></li>
{% endif %}{% endfor %}
</ul>
