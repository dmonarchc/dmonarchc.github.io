---
layout: default
title: Home
permalink: /
description: Daniel Cisternas — software engineer and research contributor in scientific computing, machine learning and time series analysis. Explore publications, software and current experiments.
---

<div class="hero">
  <div class="hero-copy">
    <p class="eyebrow">Software Engineer &amp; Research Contributor</p>
    <h1>Daniel Cisternas</h1>
    <p class="hero-subtitle">Scientific computing, machine learning and distributed systems.</p>
    <p class="hero-description">I am a software engineer with approximately 10 years of professional experience in software development, cloud engineering, distributed systems and data engineering. I am currently pursuing a degree in Computer Engineering at Universidad Mayor, Chile, and contributing to scientific research in time series analysis and machine learning.</p>
    {% include profiles.html %}
  </div>
  <div class="hero-portrait">
    <img src="{{ '/assets/images/profile.webp' | relative_url }}" alt="Portrait of Daniel Cisternas" width="480" height="480" fetchpriority="high">
  </div>
</div>

<section class="home-section" aria-labelledby="publication-heading">
  <div class="section-heading">
    <h2 id="publication-heading">Research &amp; publications</h2>
    <a class="section-link" href="{{ '/research/' | relative_url }}">View research <span aria-hidden="true">→</span></a>
  </div>
  <article class="publication">
    <div class="publication-meta"><span class="status-label">Preprint · 2026</span><span>Submitted for peer review</span></div>
    <h3>Clustering Short Time Series through Discrete Sobolev Distances and Trend Compatibility</h3>
    <p>Research on mathematical and computational methods for short time series clustering, with applications to clinical glucose and insulin data.</p>
    <div class="action-links">
      <a class="primary-link" href="https://arxiv.org/abs/2611.33623">Read preprint <span aria-hidden="true">↗</span></a>
      <a class="outline-link" href="https://github.com/dmonarchc/stsc-ogtt">Source code <span aria-hidden="true">↗</span></a>
      <a class="outline-link" href="https://zenodo.org/records/25217803">Zenodo <span aria-hidden="true">↗</span></a>
    </div>
  </article>
</section>

<section class="home-section" aria-labelledby="experimental-heading">
  <div class="section-heading">
    <h2 id="experimental-heading">Experimental research</h2>
    <a class="section-link" href="{{ '/experiments/' | relative_url }}">Experiments &amp; log <span aria-hidden="true">→</span></a>
  </div>
  {% include experimental-cards.html %}
</section>

<section class="home-section" aria-labelledby="interests-heading">
  <h2 id="interests-heading">Research interests</h2>
  <ul class="topics">
    <li>Machine Learning</li>
    <li>Scientific Computing</li>
    <li>Time Series Analysis</li>
    <li>Computational Mathematics</li>
    <li>Distributed Systems &amp; Edge AI</li>
  </ul>
</section>
