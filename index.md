---
layout: default
title: Todos los recursos gratis
---

# Los recursos que prometimos al aire 🎙️

Aquí están las guías, plantillas y resúmenes de cada episodio de **Hablemos de plata**, el podcast de Choché Romano y Gus de Liber Financultura. Elegí el episodio que escuchaste (o el tema que te interesa):

{% assign ordenados = site.recursos | sort: "date" | reverse %}
<ul class="tarjetas">
{% for recurso in ordenados %}
  <li>
    <span class="meta">{{ recurso.date | date: "%d/%m/%Y" }}{% if recurso.episodio_titulo %} · {{ recurso.episodio_titulo }}{% endif %}</span>
    <a class="titulo" href="{{ recurso.url | relative_url }}">{{ recurso.title }}</a>
    {% if recurso.description %}<p>{{ recurso.description }}</p>{% endif %}
    {% if recurso.descargable %}<span class="pildora">📥 Incluye: {{ recurso.descargable }}</span>{% endif %}
  </li>
{% endfor %}
</ul>

{% if site.recursos.size == 0 %}
*Muy pronto publicaremos los primeros recursos.*
{% endif %}
