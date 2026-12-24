---
layout: page
permalink: /teaching/
title: Teaching
description: 
nav: true
nav_order: 5
calendar: true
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
.teaching-divider {
  border: 0;
  border-top: 1px solid var(--global-divider-color);
  margin: 1.5rem 0;
}
</style>


<hr class="teaching-divider">

## Teaching Assistantships

<br>

#### MSE 433: Applications of Management Engineering
**Graduate Teaching Assistant**  
University of Waterloo, Winter 2027

<br>

#### MSE 100: Management Engineering Concepts
**Head Graduate Teaching Assistant**  
University of Waterloo, Fall 2026

**Undergraduate Teaching Assistant**  
University of Waterloo, Fall 2025

<br>

#### MSE 121: Introduction to Computer Programming
**Undergraduate Teaching Assistant**  
University of Waterloo, Fall 2025

<br>

<hr class="teaching-divider">

## Guest Lectures

#### MSE 302: Engineering Design Methods
**Design Communication**  
University of Waterloo, Fall 2026


<!--

This page displays a collection of courses with detailed schedules, materials, and resources. You can organize your courses by years, terms, or topics.

{% include calendar.liquid calendar_id='test@gmail.com' timezone='Asia/Shanghai' %}

{% include courses.liquid %}
-->
