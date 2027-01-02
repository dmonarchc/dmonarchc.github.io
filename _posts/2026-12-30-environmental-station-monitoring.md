---
layout: default
title: "Building two ESP32 weather stations"
date: 2026-12-30
permalink: /experiments/log/environmental-station-monitoring/
research_log: true
log_anchor: environmental-monitoring
area: environmental-monitoring
area_name: Environmental Monitoring
stage: Ongoing monitoring
summary: "How I built indoor and outdoor ESP32 stations and chose two ways to keep readings during a network outage."
description: "Sensors, sampling intervals and storage strategies for two ESP32 weather stations."
---
<article class="reading">
  <a class="return" href="/experiments/environmental-monitoring/">← Environmental Monitoring</a>
  <h1>{{ page.title | escape }}</h1>
  <div class="byline"><time datetime="2026-12-30">30 December 2026</time><span>Ongoing monitoring · Revised 2 January 2027</span></div>
  <p class="standfirst">I built two ESP32 stations to monitor the air indoors and outdoors. Both can keep taking readings when Wi-Fi drops. Where those readings go depends on which station you open.</p>
  <figure class="setup">
    <img src="{{ '/assets/images/environment.webp' | relative_url }}" alt="Two sensor enclosures, one open to show the electronics." width="800" height="450">
    <figcaption class="visual-note">Indoor and outdoor stations · AI-generated illustration</figcaption>
  </figure>
  <h2>Inside each station</h2>
  <p>Each ESP32 reads three sensors and drives a small SSD1306 OLED display. I can check the latest readings at the enclosure even when the server is unreachable.</p>
  <ul>
    <li><strong>DHT11</strong> measures relative humidity and air temperature.</li>
    <li><strong>BMP280</strong> measures atmospheric pressure and provides a second temperature reading. I keep the two temperature channels separate so I can trace each value back to its sensor.</li>
    <li><strong>BH1750</strong> measures illuminance in lux.</li>
  </ul>
  <p>Outdoors, I added a soil probe. The ESP32 averages 16 readings from its analog input to reduce short-term fluctuations. I store that average as a raw value because I haven’t calibrated the probe for this soil.</p>
  <figure class="setup">
    <img src="{{ '/assets/images/station-layout.svg' | relative_url }}" alt="Both ESP32 boards connect to a DHT11, BMP280, BH1750 and OLED. The outdoor board also connects to an analog soil probe and a microSD module over SPI." width="640" height="620">
    <figcaption class="visual-note">Hardware overview. The dashed lines show the outdoor additions. The indoor station buffers records in the ESP32’s RAM. Lines show component connections, not individual wires or pin assignments.</figcaption>
  </figure>
  <h2>Three clocks for three tasks</h2>
  <p>The display refreshes every second so its clock can tick between sensor readings. The ESP32 polls the sensors every three seconds. Every 30 seconds, it takes the latest values and prepares one record for storage and transmission.</p>
  <p>That distinction matters when reading the log. Each row is a snapshot. A brief change can appear on the screen and disappear before the next row is saved.</p>
  <h2>When Wi-Fi drops</h2>
  <p>Both stations send a copy of each record to a Flask server over Wi-Fi. I gave each station a separate way to retain readings during an interruption.</p>
  <p><strong>Outdoors, I write to microSD first.</strong> The ESP32 appends a row to a CSV file before it tries to contact the server. If the network is down, I can still retrieve the rows that were successfully written to the card.</p>
  <p><strong>Indoors, I queue records in RAM.</strong> I designed the firmware to forward up to ten records at a time to a separate storage device over Wi-Fi. It removes a batch from the queue only after the receiver confirms it. If confirmation never arrives, the queue can hold 480 records, or four hours at the current interval.</p>
  <p>Once the queue fills, the station keeps the pending records and counts each new record it has to discard. A power cut clears the queue. Only the outdoor station can recover its locally saved history from the card after a restart.</p>
  <h2>Recovering without a site visit</h2>
  <p>I let the firmware retry unavailable sensors and reconnect to Wi-Fi on separate schedules. If the main loop stalls, a 15-second watchdog can restart the ESP32. Both boards support over-the-air updates so I can change the firmware without opening the enclosures.</p>
  <p class="back"><a href="/experiments/environmental-monitoring/">← Back to Environmental Monitoring</a></p>
</article>
