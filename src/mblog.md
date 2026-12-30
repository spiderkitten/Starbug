---
layout: layouts/base.njk
title: Microblog
description: 
eleventyExcludeFromCollections: true
---

 

## Microblog 

This is my personal version of twitter I guess. Just my place for very short, mostly stupid thoughts. Not tagged or sorted by anything than date. 

 
    {%- for mblog in mblog reversed %}
<p><strong>{{mblog.date}}</strong>
<span>{{mblog.content}}</span><p>
    {%- endfor %}
  
 

