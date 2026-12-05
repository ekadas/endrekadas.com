---
layout: page
title: DIY
permalink: /diy/
---

<h1>DIY</h1>
<ul>
{% for project in site.diy %}
  <li><a href="{{ project.url }}">{{ project.title }}</a></li>
{% endfor %}
</ul>
