# Jason E. Plumb

**Systems Architect · Edge AI · Embedded · Perception**

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.infobento.com/"><img src="https://raw.githubusercontent.com/jasoneplumb/infobento.com/mainline/docs/images/infobento-display.jpg" alt="InfoBento eInk display showing the date, weather, an on-this-day fact, and a quote" width="100%"></a>
      <br><sub><b><a href="https://github.com/jasoneplumb/infobento.com">infobento.com</a></b>: eInk display (date, weather, on-this-day fact, quote) driven by a TypeScript web service and ESP32 firmware.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/jasoneplumb/cue"><img src="https://raw.githubusercontent.com/jasoneplumb/cue/mainline/docs/images/cue-pico-board.jpg" alt="Raspberry Pi Pico W on a WuKong 2040 carrier with an 18650 cell, held to a LEGO plate with a rubber band" width="100%"></a>
      <br><sub><b><a href="https://github.com/jasoneplumb/cue">cue</a></b>: the microcontroller target. The C99 decision kernel that runs on the phone also runs on a Pico W with a WuKong 2040 carrier (buzzer, LEDs, 18650 cell).</sub>
    </td>
  </tr>
</table>

**Make complexity measurable.** AI can generate options; evidence determines which are worth pursuing.

Architect for products where hardware, firmware, and software must be designed together. Systems Architect at Edge Harmonics since 2025, prototyping embedded devices and measuring latency, throughput, and energy on hardware. Previously 20+ years at Intel as a software architect and hands-on C/C++ engineer: RealSense camera and motion-sensor pipelines for customers including 3D Systems, GPU/CPU performance tools, and pre-silicon runtime software. Eight US patents in AR/VR, 3D graphics, and performance analysis.

Portland, OR · Berkeley, CA · [Website](https://www.jasoneplumb.com/) · [LinkedIn](https://www.linkedin.com/in/jasoneplumb/)

## Edge AI, measured

- **[spatial-ai-perf-slice](https://github.com/jasoneplumb/spatial-ai-perf-slice)**: CenterPoint LiDAR detection profiled on an RTX 2060. The bottleneck moves with the input: the sparse 3D stage took 80% of model time on the initial synthetic input; the dense 2D stage took 57–71% across 90 scans with points arranged on surfaces. Stage cost models tested on held-out scans; CPU offload of sparse processing measured. [Results](https://github.com/jasoneplumb/spatial-ai-perf-slice/blob/mainline/docs/MILESTONE-0.2.md)
- **[rk3576-measurement-harness](https://github.com/jasoneplumb/rk3576-measurement-harness)**: NPU concurrency and quantization comparisons on a Rockchip RK3576, plus streaming keyword spotting with whole-board energy across duty cycles. Experiments are pre-registered; every result carries its coverage, provenance, and uncertainty. [Results](https://github.com/jasoneplumb/rk3576-measurement-harness/blob/main/docs/results-kws-stage6-energy.md)
- **[edge-audio](https://github.com/jasoneplumb/edge-audio)**: deterministic C11 audio ingest on a sample-count clock, with bounded queues that announce loss, bit-exact host replay, and an ESP32-S3 adapter.
- **[edge-efficiency-lab](https://github.com/jasoneplumb/edge-efficiency-lab)**: external shunt-and-Pico instrument for measuring suspend, wake, and energy on edge boards. First target: Arduino UNO Q. Fixture in progress.

## Runtime and embedded foundations

- **[cue](https://github.com/jasoneplumb/cue)**: one allocation-free C99 decision kernel running on phone, microcontroller, and offline replay. Equivalence verified with field traces (11k+ real-world steps, zero divergences), cross-architecture CI, and hardware-in-the-loop tests.
- **[cyclescope](https://github.com/jasoneplumb/cyclescope)**: C++20 tracing with per-thread bounded buffers, Perfetto output, and overhead benchmarks against an untraced twin.
- **[taskloom](https://github.com/jasoneplumb/taskloom)**: header-only C++20 concurrency primitives, centered on a Chase-Lev work-stealing deque with explicit memory-ordering contracts.
- **[tumbller](https://github.com/jasoneplumb/tumbller)**: bare-metal C firmware for a self-balancing robot on an ATmega328P: 200 Hz cascaded PID with a watchdog. The hardware-independent C11 control core runs closed-loop on the host against a plant model fitted to robot logs.
- **[FIW](https://github.com/jasoneplumb/FIW)**: kinship verification with frozen face encoders and a lightweight learned head. Evaluation showed fine-tuning underperformed the simpler path; family-disjoint held-out AUC-ROC **0.784**.
- **[webmap.dev](https://github.com/jasoneplumb/webmap.dev)**: production TypeScript PWA for trail navigation, with offline maps and live GPS position.

## AI agent execution authority

[**Execution Authority Control Loop**](https://github.com/jasoneplumb/exe-auth-ctrl-loop) ([v0.4.0](https://github.com/jasoneplumb/exe-auth-ctrl-loop/tree/v0.4.0)): open-source research prototype for keeping AI-initiated actions within explicit limits. Models propose; a separate controller applies policy; only the execution gateway carries out an approved action, using a short-lived, single-use permission. Signed approvals and synchronous revocation. [Defensive disclosure](https://doi.org/10.5281/zenodo.21894658)

## Engineering approach

1. Freeze a representative workload and correctness check.
2. Define the latency, throughput, or energy boundary precisely.
3. Instrument enough to explain the baseline, and separate compute, memory, synchronization, and data-movement limits.
4. Optimize the measured bottleneck, then rerun the same workload and checks.

## Intel, 1999 – 2025

Software Architect.

- **RealSense and spatial computing:** lead developer on Intel® RealSense™ camera/sensor drivers, SDK, examples, and documentation. Partnered with 3D Systems on face and object scanning. Co-invented Portable Virtual Reality and Augmented Reality System. Led the Shockwave 3D extension to Macromedia Director 8.5; later contributed to Universal 3D (ECMA-363), the format Adobe Acrobat 7 used for interactive 3D in PDF.
- **Performance tooling:** timeline visualization for traced multithreaded execution in GPA Task Analyzer; very-low-overhead compiler instrumentation, with tracing for sequence and sampling for representative statistics. ETW capture, symbolic stack analysis, DXR frameworks, GPU memory analysis, and Clang-based graphics-API capture generation.
- **Embedded and pre-silicon:** firmware, emulation, SDKs, and host/device messaging for Larrabee, with lock-free scheduling and a from-scratch OpenCL simulator to validate runtime behavior before hardware existed.

**Patents:** eight US patents across six inventions, assigned to Intel: US 6771841 (Bounding Shape for a Collection of Points), 6927757 (Camera Driven Virtual Workspace Management), 6975328 / 7098925 / 7245305 (Shading of Images Using Texture), 7113618 (Portable Virtual Reality), 7301547 (Augmented Reality System), 8826234 (Relational Modeling for Performance Analysis of Multi-Core Processors).

**Awards:** Intel Achievement Award (processor-scalable 3D playback on the web) • PAE Excellence Award • PCV, DPD, VCSD, and Visual Computing Products Recognition Awards (RealSense capture and SDK, lock-free scheduler, OpenCL on Android/Atom).

**Education:** B.S., Computer Science and Engineering, Santa Clara University. Certifications: AI Everywhere (Intel), Neural Networks Theory and Applications (Udemy), Certified Scrum Product Owner (Scrum Alliance).
