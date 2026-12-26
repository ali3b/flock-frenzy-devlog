---
layout: post
title: The case of the missing sheep
date: 2026-12-26 12:07:13 +0700
phase: Playtest 1
image: /assets/phone-version.png
image_alt: The game at phone size, with a thumb stick on the left, a round bark button on the right and five sheep running from the dog.
summary: The game reaches a phone, briefly without any animals in it. Then three pretend players show us who it is really for.
---
Today the flock attempted its first migration, from a desktop computer to a telephone. Many species struggle with this journey.

<video src="{{ '/assets/playtest-1.mp4' | relative_url }}" controls muted playsinline></video>

*Everyone in this video is a computer program. The child is also a computer program, and has the attention span to prove it.*

**What broke**

- On the first phone build, touching the screen crashed the game. For a touchscreen game, this was judged suboptimal.
- With that fixed, everything worked beautifully except that there were no sheep. No dog, no fences, no barn. The build had quietly discarded the code that draws them, then reported zero errors.

Both are fixed.

**What the playtest found**

Three pretend players each tried the first wave 20 times:

- **Skilled:** 20 out of 20, typically in 11 seconds.
- **Casual:** 20 out of 20, typically in 14 seconds.
- **Child:** 5 out of 20. Selects one sheep, pursues it, barks throughout.

**What changed**

- There are now thumb controls: steer on the left, bark on the right.
- Sheep near the gate feel its gentle pull from further away. The child now succeeds 11 times out of 20, and the experts barely notice.

**Still to fix:** 11 out of 20 is not enough for a small person with big feelings. A relaxed mode with no clock is next on the list.
