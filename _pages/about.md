---
layout: about
title: About
permalink: /
subtitle: 

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <!-- 
    <p>555 your office number</p>
    <p>123 your address street</p>
    <p>Waterloo, State 12345</p>
    -->

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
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

<!-- MAKES TITLE WHITE -->
<style>
  .post-header .post-title,
  .post-header .post-title * {
    color: white !important;
  }
</style>


Hi, I'm Kate! I'm a Master's student in [Management Science and Engineering](https://uwaterloo.ca/management-science-engineering/graduate-studies/future-students/programs#research) at the University of Waterloo, where I am co-supervised by [Dr. Sharon Ferguson](https://www.uwshare-lab.ca/) and [Dr. Ada Hurst](https://uwaterloo.ca/management-science-engineering/profile/adahurst).


My research interests lie at the intersection of human-computer interaction (HCI), design, and engineering education. I'm particularly interested in how generative AI is changing the way people design and learn, and how we can develop AI-supported tools that better account for users' needs and contexts.

I have been involved in teaching at the University of Waterloo as a Graduate Teaching Assistant for MSE 100: Management Engineering Concepts. This is a first-year course that introduces students to engineering design, problem-solving, and foundational management engineering concepts. My teaching responsibilities have included delivering lectures, leading tutorials and labs, developing course materials, and grading.

I previously completed my BASc in [Management Engineering](https://uwaterloo.ca/engineering/future-students/management-engineering) at Waterloo, where I developed a strong interest in human-centered design. Beyond research, I'm passionate about student mentorship, and I'm actively involved in the engineering community through student leadership and outreach initiatives. Outside of academics, you can usually find me playing rugby!

<!--
#Write your biography here. Tell the world about yourself. Link to your favorite [subreddit](https://www.reddit.com). You can put a picture in, too. The code is already in, just name your picture `prof_pic.jpg` and put it in the `img/` folder.

#Put your address / P.O. box / other info right below your picture. You can also disable any of these elements by editing `profile` property of the YAML header of your `_pages/about.md`. Edit `_bibliography/papers.bib` and Jekyll will render your [publications page](/al-folio/publications/) automatically.

#Link to your social media connections, too. This theme is set up to use [Font Awesome icons](https://fontawesome.com/) and [Academicons](https://jpswalsh.github.io/academicons/), like the ones below. Add your Facebook, Twitter, LinkedIn, Google Scholar, or just disable all of them.
-->
