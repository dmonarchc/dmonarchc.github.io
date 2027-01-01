---
layout: research-note
title: Following message activity over time
date: 2026-12-30
permalink: /experiments/log/continuous-agent-observation/
research_log: true
log_anchor: embedded-intelligence
area: embedded-intelligence
area_name: Distributed Embedded Intelligence
stage: Extended observation
summary: I track message reception during longer sessions to describe when individual agents are active.
description: I track message reception during longer sessions to describe when individual agents are active.
question: Once the boards can communicate, how does their activity vary over the course of a session?
illustration: /assets/images/agent-session.webp
illustration_alt: Close view of a microcontroller on a workbench with a second board in the background.
illustration_caption: An embedded device during a monitoring session
input_a: When messages arrive
input_b: Which agent receives them
measure: How is activity distributed over time?
caption: The diagram identifies the two parts of a reception record relevant to this question. It contains no event sequence.
---

## Why a session matters

A single exchange can help me check connectivity. A longer session raises a different question. Two devices could receive the same total number of messages while receiving them at very different times.

## What I’m measuring

I follow message reception on each agent across successive observation periods. I’m interested in how activity is distributed over the session and how that timing compares across devices. Message activity alone cannot tell me what an agent has learned.
