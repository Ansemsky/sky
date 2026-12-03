---
title: Andrew Young — Auto Trade, EVs & Car Finance
---

<div class="hero">
  <img src="{{ '/assets/images/la-sunset.jpg' | relative_url }}" alt="Golden hour in Los Angeles">
  <h1>Andrew Young</h1>
  <p class="tagline">Auto trade veteran. Lived &amp; worked in China — 安德鲁·杨. Los Angeles.</p>
  <p>Notes on electric vehicles, car finance without the fog, road trips, and the years that connected two car cultures.</p>
</div>

## Latest articles

<ul class="post-list">
{% for post in site.posts limit: 5 %}
  <li>
    <span class="date">{{ post.date | date: "%B %-d, %Y" }}</span>
    {% if post.categories %}<span class="cat"> · {{ post.categories | first }}</span>{% endif %}
    <br><a class="title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <p>{{ post.excerpt | strip_html | truncate: 160 }}</p>
  </li>
{% endfor %}
</ul>

## What I write about

- **EV Scene** — what the electric shift looks like from the driver's seat and the sales desk.
- **Car Finance** — the numbers behind a car deal, explained the way I'd explain them to a friend.
- **Road Trips** — highways, charging stops, and golden hours.
- **China Years** — stories from years of living and working in China.

Short notes go to [Instagram](https://www.instagram.com/andrewyoung.la) and [TikTok](https://www.tiktok.com/@andrewyoung.la); the longer versions live here.
