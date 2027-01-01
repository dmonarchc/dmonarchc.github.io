---
layout: research-note
title: Comparing short temperature records
date: 2026-12-18
permalink: /experiments/log/environmental-time-series-exploration/
research_log: true
log_anchor: short-time-series
area: short-time-series
area_name: Short Time Series Analysis
stage: Exploratory analysis
summary: I use outdoor temperature records to explore what it means for two short curves to have a similar shape.
description: I use outdoor temperature records to explore what it means for two short curves to have a similar shape.
question: If two temperature records start at different levels, can they still describe a similar change over time?
illustration: /assets/images/series.webp
illustration_alt: Stylized lines tracing different paths across a blue background.
illustration_caption: An illustration of curve shapes
input_a: Temperature record A
input_b: Temperature record B
measure: How similar are the changes in direction?
caption: The two records stand for any pair of short sequences. The diagram illustrates the comparison question.
---

## Why shape matters

A temperature reading tells me how warm it was at one moment. A short sequence lets me ask a different question. Did the temperature keep moving in one direction, or did it turn back? With only a few readings, each observation contributes to how I describe the curve.

## What I’m comparing

I use short records from an outdoor station to explore this question with the Python library `stsclust`. I’m interested in how the groups of records reflect similarities in the direction of change. This gives me a way to study curve comparison outside the clinical setting of our [preprint](/research/).
