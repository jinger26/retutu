# reTutu

### A wearable archive of collective memories.

<img src="images/reTutu_concept.png" align="right" width="42%" alt="reTutu concept illustration">

*What if we could wear our memories, and let them speak?*

**reTutu** is an open-source wearable instrument exploring the relationship between sound, memory, movement, and textiles.

Inspired by [Benoît Maubrey's Audio Ballerinas](https://benoitmaubrey.com/audio-ballerinas/), this project reimagines how garments can become interfaces between the human body and its sonic environment with new tools I learned from Fabricademy and new products offered by Seeed Studio in 2026/27.

Through digital fabrication, electronic textiles, and interactive sound, reTutu explores how individual memories can become collective experiences.

<br clear="all">

---

## The Five REs

- **re**member — the sounds and memories we carry.
- **re**cord — the voices of humans and other species.
- **re**play — the moments we have collected.
- **re**connect — with one another, across species and places.
- **re**imagine — what a garment can become.


## Mycelium of Memories

Drawing inspiration from mycelial networks and my collaboration with UK artist Rachel Taylor on collective memory, I envision each modular textile piece carrying an individual sound memory.

Together, these fragments form a growing, interconnected archive of human and more-than-human experiences.



> *Every sound is a memory. Every memory is a connection.*



## Interactive Project Dashboard

Explore the design process, hardware architecture, manufacturing plans, and development progress.

**[Launch reTutu Dashboard →](https://jinger26.github.io/retutu/)**

## Why I chose reSpeaker Flex

I want reTutu to listen as well as play. For the wearable prototype I’ve chosen the [reSpeaker Flex XVF3800 Circular 4 with XIAO ESP32S3](https://www.seeedstudio.com/reSpeaker-Flex-XVF3800-Circular-4-with-XIAO-ESP32S3-p-6739.html). The four microphones give me a way to explore where a sound comes from. The onboard XIAO can control playback, so I can begin with one controller and leave the separate MP3 player out of the skirt.

**V0.1 · A shadow plays the music box**

My first bench test will use one Grove Light Sensor and a short recording stored in flash. Covering the sensor should start playback once. Holding a hand still should never restart the sample. Lifting it should stop playback and prepare the next trigger.

1. Check the [Flex I²S firmware and playback example](https://wiki.seeedstudio.com/respeaker_flex_xiao_introduction/). Test at low volume through the 3.5 mm output before fitting a speaker.
2. Confirm an exposed ADC input, its voltage range and the sensor output. Measure ambient light and hand shadow before setting the trigger threshold.
3. Repeat the gesture 20 times, logging missed triggers, false starts and playback delay. These tests are planned, with results still to come.

**Next experiment · Listening through the skirt**

Could applause on my left send a pulse of light along the embroidered branches on that side? I plan to test the microphone array with my WS2813 LEDs, first on the bench and then on the body. I’ll compare results while standing and turning, with and without fabric noise and speaker playback.

**Future workshop edition · A simpler instrument**

For a workshop, I want participants to build one playable panel. My proposed kit pairs the [$1 XIAO CH32X035](https://wiki.seeedstudio.com/xiao-ch32x035-getting-started/) with a Grove Light Sensor, [Grove MP3 V3](https://wiki.seeedstudio.com/Grove-MP3-v3/), microSD card and speaker. The dollar refers only to the controller. I still need to verify the player’s interface and logic levels. This version would teach the same gesture without requiring the microphone array.

## Development Roadmap

- [ ] V0.1 — Light-triggered sound playback
- [ ] V0.2 — Test directional lighting with the microphone array and WS2813 LEDs
- [ ] V0.3 — Modular textile interfaces
- [ ] V0.4 — Interspecies sound library
- [ ] V0.5 — Collective memory network
- [ ] V1.0 — Fully wearable performance prototype

## Inspiration & Acknowledgements

### Artistic Inspiration

[**Benoît Maubrey**](https://benoitmaubrey.com/)  
[Audio Ballerinas](https://benoitmaubrey.com/audio-ballerinas/)

reTutu is an independent exploration inspired by Maubrey's pioneering work in electroacoustic clothing and sound performance.

### Collaboration

- Rachel Taylor — Mycelium & Collective Memory
- Interspecies Project — Future sound collection

### Development Framework

- [AI Digital Fabrication](https://github.com/mouseart2025/ai-digital-fabrication)
- [Seeed Studio](https://www.seeedstudio.com/)
- [Fabricademy](https://textile-academy.org/)

## Documentation

- [Fabricademy Final Project](https://class.textile-academy.org/2027/jinger-zeng/project/)
- [Interactive Engineering Dashboard](https://jinger26.github.io/retutu/)

---

**Created by [Jinger Zeng](https://github.com/jinger26)**  
Fabricademy 2027

*Remember. Record. Replay. Reconnect. Reimagine.*
