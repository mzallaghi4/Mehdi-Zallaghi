---
title: Notes
permalink: /notes/
description: "Technical notes by Mehdi on mathematics, code, and research."
---
{%- assign notes = site.notes | sort: "date" | reverse -%}
{%- if notes.size > 0 %}
<ul class="entries">
{%- for n in notes %}
  <li class="entry">
    <p class="entry-title"><a href="{{ n.url | relative_url }}">{{ n.title }}</a></p>
    <p class="entry-meta">{% if n.date %}{{ n.date | date: "%-d %B %Y" }}{% endif %}{% if n.tags and n.tags.size > 0 %} · {{ n.tags | join: ", " }}{% endif %}</p>
    {%- if n.summary %}<p>{{ n.summary }}</p>{% endif %}
  </li>
{%- endfor %}
</ul>
{%- else %}
No notes have been published yet.
{%- endif %}
