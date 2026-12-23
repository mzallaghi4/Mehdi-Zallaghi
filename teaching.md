---
title: Teaching
permalink: /teaching/
description: "Teaching experience of Mehdi."
---
{%- assign items = site.data.teaching -%}
{%- if items and items.size > 0 %}
<ul class="entries">
{%- for t in items %}
  <li class="entry">
    <p class="entry-title">{{ t.course }}</p>
    <p class="entry-meta">
      {%- if t.role %}{{ t.role }}{% endif -%}
      {%- if t.role and t.institution %}, {% endif -%}
      {%- if t.institution %}{{ t.institution }}{% endif -%}
      {%- if t.term %} · {{ t.term }}{% endif -%}
    </p>
    {%- if t.materials != blank %}
    <p class="entry-links"><a href="{% if t.materials contains '://' %}{{ t.materials }}{% else %}{{ t.materials | relative_url }}{% endif %}">Course materials</a></p>
    {%- endif %}
  </li>
{%- endfor %}
</ul>
{%- else %}
Teaching information has not been added yet.
{%- endif %}
