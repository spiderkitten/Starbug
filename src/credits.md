---
layout: layouts/base.njk
title: Credits
eleventyExcludeFromCollections: true
---
<div class="bullets">

## Site Credits

Everything this site is made with.

 

### Site Wide

- site style is by FlamedFury from their <a href="https://flamedfury.com/guides/11ty-homepage-neocities-2026/">11ty tutorial</a> with a few minor changes by me
- <a href="https://codepen.io/heydon/pen/pgBBdR">CSS only, automated, and accessible external link icon</a> code by Heydon
- <a href="https://www.cattocss.com">Swing code</a> css to make the buttons swing on hover  

### Images 
- UFO on 404 page by <a href="https://www.flaticon.com/free-sticker/ufo_7690954">Flaticon</a>
- this is fine cat with frypan in the placeholder image on recipe pages is from <a href="https://www.flaticon.com/free-sticker/cooking_4743087">Flaticon</a> (placeholder image made by me) 
- admin star on guestbook page by <a href="https://www.flaticon.com/free-icon/star_1828884">flaticon</a>

### Guestbook / Comments 

<div class="highlight">Note: on neocities, Virtual Observer's guestbook/comment system requires either a free neocities account that was created **prior to 2024**, or a premium neocities account. this is due to neocities' content security protocol for newer accounts.</div> 

- <a href="https://virtualobserver.moe/ayano/comment-widget">Virtual Observer's neocities comment widget</a>  
- <a href="https://frills.dev/blog/231023-add-moderation-to-comment-widget/">Frill's Guide to adding moderation to Virtual Observer's comment widget</a>
- <a href="https://loveberry.nekoweb.org/resources/snippets/guide/admin/">Loveberry's Admin Mark for Virtual Observer's comment widget</a>

### Credits Page  
- Counter on Credits page <a href="https://daniele63.com/coding_tricks#visitorCounterDiv">tutorial</a>  by Daniele 

 
### Other 

 <figcaption>And a huge thankyou to the  <span id="visitorCounter"></span> people who <rainbow-text>volunteered</rainbow-text> to be ritually sacrificed so that this site could be created. I <span style="color:red;">&#9829;</span> you.</figcaption>

 

<!--
counter tutorial
https://daniele63.com/coding_tricks#visitorCounterDiv
-->
<script>
  const VISITOR_COUNTER = document.getElementById("visitorCounter");

  let xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function () {
    if (this.readyState == 4 && this.status == 200) {
      // Get the data
      let site_data = JSON.parse(this.responseText);
      // Add commas
      let num_arr = site_data.info.views.toString().split("");
      let num_str = "";
      for (i = 0; i < num_arr.length; i++) {
        num_str += num_arr[i];
        if ((num_arr.length - 1 - i) % 3 == 0 && num_arr.length - 1 - i != 0) {
          num_str += ",";
        }
      }
      // Add result to html
      VISITOR_COUNTER.innerHTML = num_str;
    }
  };
  xhttp.open(
    "GET",
    "https://weirdscifi.ratiosemper.com/neocities.php?sitename=starbug",
    true
  );
  xhttp.send();
</script>
 
