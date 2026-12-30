---
title: Gaming
layout: layouts/base.njk
---

## Gaming

Thought I might start up a little gaming blog, talking about what I am playing and what I am enjoying etc. 

<ul class="no-bullets">
  {% for post in collections.gaming reversed %}
  <li>
    <img class="{{ post.data.icon }}" src="/images/blog/{{ post.data.icon }}.png"> <a href="{{ post.url }}">{{ post.data.title }}</a>
  </li>
  {% endfor %}
</ul>

