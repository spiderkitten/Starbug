---
title: Post Archive
layout: layouts/base.njk
---

## Blog 

These are all of my blog posts, enjoy!

<ul class="no-bullets">
  {% for post in collections.posts reversed %}
  <li>
    <img class="{{ post.data.icon }}" src="/images/blog/{{ post.data.icon }}.png"> <a href="{{ post.url }}">{{ post.data.title }}</a>
  </li>
  {% endfor %}
</ul>