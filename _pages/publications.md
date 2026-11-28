---
layout: page
permalink: /publications/
title: Publication List
nav: true
nav_order: 2

scholar:
  sort_by: [year, month]
  order: descending
---

{% include bib_search.liquid %}

<div class="publications">

{% include publication_contributions.liquid %}
{% bibliography %}

</div>
