---
title: News
permalink: /news/
---
<ul class="list">
{% for post in site.posts %}
  <li>
    <span class="meta">{{ post.date | date: "%d/%m/%Y" }}</span><br>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    {{ post.excerpt }}
  </li>
{% else %}
  <li>Nessuna news per ora.</li>
{% endfor %}
</ul>
