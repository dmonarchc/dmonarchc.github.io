---
layout: research-note
title: Checking the continuity of environmental records
date: 2026-12-30
permalink: /experiments/log/environmental-station-monitoring/
research_log: true
log_anchor: environmental-monitoring
area: environmental-monitoring
area_name: Environmental Monitoring
stage: Ongoing monitoring
summary: I check whether the indoor and outdoor stations preserve a usable history of temperature and humidity readings.
description: I check whether the indoor and outdoor stations preserve a usable history of temperature and humidity readings.
question: When a station reports a reading now, how can I tell whether it also recorded the preceding hours?
illustration: /assets/images/environment.webp
illustration_alt: Two small sensor enclosures, one open to show a board, display and sensors.
illustration_caption: Indoor and outdoor monitoring stations
input_a: Expected reading times
input_b: Saved timestamps
measure: Which intervals have a reading?
caption: The comparison concerns record coverage. The boxes represent timing information for one station at a time.
---

## Why continuity matters

A working display gives me a view of the present. To study how a room warms up or how humidity changes outdoors, I also need a record of what happened between visits to the station.

## What I’m checking

I monitor temperature and humidity at two locations. For each station, I compare the times when I expected a reading with the timestamps in its local record. I’m looking for gaps in coverage. A missing entry alone cannot tell me whether the sensor, storage or another part of the system was responsible.
