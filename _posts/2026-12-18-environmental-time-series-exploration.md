---
layout: default
title: "Clustering five-point temperature records"
date: 2026-12-18
permalink: /experiments/log/environmental-time-series-exploration/
research_log: true
log_anchor: short-time-series
area: short-time-series
area_name: Short Time Series Analysis
stage: Exploratory analysis
summary: "I clustered the same 140 outdoor temperature records several times. Four runs returned five groups, but they disagreed about which records belonged together."
description: "An exploratory study of how a compatibility threshold and random seeds affect clustering of five-point outdoor temperature records with stsclust."
---
<article class="reading">
  <a class="return" href="/experiments/short-time-series/">← Short Time Series Analysis</a>
  <h1>{{ page.title | escape }}</h1>
  <div class="byline"><time datetime="2026-12-18">18 December 2026</time><span>Exploratory analysis · Revised 2 January 2027</span></div>
  <p class="standfirst">Four runs gave me five groups each. When I checked which temperature records stayed together, the apparent consistency began to unravel.</p>
  <p>I started with a question about shape. If the air warms and cools in the same way on two occasions, should those records belong together even if one starts several degrees warmer?</p>
  <p>In our <a href="https://arxiv.org/abs/2611.33623">clinical preprint</a>, we compare short glucose and insulin curves measured around a common event, an oral glucose load. My outdoor station has no equivalent starting signal. A window might begin halfway through a warming period or just before the temperature falls. I wanted to see how the grouping behaved when I chose the start of each record by the clock.</p>

  <h2>From a sensor stream to five readings</h2>
  <p>I used the outdoor station’s BMP280 temperature channel. I took the median reading in each minute, kept only complete 20-minute windows and sampled each window at 0, 5, 10, 15 and 20 minutes. That left 140 short records. Consecutive windows shared an endpoint, so these records are not 140 independent weather events.</p>

  <h2>What counts as the same shape?</h2>
  <figure style="margin-bottom:1.3em">
    <img src="/assets/images/temperature-offset-example.webp" width="1240" height="550" alt="Two invented five-point curves follow identical rises and falls. Curve B stays a constant distance c above A at every reading.">
    <figcaption class="visual-note">Illustrative example. B is A shifted upward by a constant <i>c</i>. The numbers mark reading order. Both curves are synthetic.</figcaption>
  </figure>
  <p>Five readings give four successive changes. If <i>x</i><sub>i</sub> is a temperature reading, its first difference is the next reading minus the current one. A constant shift <i>c</i> cancels out.</p>
  <div style="background:var(--wash);padding:1.1em .6em;border-radius:8px;text-align:center;font:500 clamp(1rem,3vw,1.3rem)/1.7 var(--serif)" aria-label="Adding the same constant to both readings leaves their difference unchanged">
    <span style="display:inline-block">(<i>x</i><sub>i+1</sub> + <i>c</i>) − (<i>x</i><sub>i</sub> + <i>c</i>)</span> <span style="display:inline-block">= <i>x</i><sub>i+1</sub> − <i>x</i><sub>i</sub></span>
  </div>
  <p style="margin-top:1em">The two records can therefore have identical changes at different temperatures. In this experiment, the discrete Sobolev distance also gives weight to the readings themselves and to second differences, which capture how the changes evolve. A vertical shift still contributes to the distance. Matching directions alone cannot guarantee a shared group.</p>

  <h2>One setting changed the picture</h2>
  <p>I ran <code>stsclust</code> on the same records with five random seeds at each of two settings. The parameter <code>n_min</code> controls how many records must support a candidate trend class during clustering. It does not specify the number of groups to return.</p>
  <figure>
    <table style="border-collapse:collapse;width:100%;font-size:.94rem;text-align:left;line-height:1.5">
      <caption style="text-align:left;font-weight:600;margin-bottom:.7em">Temperature records assigned in each run</caption>
      <thead style="background:var(--wash)"><tr><th scope="col" style="padding:.7em .4em"><code>n_min</code></th><th scope="col" style="padding:.7em .4em">Groups returned</th><th scope="col" style="padding:.7em .4em">Assigned</th></tr></thead>
      <tbody>
        <tr style="border-bottom:1px solid var(--rule)"><th scope="row" style="padding:.8em .4em">10</th><td style="padding:.8em .4em">One in all five runs</td><td style="padding:.8em .4em">137–139 of 140</td></tr>
        <tr style="border-bottom:1px solid var(--rule)"><th scope="row" style="padding:.8em .4em">4</th><td style="padding:.8em .4em">Five in four runs, four in one</td><td style="padding:.8em .4em">140 of 140</td></tr>
      </tbody>
    </table>
    <figcaption class="visual-note">Group counts exclude unassigned records. Both settings used the same five seeds and the same input windows.</figcaption>
  </figure>
  <p style="margin-top:1em">With the higher threshold, one group covered almost the entire sample. That made coverage a poor guide to how much structure the method distinguished. With the lower threshold, I could ask a more specific question. Did the runs that returned five groups agree on their members?</p>

  <h2>Counting groups misses a change in membership</h2>
  <figure>
    <div style="background:var(--wash);padding:clamp(12px,4vw,28px);border-radius:10px">
      <div style="display:grid;grid-template-columns:auto 1fr 1fr;gap:12px;align-items:center;text-align:center;font-weight:600">
        <span style="text-align:left">Run 1</span>
        <span style="padding:.8em .2em;border:1px solid var(--rule);border-radius:24px;background:var(--paper)"><b style="color:var(--link)">A</b>&nbsp; B</span>
        <span style="padding:.8em .2em;border:1px solid var(--rule);border-radius:24px;background:var(--paper)">C&nbsp; D</span>
        <span style="text-align:left">Run 2</span>
        <span style="padding:.8em .2em;border:1px solid var(--rule);border-radius:24px;background:var(--paper)"><b style="color:var(--link)">A</b>&nbsp; C</span>
        <span style="padding:.8em .2em;border:1px solid var(--rule);border-radius:24px;background:var(--paper)">B&nbsp; D</span>
      </div>
    </div>
    <figcaption class="visual-note">Illustrative example with four fictional records. Each outline encloses a group. A shares a group with B in the first run and with C in the second. Both runs still have two groups.</figcaption>
  </figure>
  <p style="margin-top:1em">I compared the four five-group partitions using the adjusted Rand index (ARI). It measures agreement in how pairs of records are grouped, accounting for chance and ignoring the names of the groups. Identical partitions score 1.</p>
  <p>Across the six pairwise comparisons, <strong>ARI ranged from 0.405 to 0.602</strong>. Even when the group count stayed fixed, changing the seed changed which records were grouped together. These six comparisons reuse the same four runs.</p>

  <h2>How well separated were the groups?</h2>
  <p>For each of the five runs at <code>n_min = 4</code>, I also used average-linkage hierarchical clustering on the same distance matrix, cutting the tree at the group count returned by <code>stsclust</code>. I then compared mean silhouette scores, which describe how close a record is to its own group relative to the nearest alternative.</p>
  <p>The hierarchical partition scored higher in all five comparisons. The median of the five mean silhouettes was <strong>0.365 for average linkage and 0.123 for <code>stsclust</code></strong>. Silhouette measures separation under the chosen distance. It does not directly test agreement in local trend directions. With only one group at the higher threshold, silhouette was undefined.</p>

  <h2>What I would check next</h2>
  <p>I would first shift the window boundaries and repeat the comparison on separate days. If the same readings fall on opposite sides of a window boundary, a turn in the original record can disappear from the short curve. This pilot varied the seed and the support threshold while keeping those boundaries fixed. It leaves open whether any of the groups recur under a different choice of starting time.</p>
  <p class="visual-note"><strong>Source and scope.</strong> This is an independent environmental pilot. The <a href="https://arxiv.org/abs/2611.33623">preprint by Kettlitz et al. (2026)</a> describes the clinical method. The <a href="https://github.com/dmonarchc/stsc-ogtt/tree/main/stsclust">Python implementation</a> is public. The station measurements and individual assignments remain private, so the numerical results cannot be reproduced from this page alone.</p>
  <p class="back"><a href="/experiments/short-time-series/">← Back to Short Time Series Analysis</a></p>
</article>
