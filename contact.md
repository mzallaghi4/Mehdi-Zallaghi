---
title: Contact
permalink: /contact/
description: "Contact Mehdi about academic and professional collaborations in optimization, machine learning, and quantitative finance."
---
I welcome conversations about academic and professional collaborations, especially those that connect optimization, machine learning, and quantitative finance.

{%- assign shown = 0 -%}
<ul class="contact-list">
{%- if site.contact.email != blank %}
  {%- assign shown = shown | plus: 1 %}
  <li>Email: <a href="mailto:{{ site.contact.email }}">{{ site.contact.email }}</a></li>
{%- endif %}
{%- for p in site.profiles %}
  {%- if p.url != blank %}
  {%- assign shown = shown | plus: 1 %}
  <li><a href="{{ p.url }}" rel="me">{{ p.name }}</a></li>
  {%- endif %}
{%- endfor %}
</ul>
{% if shown == 0 %}Contact details will be added soon.{% endif %}
