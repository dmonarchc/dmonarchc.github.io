---
layout: default
title: Do the agents still recognize earlier messages?
date: 2026-12-30
permalink: /experiments/log/continuous-agent-observation/
research_log: true
log_anchor: embedded-intelligence
area: embedded-intelligence
area_name: Distributed Embedded Intelligence
stage: Extended observation
summary: I compared live exchanges with earlier messages interpreted by saved versions of each receiver. Some answers changed while the agents kept communicating successfully.
description: I compared live exchanges with earlier messages interpreted by saved versions of each receiver. Some answers changed while the agents kept communicating successfully.
---
<article class="reading">
  <a class="return" href="/experiments/embedded-intelligence/">← Distributed Embedded Intelligence</a>
  <h1>{{ page.title | escape }}</h1>
  <div class="byline"><time datetime="2026-12-30">30 December 2026</time><span>Extended observation · Revised 2 January 2027</span></div>
  <p class="standfirst">Two agents can agree on a message today even if they would disagree about one they exchanged yesterday. I wanted to know whether that distinction mattered in my three-board network.</p>
  <figure class="setup">
    <img src="/assets/images/agent-session.webp" alt="Close view of a microcontroller on a workbench with a second board in the background." width="800" height="450">
    <figcaption class="visual-note">An embedded device during a monitoring session · AI-generated illustration</figcaption>
  </figure>
<h2>What counts as an answer?</h2>
  <p>In each round, one agent chooses a hidden target with two parts. Each part has three possible values. The sender transmits a short sequence of symbols, which I call a phrase. The receiver tries to recover both parts from that phrase.</p>
  <p>For example, imagine a square on a grid. The sender knows the row and column. The receiver sees only the phrase and guesses a square. It can get the row right and the column wrong. The feedback distinguishes those cases, which lets each agent adjust its choices during training.</p>
  <h2>Three kinds of rounds</h2>
  <p>I interleave three modes in the same session. The agents begin with prior training, and they keep training between evaluations.</p>
  <ul>
    <li><strong>Training.</strong> The sender can try a different phrase or change the order of its symbols. The receiver can explore alternative answers. Both use feedback to update their scores.</li>
    <li><strong>Evaluation.</strong> The agents use their current preferences without deliberate exploration. The reply tells me how well they coordinate at that moment. This round leaves their phrase and decoding scores unchanged.</li>
    <li><strong>Control.</strong> The sender picks an existing phrase independently of the target. The receiver still sees a familiar kind of signal, but the sender has broken the link between the signal and the answer.</li>
  </ul>
  <p>Evaluation and control rounds use direct ESP-NOW delivery. During training, the firmware can also try a mailbox on a station when one is available. I keep delivery failures separate from incorrect guesses.</p>
  <h2>What changed during live exchanges</h2>
  <p>The agents generally recovered the intended targets in evaluation. When I broke the link between phrase and target in the control rounds, their answers fell back to roughly what I would expect from guessing.</p>
  <p>Meanwhile, the scores inside each receiver kept changing. I could see this even across stretches where the receiver answered every evaluation correctly. Often the same answer stayed ahead while the scores behind it shifted. Occasionally, a different answer moved into the lead.</p>
  <h2>Testing earlier phrases again</h2>
  <p>Live evaluation has a blind spot. The sender chooses what to say from its current repertoire. If it stops using a phrase, ordinary exchanges may never reveal how the receiver would interpret it today.</p>
  <p>I kept a fixed set of earlier phrases, each paired with its original receiver and target. I then used saved versions of that receiver’s decoding table to reconstruct the answer it would favor at different points. I did this offline, without sending those phrases back into the network.</p>
  <p><strong>The agents continued to coordinate in live rounds, yet some earlier phrases no longer pointed to their original targets.</strong> I also saw changes in the other direction, where a previously incorrect interpretation became correct.</p>
  <p>Changes away from the original target were more common among phrases that had dropped out of the sender’s repertoire. I checked membership at the end of the observation period, so I cannot tell whether the sender stopped using a phrase before or after the receiver’s preference changed.</p>
  <h2>How far the observation goes</h2>
  <p>These observations come from one network with prior training. They show why I check current coordination and recognition of earlier phrases separately. A change in the preferred answer alone cannot tell me why it changed.</p>
  <p class="back"><a href="/experiments/log/embedded-peer-communication/">Setup · Building a three-agent network with ESP32-S3 boards</a></p>
  <p><a href="/experiments/embedded-intelligence/">← Back to Distributed Embedded Intelligence</a></p>
</article>
