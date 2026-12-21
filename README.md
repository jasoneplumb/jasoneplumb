# Jason E. Plumb

**Systems Architect · Edge AI · Embedded · Perception**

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

Architect for products where hardware, firmware, and software must be designed together. Systems Architect at Edge Harmonics since 2025, prototyping embedded devices and measuring latency, throughput, and energy on hardware. Previously 20+ years at Intel as a software architect and hands-on C/C++ engineer: RealSense camera and motion-sensor pipelines for customers including 3D Systems, GPU/CPU performance tools, and pre-silicon runtime software. Eight US patents in AR/VR, 3D graphics, and performance analysis.

I use AI to explore options quickly and measurement to decide between them: test the alternatives on a representative workload, report what was measured separately from what was inferred, and recommend a path with the evidence attached.

Portland, OR · Berkeley, CA · [Website](https://www.jasoneplumb.com/) · [LinkedIn](https://www.linkedin.com/in/jasoneplumb/)

## Measured results

| Question | Finding | Source |
| --- | --- | --- |
| Which stage limits CenterPoint LiDAR detection on an RTX 2060? | It depends on the input. The sparse 3D stage took 80% of model time on the first synthetic input; the dense 2D stage took 57–71% across 90 scans with points arranged on surfaces. | [spatial-ai-perf-slice](https://github.com/jasoneplumb/spatial-ai-perf-slice/blob/mainline/docs/MILESTONE-0.2.md) |
| Can the sparse-backbone time be predicted? | A cost model built on channel-weighted active sites predicts held-out GPU time within −8% to +20%. | [spatial-ai-perf-slice](https://github.com/jasoneplumb/spatial-ai-perf-slice/blob/mainline/docs/MILESTONE-0.2.md) |
| Is a CPU fallback for that stage viable? | No. On a 16-thread desktop CPU it runs 12–17× slower than on the GPU and would dominate the frame. | [spatial-ai-perf-slice](https://github.com/jasoneplumb/spatial-ai-perf-slice/blob/mainline/docs/MILESTONE-0.2.md) |
| What does DDR frequency cost a ResNet50 NPU call on the RK3576? | About 7 ms per call, shown by pinning the frequency rather than by correlation. | [rk3576-measurement-harness](https://github.com/jasoneplumb/rk3576-measurement-harness/blob/main/docs/results-resnet50-ddr.md) |
| How much energy does duty-cycled keyword spotting save? | At most 38 mW of whole-board power on a ~3.3 W board. | [rk3576-measurement-harness](https://github.com/jasoneplumb/rk3576-measurement-harness/blob/main/docs/results-kws-stage6-energy.md) |

The RK3576 experiments are pre-registered, and each result records its coverage, provenance, and uncertainty.

## Edge AI

- **[spatial-ai-perf-slice](https://github.com/jasoneplumb/spatial-ai-perf-slice)**: CenterPoint LiDAR detection profiled stage by stage on generated scans, with stage cost models tested on held-out inputs and CPU offload of sparse processing measured.
- **[rk3576-measurement-harness](https://github.com/jasoneplumb/rk3576-measurement-harness)**: test harness for a Rockchip RK3576: NPU concurrency, quantization, and DDR-frequency studies, plus streaming keyword spotting with whole-board energy across duty cycles.
- **[edge-audio](https://github.com/jasoneplumb/edge-audio)**: deterministic C11 audio ingest on a sample-count clock, with bounded queues that announce loss, bit-exact host replay, and an ESP32-S3 adapter.
- **[edge-efficiency-lab](https://github.com/jasoneplumb/edge-efficiency-lab)**: external shunt-and-Pico instrument for measuring suspend, wake, and energy on edge boards. First target: Arduino UNO Q. Fixture in progress.

## Runtime and embedded foundations

- **[cue](https://github.com/jasoneplumb/cue)**: one allocation-free C99 decision kernel running on phone, microcontroller, and offline replay. Over eight instrumented rides, 11,300 phone-to-microcontroller steps were compared with zero divergences; cross-architecture CI and hardware-in-the-loop tests cover the rest.
- **[cyclescope](https://github.com/jasoneplumb/cyclescope)**: C++20 tracing with per-thread bounded buffers, Perfetto output, and overhead benchmarks against an untraced twin.
- **[taskloom](https://github.com/jasoneplumb/taskloom)**: header-only C++20 concurrency primitives, centered on a Chase-Lev work-stealing deque with explicit memory-ordering contracts.
- **[tumbller](https://github.com/jasoneplumb/tumbller)**: bare-metal C firmware for a self-balancing robot on an ATmega328P: 200 Hz cascaded PID with a watchdog. The hardware-independent C11 control core runs closed-loop on the host against a plant model fitted to robot logs.
- **[FIW](https://github.com/jasoneplumb/FIW)**: kinship verification with frozen face encoders and a lightweight learned head. Evaluation showed fine-tuning underperformed the simpler path; family-disjoint held-out AUC-ROC **0.784**.
- **[webmap.dev](https://github.com/jasoneplumb/webmap.dev)**: production TypeScript PWA for trail navigation, with offline maps and live GPS position.

## AI agent execution authority

[**Execution Authority Control Loop**](https://github.com/jasoneplumb/exe-auth-ctrl-loop) ([v0.4.0](https://github.com/jasoneplumb/exe-auth-ctrl-loop/tree/v0.4.0)): open-source research prototype for keeping AI-initiated actions within explicit limits. Models propose; a separate controller applies policy; only the execution gateway carries out an approved action, using a short-lived, single-use permission. Signed approvals and synchronous revocation. [Defensive disclosure](https://doi.org/10.5281/zenodo.21894658)

## How I work

1. **Frame the decision.** State what the system must achieve, freeze a representative workload and correctness check, and define the latency, throughput, or energy boundary.
2. **Test the alternatives.** Instrument enough to explain the baseline and to separate compute, memory, synchronization, and data-movement limits.
3. **Challenge the result.** Check AI-assisted conclusions against instrumentation and controlled experiments, and state the uncertainty, costs, and tradeoffs.
4. **Recommend a path.** Optimize the measured bottleneck, rerun the same workload and checks, and hand off the decision with its evidence.

## Intel, 1999 – 2025

Software Architect.

- **RealSense and spatial computing:** high-throughput, low-latency camera and motion-capture pipelines, traced from sensor and firmware up through application software. Lead developer on Intel® RealSense™ camera/sensor drivers, SDK, examples, and documentation. Partnered with 3D Systems on face and object scanning. Co-invented Portable Virtual Reality and Augmented Reality System. Led the Shockwave 3D extension to Macromedia Director 8.5; later contributed to Universal 3D (ECMA-363), the format Adobe Acrobat 7 used for interactive 3D in PDF.
- **Performance tooling:** timeline visualization for traced multithreaded execution in GPA Task Analyzer; very-low-overhead compiler instrumentation, with tracing for sequence and sampling for representative statistics. ETW capture, symbolic stack analysis, DXR frameworks, GPU memory analysis, and Clang-based graphics-API capture generation.
- **Embedded and pre-silicon:** firmware, emulation, SDKs, and host/device messaging for Larrabee, with lock-free scheduling and a from-scratch OpenCL simulator to validate runtime behavior before hardware existed.

**Patents:** eight US patents across six inventions, assigned to Intel: US 6771841 (Bounding Shape for a Collection of Points), 6927757 (Camera Driven Virtual Workspace Management), 6975328 / 7098925 / 7245305 (Shading of Images Using Texture), 7113618 (Portable Virtual Reality), 7301547 (Augmented Reality System), 8826234 (Relational Modeling for Performance Analysis of Multi-Core Processors).

**Awards:** Intel Achievement Award (processor-scalable 3D playback on the web) • PAE Excellence Award • PCV, DPD, VCSD, and Visual Computing Products Recognition Awards (RealSense capture and SDK, lock-free scheduler, OpenCL on Android/Atom).

**Education:** B.S., Computer Science and Engineering, Santa Clara University. Certifications: AI Everywhere (Intel), Neural Networks Theory and Applications (Udemy), Certified Scrum Product Owner (Scrum Alliance).
