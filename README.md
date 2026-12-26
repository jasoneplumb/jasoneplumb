# Jason E. Plumb

**Systems & Performance Architect | Spatial Computing · Edge AI · Embedded Systems · Observability**

I design and build tools and systems for data driven decision making. My work spans hardware, firmware, runtimes, and application software, with a focus on measurable performance and reliable execution.

Previously 26 years at Intel (1999–2025), working on RealSense camera and motion-sensor pipelines, CPU/GPU performance tools, and pre-silicon runtime software. Eight US patents in AR/VR, 3D graphics, and performance analysis.

I use AI to explore alternatives quickly and measurement to decide between them. I distinguish demonstrated results from hypotheses, and document the evidence, limitations, and reproducible procedures.

[Portfolio](https://jasoneplumb.com) · [Edge Harmonics](https://edgeharmonics.com) · [Published research](https://doi.org/10.5281/zenodo.21894658)

## Selected engineering work

### Spatial computing and edge AI

- **[spatial-ai-perf-slice](https://github.com/jasoneplumb/spatial-ai-perf-slice)** — Stage-aware profiling of CenterPoint LiDAR detection, with synthetic-input cost models tested on held-out inputs and measured CPU offload. Structural profiling, not an accuracy or representative performance benchmark.
- **[rk3576-measurement-harness](https://github.com/jasoneplumb/rk3576-measurement-harness)** — Reproducible Rockchip NPU concurrency, quantization, DDR-frequency, and keyword-spotting energy studies.
- **[edge-efficiency-lab](https://github.com/jasoneplumb/edge-efficiency-lab)** — Independent instrumentation for whole-board energy and wake behavior, starting with Arduino UNO Q. Wake validation and measurement-fixture development.

### Runtime systems and observability

- **[cyclescope](https://github.com/jasoneplumb/cyclescope)** — C++20 tracing with bounded per-thread buffers, Perfetto output, and measured instrumentation overhead.
- **[taskloom](https://github.com/jasoneplumb/taskloom)** — Header-only C++20 concurrency primitives, including a Chase–Lev work-stealing deque and explicit memory-ordering contracts.
- **[edge-audio](https://github.com/jasoneplumb/edge-audio)** — Deterministic C11 audio ingestion, explicit sample clock, bounded queues, bit-exact host replay, and an ESP32-S3 adapter.
- **[tumbller](https://github.com/jasoneplumb/tumbller)** — Bare-metal self-balancing robot firmware with cascaded PID control and host-side closed-loop plant simulation.

### AI execution governance and verification

- **[Execution Authority Control Loop](https://github.com/jasoneplumb/exe-auth-ctrl-loop)** — Open-source research prototype for fail-closed AI execution. Models propose actions; a separate authority controller and gateway enforce policy, short-lived single-use permissions, signed approvals, and synchronous revocation. [Defensive disclosure](https://doi.org/10.5281/zenodo.21894658) · [Software DOI](https://doi.org/10.5281/zenodo.21983061)
- **[speccheck](https://github.com/jasoneplumb/speccheck)** — Deterministic specification conformance reporting linking requirements, implementation citations, and test results.

## Applied systems

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.infobento.com/"><img src="docs/images/infobento-editor-display-thumb.jpg" alt="InfoBento eInk display on a desk below a monitor running the InfoBento editor, both showing the date, a horoscope reading, and hourly and daily forecasts" width="100%"></a>
      <br><sub><b><a href="https://github.com/jasoneplumb/infobento.com">infobento.com</a></b>: eInk display (date, horoscope reading, hourly and daily forecasts) laid out in the web editor shown above it, driven by a TypeScript web service and ESP32 firmware.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.webmap.dev/"><img src="docs/images/webmap-thumb.jpg" alt="webmap.dev in a browser on a portrait monitor, showing satellite imagery of Hillsboro, Oregon with labeled route overlays" width="100%"></a>
      <br><sub><b><a href="https://github.com/jasoneplumb/webmap.dev">webmap.dev</a></b>: TypeScript PWA for GPS navigation and offline maps (satellite imagery with a route overlay shown), running with no account and no server-side user data.</sub>
    </td>
  </tr>
</table>

## Intel, 1999 – 2025

Software Architect

- **RealSense and spatial computing:** high-throughput, low-latency camera and motion-capture pipelines, traced from sensor and firmware up through application software. Lead developer on Intel® RealSense™ camera/sensor drivers, SDK, examples, and documentation. Partnered with 3D Systems on face and object scanning. Co-invented Portable Virtual Reality and Augmented Reality System. Led the Shockwave 3D extension to Macromedia Director 8.5; later contributed to Universal 3D (ECMA-363), the format Adobe Acrobat 7 used for interactive 3D in PDF.
- **Performance tooling:** timeline visualization for traced multithreaded execution in GPA Task Analyzer; very-low-overhead compiler instrumentation, with tracing for sequence and sampling for representative statistics. ETW capture, symbolic stack analysis, DXR frameworks, GPU memory analysis, and Clang-based graphics-API capture generation.
- **Embedded and pre-silicon:** firmware, emulation, SDKs, and host/device messaging for Larrabee, with lock-free scheduling and a from-scratch OpenCL simulator to validate runtime behavior before hardware existed.

**Patents:** eight US patents across six inventions, assigned to Intel: US 6771841 (Bounding Shape for a Collection of Points), 6927757 (Camera Driven Virtual Workspace Management), 6975328 / 7098925 / 7245305 (Shading of Images Using Texture), 7113618 (Portable Virtual Reality), 7301547 (Augmented Reality System), 8826234 (Relational Modeling for Performance Analysis of Multi-Core Processors).

**Awards:** Intel Achievement Award (processor-scalable 3D playback on the web) • PAE Excellence Award • PCV, DPD, VCSD, and Visual Computing Products Recognition Awards (RealSense capture and SDK, lock-free scheduler, OpenCL on Android/Atom).

**Education:** B.S., Computer Science and Engineering, Santa Clara University. Certifications: AI Everywhere (Intel), Neural Networks Theory and Applications (Udemy), Certified Scrum Product Owner (Scrum Alliance).
