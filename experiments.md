---
layout: default
title: Experimental Research
permalink: /experiments/
description: Ongoing exploratory research in short time series, environmental monitoring and distributed embedded intelligence by Daniel Cisternas.
---

<div class="page-intro">
  <p class="eyebrow">Independent experimental work</p>
  <h1>Experimental Research</h1>
  <p>Ongoing projects in scientific computing, environmental sensing and distributed embedded intelligence. This page documents research activity and general observations, rather than unpublished results.</p>
</div>

{% include experimental-cards.html %}

<section class="home-section research-log" aria-labelledby="log-heading">
  <div class="section-heading">
    <h2 id="log-heading">Research log</h2>
  </div>
  {% for post in site.posts %}
  {% if post.research_log == true %}
  <article class="log-entry" id="{{ post.log_anchor | default: post.slug | escape }}">
    <time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%d %B %Y" }}</time>
    <div>
      <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
      <p>{{ post.summary | escape }}</p>
      {% if post.figure %}
      {% include research-figure.html entry=post %}
      {% endif %}
    </div>
  </article>
  {% endif %}
  {% endfor %}
  <p class="research-note">These observations are descriptive and preliminary. Unpublished datasets, methods, quantitative results and scientific conclusions are not presented here.</p>
</section>
