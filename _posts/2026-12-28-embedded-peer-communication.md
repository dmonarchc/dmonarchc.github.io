---
layout: default
title: Building a three-agent network with ESP32-S3 boards
date: 2026-12-28
permalink: /experiments/log/embedded-peer-communication/
research_log: true
log_anchor: embedded-peer-communication
area: embedded-intelligence
area_name: Distributed Embedded Intelligence
stage: Network setup
summary: How I configured three MicroPython boards to exchange signals over ESP-NOW and checked each step of a round trip.
description: How I configured three MicroPython boards to exchange signals over ESP-NOW and checked each step of a round trip.
---
<article class="reading">
  <a class="return" href="/experiments/embedded-intelligence/">← Distributed Embedded Intelligence</a>
  <h1>{{ page.title | escape }}</h1>
  <div class="byline"><time datetime="2026-12-28">28 December 2026</time><span>Network setup · Revised 2 January 2027</span></div>
  <p class="standfirst">I wanted each board to be able to start a conversation, answer a peer and learn from the reply. I built a small network I call the hive, with one agent running on each board.</p>
  <figure class="setup">
    <img src="/assets/images/hive.webp" alt="Three development boards arranged in a triangle with dotted links between them." width="800" height="450">
    <figcaption class="visual-note">A network of ESP32-S3 boards · AI-generated illustration</figcaption>
  </figure>
<h2>What runs on each board</h2>
  <p>I used three ESP32-S3 development boards, each with 16 MB of flash and 8 MB of PSRAM. All three run the same MicroPython firmware and the same agent code. Each board keeps its own state, so two boards running identical code can interpret a signal differently.</p>
  <p>Each agent maintains two tables. As a sender, it uses one to choose a short sequence of symbols for a target. As a receiver, it uses the other to infer a target from the symbols and their positions. I save checkpoints so that an agent can resume from an earlier state after a restart.</p>
  <h2>Connecting the peers</h2>
  <p>At startup, each board joins the local Wi-Fi network and attempts to set its clock using NTP. I use Wi-Fi to check device health and transfer records. For direct exchanges between agents I use ESP-NOW, so a board can send a signal straight to a peer without routing it through my computer.</p>
  <p>Each board broadcasts its presence and registers the other two as peers. I check the peer list on every board because discovery can be asymmetric. Seeing a neighbor on one board tells me only what that board has detected.</p>
  <h2>Checking a complete exchange</h2>
  <p>Suppose board A sends a phrase to board B. I use four steps to locate where an exchange stops.</p>
  <ol>
    <li><strong>Signal.</strong> A chooses a target and sends B a phrase. A keeps the target private.</li>
    <li><strong>Reply.</strong> B decodes the phrase and returns its guess.</li>
    <li><strong>Feedback.</strong> A compares the guess with the target and tells B which parts matched.</li>
    <li><strong>Acknowledgment.</strong> B confirms receipt of the feedback.</li>
  </ol>
  <p>A wrong guess can complete all four steps. Conversely, if the last acknowledgment is missing, A may already have received a correct answer. I check the reply and the acknowledgment separately before treating an exchange as a communication failure.</p>
  <h2>Keeping the records straight</h2>
  <p>I match each exchange to the sending agent, its current boot session and a sequence number. While the exchange is still in memory, that lets the receiver recognize a repeated signal and return its original guess. The receiver also marks feedback as processed so that a retry does not trigger a second update.</p>
  <p>For longer sessions, the agents send records in batches to the outdoor station for storage on microSD. This gives me a record to inspect later while each board continues to make its own decisions.</p>
  <p class="back"><a href="/experiments/log/continuous-agent-observation/">Next · Do the agents still recognize earlier messages?</a></p>
  <p><a href="/experiments/embedded-intelligence/">← Back to Distributed Embedded Intelligence</a></p>
</article>
