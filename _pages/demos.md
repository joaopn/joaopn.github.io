---
title: "Demos"
permalink: /demos/
wide: true
---
{%- assign demos = site.pages | where: "layout", "demo" | sort: "made" | reverse -%}
{% for d in demos %}
<div class="dcard">
  <img src="{{ d.url | append: d.cover | relative_url }}" width="{{ d.cover_width }}" height="{{ d.cover_height }}" alt="{{ d.cover_alt | escape }}">
  <div><a class="stretch" href="{{ d.url | relative_url }}" target="_blank" rel="noopener"><b>{{ d.title }}</b></a><div class="x">{{ d.summary }}</div></div>
</div>
{% endfor %}
