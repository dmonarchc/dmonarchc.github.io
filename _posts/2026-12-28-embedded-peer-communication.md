---
layout: research-note
title: Checking communication between embedded devices
date: 2026-12-28
permalink: /experiments/log/embedded-peer-communication/
research_log: true
log_anchor: embedded-peer-communication
area: embedded-intelligence
area_name: Distributed Embedded Intelligence
stage: Network setup
summary: I examine what each device can report about sending a message and receiving one from a peer.
description: I examine what each device can report about sending a message and receiving one from a peer.
question: How can I check that a message sent by one device reaches another?
illustration: /assets/images/hive.webp
illustration_alt: Three development boards arranged in a triangle with dotted links between them.
illustration_caption: A network of ESP32-S3 boards
input_a: Sender’s record
input_b: Receiver’s record
measure: Can the exchange be traced at both ends?
caption: The diagram shows the two perspectives used to check communication. It does not depict a recorded exchange.
---

## Why both devices matter

Each board has its own view of an exchange. The sender can report that it tried to send a message. The receiving board can report whether it registered one. A check of the sender alone leaves the second part of the exchange open.

## What I’m checking

I inspect the communication records on the boards separately. For a given direction of communication, I look for evidence of reception on the other device. I also consider the reverse direction because each board can act as a sender or a receiver.
