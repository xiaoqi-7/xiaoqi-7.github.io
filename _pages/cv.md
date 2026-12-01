---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 6
description: Curriculum vitae of Yiqi Wang.
---

<!-- Full-window PDF below the fixed navbar; covers the page header and footer. -->
<style>
  .post-header { display: none; }
  #cv-frame {
    position: fixed;
    left: 0;
    right: 0;
    bottom: 0;
    top: 57px;
    width: 100%;
    height: calc(100vh - 57px);
    z-index: 1040;
    background: var(--global-bg-color);
  }
</style>

<object id="cv-frame" data="{{ '/assets/pdf/Yiqi_Wang_CV.pdf' | relative_url }}?v=web1#navpanes=0" type="application/pdf">
  <p class="p-3">Your browser cannot display the PDF. <a href="{{ '/assets/pdf/Yiqi_Wang_CV.pdf' | relative_url }}">Download the CV</a> instead.</p>
</object>

<script>
  // Start the PDF exactly at the bottom edge of the navbar, whatever its height.
  (function () {
    function fit() {
      var nav = document.querySelector("nav.fixed-top");
      var frame = document.getElementById("cv-frame");
      var top = nav ? nav.getBoundingClientRect().bottom : 57;
      frame.style.top = top + "px";
      frame.style.height = window.innerHeight - top + "px";
    }
    fit();
    window.addEventListener("resize", fit);
  })();
</script>
