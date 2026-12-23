---
title: Publications
permalink: /publications/
description: "Publications and preprints by Mehdi."
---
{%- assign pubs = site.data.publications -%}
{%- if pubs and pubs.size > 0 %}
<ul class="entries">
{%- assign sorted = pubs | sort: "year" | reverse -%}
{%- for p in sorted %}
  {% include publication.html pub=p %}
{%- endfor %}
</ul>
{%- else %}
No publications are listed yet. This page will be updated as work becomes available.
{%- endif %}
