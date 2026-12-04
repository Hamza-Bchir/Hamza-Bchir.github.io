---
layout: about
title: about
permalink: /
#subtitle: <a href='#'>Affiliations</a>. Address. Contacts. Motto. Etc.

profile:
  align: right
  image: hamza_bchir.jpg
  image_circular: false # crops the image to make it circular
  more_info: >

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

# News IS shown, but by the "News" section in the text below (so it sits above Blog and Contact).
# Keep `enabled: false`: true would make the theme add a second copy at the very bottom.
# `scrollable` and `limit` are still used by the News section.
announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: # leave blank to include all the news in the `_news` folder (or put a number, e.g. 5)

# Off: replaced by the Blog section below.
latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

Hi! I am Hamza<br>

I am a second-year master's student in Deep Learning at Université de Montréal, under the supervision of [Esma Aïmeur](https://scholar.google.ca/citations?user=rBTFbxYAAAAJ&hl=en).

I am interested in making generative models safer and more trustworthy by developing efficient and effective methods to cope with undesirable knowledge and capabilities. I study in particular Machine Unlearning.

{% comment %}
Publications section: switched off until there are entries in _bibliography/papers.bib.
To turn it back on: delete the "comment" / "endcomment" lines around it, and set
nav: true in _pages/publications.html to bring back the menu button.

<!-- ===================== Publications (from _bibliography/papers.bib) ===================== -->
<section id="publications" class="home-section" markdown="0">
  <h2>Publications</h2>
  <hr>
  {% bibliography --template bib_row --group_by none %}
</section>
{% endcomment %}

<!-- ===================== News (from _news/, newest first) ===================== -->
<section id="news" class="home-section" markdown="0">
  <h2>News</h2>
  <hr>
  <ul class="home-news">
    {% assign news_items = site.news | sort: 'date' | reverse %}
    {% for item in news_items limit: page.announcements.limit %}
      <li><span class="home-news-date">{{ item.date | date: '%B %Y' }}:</span> {{ item.content | remove: '<p>' | remove: '</p>' | strip }}</li>
    {% endfor %}
  </ul>
</section>

<!-- ===================== Blog (from _posts/, newest first) ===================== -->
<section id="blog" class="home-section" markdown="0">
  <h2>Blog</h2>
  <hr>
  <ul class="home-list">
    {% for post in site.posts %}
      {% include post_row.liquid post=post %}
    {% endfor %}
  </ul>
</section>

<!-- ===================== Contact ===================== -->
<section id="contact" class="home-section" markdown="0">
  <h2>Contact</h2>
  <hr>
  <p>Email: <code class="home-email">hamza [dot] bchir [at] umontreal [dot] ca</code></p>
</section>

<style>
  /* Styles for the homepage sections above. Colors use the theme's variables, so dark mode works. */
  .home-section { margin-top: 2.5rem; scroll-margin-top: 70px; } /* 70px = room for the fixed menu bar */
  .home-section h2 { color: var(--global-theme-color); margin-bottom: 0; }
  .home-list, .home-section ol.bibliography { list-style: none; padding: 0; margin: 0; }
  .home-row { display: flex; gap: 2rem; align-items: flex-start; padding: 1rem; margin: 0 -1rem; border-radius: 6px; color: var(--global-text-color); }
  .home-row-link, .home-row-link:hover { text-decoration: none; color: var(--global-text-color); }
  .home-row-link:hover { background-color: var(--global-code-bg-color); }
  .home-row-thumb { flex: 0 0 28%; }
  .home-row-thumb img { width: 100%; height: auto; border-radius: 4px; }
  .home-row-body { flex: 1; min-width: 0; }
  .home-row-title, .home-row-title a { color: var(--global-theme-color); font-weight: 600; font-size: 1.1rem; }
  .home-row-meta { color: var(--global-text-color-light); }
  .home-row-desc { margin-top: 0.75rem; }
  .home-email { color: var(--global-text-color-light); background: none; }
  .home-news { list-style: none; padding: 0; margin: 1rem 0 0; }
  .home-news li { margin-bottom: 0.5rem; }
  .home-news-date { font-weight: 600; }
  @media (max-width: 576px) {
    .home-row { flex-direction: column; gap: 0.75rem; }
    .home-row-thumb { flex-basis: auto; width: 100%; }
  }
</style>
