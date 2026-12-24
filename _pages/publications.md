---
layout: page
permalink: /publications/
title: Presentations
description: 
nav: true
nav_order: 2
---

<!-- FORCE DARK MODE ONLY -->
<script>
  document.documentElement.setAttribute("data-theme", "dark");
</script>

<!--NAV BAR STYLING -->
<style>
  /* LIGHT MODE */
  #navbar {
    background-color: #1c1c1c !important;
  }

  #navbar a,
  #navbar .navbar-brand,
  #navbar .navbar-brand *,
  #navbar .nav-link,
  #navbar button,
  #navbar i,
  #navbar svg {
    color: white !important;
  }

  #navbar .navbar-nav .active,
  #navbar .navbar-nav .active a,
  #navbar .navbar-nav a.active,
  #navbar .navbar-nav .active .nav-link {
    color: var(--global-theme-color) !important;
  }

  /* DARK MODE */
  html[data-theme="dark"] #navbar {
  background: #e8e8e8 !important;
  background-color: #e8e8e8 !important;
  opacity: 1 !important;
  filter: none !important;
}

  html[data-theme="dark"] #navbar a,
  html[data-theme="dark"] #navbar .navbar-brand,
  html[data-theme="dark"] #navbar .navbar-brand *,
  html[data-theme="dark"] #navbar .nav-link,
  html[data-theme="dark"] #navbar button,
  html[data-theme="dark"] #navbar i,
  html[data-theme="dark"] #navbar svg {
    color: #1c1c1c !important;
  }

  html[data-theme="dark"] #navbar .navbar-nav .active,
  html[data-theme="dark"] #navbar .navbar-nav .active a,
  html[data-theme="dark"] #navbar .navbar-nav a.active,
  html[data-theme="dark"] #navbar .navbar-nav .active .nav-link {
    color: var(--global-theme-color) !important;
  }
</style>

<!-- HEADER STYLING -->

<style>
/* Remove space above page title */
main {
  padding-top: 0 !important;
}

main .container {
  padding-top: 0 !important;
}

.post {
  margin-top: 0 !important;
  padding-top: 0 !important;
}

.post-header {
  background-color: var(--global-theme-color);
  width: 100vw;
  margin-left: calc(50% - 50vw);
  margin-top: -50px !important;
  box-sizing: border-box;
  padding: 20px max(20px, calc((100vw - 930px) / 2));
  margin-bottom: 40px;
  display: flex;
  align-items: center;
  min-height: 0;
  height: auto;
  justify-content: center;
}

.post-header .post-title {
  color: white !important;
  text-align: center !important; 
  margin: 0 !important;
  padding: 0 !important;
  line-height: 1.2 !important;
}

</style>


<style>

.publications ol.bibliography {
  margin-top: -60px;
}

.publications ol.bibliography li .row {
  width: 95%;
  margin-left: 5%;
}

.publications ol.bibliography li .row .col-sm-8,
.publications ol.bibliography li .row .col-sm-10 {
  flex: 0 0 100%;
  max-width: 100%;
}
</style>

<!-- _pages/publications.md -->

<div class="publications">

<!-- <h2>Presentations</h2> -->

{% bibliography --query @*[category=presentation] %}

</div>

<!--
<h2>Publications</h2>

{% bibliography --query @*[category=publication] %}

-->
