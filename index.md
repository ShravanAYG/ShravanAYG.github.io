---
layout: default
---

## Welcome to my website
<img src="/assets/shravan-ay.jpg" alt="Cropped section" style="width: 362px; height: 465px; object-fit: none; object-position: -127px -484px;" width="40%"> 

Hello I am Shravan A Y.

I post stuff which I find interesting here. Here are some of my notable projects and doohickeys which I have come up:

### Notable Projects
- **[distZIP](https://github.com/ShravanAYG/distZIP):** A network-distributed file compressor software
- **[Neptune](https://github.com/ShravanAYG/Neptune):** Standalone, data-driven functional emulator for a configurable tensor/GPU-like instruction set architecture
- **[INS4Droid](https://github.com/ShravanAYG/INS4Droid):** Inertial navigation system using built-in Android sensors

## Blog Posts

{% for post in site.posts %}
- **{{ post.date | date: "%b %-d, %Y" }}** — [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}

