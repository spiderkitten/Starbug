---
title: Guest Book
layout: layouts/base.njk
eleventyExcludeFromCollections: true
---

<style>
  [href^="http"]:not([href*="flap"]):not(:has(img))::after {
    content: none !important;
    display: none !important;
  }
</style>


### Guestbook 

<div class="textbox">

Thanks for visiting my site! Feel free to leave a comment below. Don't forget to link your website so I can visit yours!
</div>

<div id="c_widget"></div>
<script src="js/comment-widget.js"></script>
