---
title: Changelog
layout: layouts/base.njk
eleventyExcludeFromCollections: true

---

<div id="changelog"> 

 ## Changelog  

Just a way to look back on all the updates I have made. I'll add every main update. Unless I forget.

  {%- for changelog in changelog reversed -%}

    <p><strong><time>{{ changelog.date }}</time></strong> 
    <span>{{ changelog.update }}</span></p>

  {%- endfor -%}

</div> 