---
layout: page
title: Blog
title_hi: ब्लॉग
permalink: /blog/
---
{% comment %} parts of a series are listed through their cover {% endcomment %}
{% assign posts = site.posts | where_exp: "p", "p.part == nil" %}
<p class="blog-switch"><a href="{{ '/soliloquy/' | relative_url }}">{% include t.html en="Go to soliloquy" hi="स्वगत पर जाएँ" %}{% include arrow.html %}</a></p>
{% include post-list.html posts=posts %}
