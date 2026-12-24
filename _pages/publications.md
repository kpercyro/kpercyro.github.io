---
layout: page
permalink: /publications/
title: Research Outputs
description: Presentations and publications in reversed chronological order
nav: true
nav_order: 2
---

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

<h2>Presentations</h2>

{% bibliography --query @*[category=presentation] %}

</div>

<!--
<h2>Publications</h2>

{% bibliography --query @*[category=publication] %}

-->
