---
title: Home
hide_title: true
---
<section class="hero">
  <div>
    <h1>Idrogeno verde dalle acque reflue</h1>
    <p>H2REFLUX trasforma un rifiuto in una risorsa: acque reflue civili e industriali, pretrattate con un processo di ossidazione avanzata a bassissimo consumo energetico, diventano l'alimentazione di elettrolizzatori per produrre H₂ e O₂.</p>
    <a class="btn" href="{{ '/progetto/' | relative_url }}">Scopri il progetto</a>
  </div>
  <img src="{{ '/assets/img/logo.jpg' | relative_url }}" alt="Logo H2REFLUX">
</section>

<div class="stats">
  <div class="stat"><b>15–18 L</b> di acqua dolce risparmiati per ogni kg di H₂</div>
  <div class="stat"><b>0,05–0,1 kWh/m³</b> consumo dell'AOP innovativo, contro 1–100 kWh/m³ degli AOP tradizionali</div>
  <div class="stat"><b>fino a 100%</b> di rimozione di contaminanti persistenti (antibiotici, farmaci, fenoli)</div>
  <div class="stat"><b>−10% LCOH</b> eliminando il trasporto dell'acqua verso l'elettrolizzatore</div>
</div>

## Ultime news

<ul class="list">
{% for post in site.posts limit:3 %}
  <li><span class="meta">{{ post.date | date: "%d/%m/%Y" }}</span><br><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
<a href="{{ '/news/' | relative_url }}">Tutte le news →</a>
