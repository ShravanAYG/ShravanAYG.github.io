---
layout: default
---

## Welcome to my website
I post stuff which I fine interesting here. Here are some of my notable projects and doohickeys which I have come up:

### Notable projects
### Notable Projects
- **[distZIP](https://github.com):** A network-distributed file compressor software
- **[Neptune](https://github.com):** Standalone, data-driven functional emulator for a configurable tensor/GPU-like instruction set architecture
- **[INS4Droid](https://github.com):** Inertial navigation system using built-in Android sensors

## Blog Posts

{% for post in site.posts %}
- **{{ post.date | date: "%b %-d, %Y" }}** — [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}

