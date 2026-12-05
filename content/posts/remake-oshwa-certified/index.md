+++
title = "REMAKE is OSHWA-certified"
date = 2026-12-05
draft = false
description = "REMAKE has received OSHWA certification US002880. A short update on open hardware, the board I'm using, and what's waiting for the new year."
[taxonomies]
tags = ["embedded", "keyboards", "hardware", "open-source"]
+++

[REMAKE](@/posts/remake-introducing/index.md), my 36-key wireless split
keyboard, is now **certified open-source hardware** by the
[Open Source Hardware Association](https://oshwa.org/). The certification
was approved on **December 4, 2026**, with the identifier
**[US002880][certification]**.

The keyboard has a number now. Fortunately, it didn't need another key.

<!-- more -->

## Open means the editable files, too

The [certification record][certification] covers **REMAKE version 0.3**.
The [hardware repository][hardware] includes the editable KiCad board and
schematic, FreeCAD case sources, assembly instructions, and fabrication
exports. Gerbers are useful for ordering boards but they wouldn't
allow you to make your own changes to the design.

The hardware uses **CERN-OHL-S-2.0**, the RMK-based Miryoku firmware uses
**MIT**, and the documentation is available under **CC-BY-SA-4.0**.
Third-party components keep their own licences and notices.

The certification mark and assigned identifier are now in the README,
schematic, and both sides of the PCB silkscreen. This recognizes the
project's open-source hardware compliance, not electrical safety, radio
performance, or mechanical fit. Those still need their own checks.

## Since the first post

The biggest change isn't in a render: **I'm using REV 0.2 now**. When I
wrote the introduction, physical validation was still ahead of me. The
repository now records REV 0.2 as fully validated.

Meanwhile, the next revision has been getting some attention:

- Refined PCB outlines and preliminary FreeCAD cases, including a shelf
  to support the board. PCB v0.3 uses **Case v1.0**; the case and PCB
  version numbers are separate.
- Battery receptacles moved **4 mm upward** to give the leads more slack.
- Tidier silkscreen, shared logo artwork, and the certification markings.
- A **`make production`** entry point shared by local builds and release
  CI. It derives the revision from Git and builds the checked fabrication
  bundle in a temporary project, without rewriting the editable sources.

The [v0.3 prerelease][release] has the design sources and exports to
inspect. REV 0.3 and the marking update, REV 0.3.1, still await physical
validation. An open-hardware certificate doesn't turn a prototype into a
tested assembly.

I'm leaving REV 0.3 for the new year. For now, I'll keep using REV 0.2
and enjoy this milestone: a small keyboard of my own, with the sources
available for someone else to make it theirs.

[certification]: https://certification.oshwa.org/us002880.html
[hardware]: https://github.com/6mil-Labs/remake
[release]: https://github.com/6mil-Labs/remake/releases/tag/v0.3
