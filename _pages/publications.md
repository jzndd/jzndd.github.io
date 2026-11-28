---
layout: page
permalink: /publications/
title: Publication List
post_class: publication-list-page
nav: true
nav_order: 2

scholar:
  sort_by: [year, month]
  order: descending
---

<div class="publications publication-cards">
  <div class="publication-list-controls">
    {% include publication_contributions.liquid %}
    {% include bib_search.liquid %}
  </div>
  {% bibliography %}
</div>
