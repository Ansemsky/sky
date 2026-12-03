---
title: Articles
permalink: /articles/
---

# Articles

{% assign cats = "EV Scene,Car Finance,Road Trips,China Years" | split: "," %}
{% for cat in cats %}
## {{ cat }}
<ul class="post-list">
{% for post in site.categories[cat] %}
  <li>
    <span class="date">{{ post.date | date: "%B %-d, %Y" }}</span>
    <br><a class="title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <p>{{ post.excerpt | strip_html | truncate: 160 }}</p>
  </li>
{% endfor %}
</ul>
{% endfor %}
