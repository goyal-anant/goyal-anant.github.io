---
layout: page
title: Soliloquy
title_hi: स्वगत
permalink: /soliloquy/
---
<p class="blog-switch"><a href="{{ '/blog/' | relative_url }}">{% include arrow.html dir="left" %}{% include t.html en="Back to Blog" hi="ब्लॉग पर वापस" %}</a></p>
{% assign entries = site.soliloquy | reverse %}
{% include post-list.html posts=entries %}
