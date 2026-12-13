# Jason E. Plumb

**Systems Architect · Edge AI · Embedded · Perception**

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.infobento.com/"><img src="images/infobento-display.jpg" alt="InfoBento eInk display showing the date, weather, an on-this-day fact, and a quote" width="100%"></a>
      <br><sub><b><a href="https://github.com/jasoneplumb/infobento.com">infobento.com</a></b>: eInk display (date, weather, on-this-day fact, quote) driven by a TypeScript web service and ESP32 firmware.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/jasoneplumb/cue"><img src="images/cue-mcu-board.jpg" alt="Raspberry Pi Pico W on a battery-powered board with a buzzer, mounted on a LEGO plate" width="100%"></a>
      <br><sub><b><a href="https://github.com/jasoneplumb/cue">cue</a></b>: the microcontroller target. The same C99 decision kernel that runs on the phone runs on a Pico W with a buzzer and a LiPo cell.</sub>
    </td>
  </tr>
</table>

**Make complexity measurable.** AI can generate options; evidence determines which are worth pursuing.

I design products where hardware, firmware, and software must be designed together. Previously, 20+ years at Intel as a software architect and hands-on C/C++ engineer: RealSense camera and motion-sensor pipelines for customers including 3D Systems, GPU/CPU performance tools, and pre-silicon runtime software. Inventor on eight US patents in AR/VR, 3D graphics, and performance analysis.

Since 2025, as Systems Architect at Edge Harmonics, I prototype embedded devices, measure latency, throughput, and energy use on hardware, and test every change against the same workload to verify the improvement. The useful question is not just *is it fast?* but *where is the time (and energy) going, what resource is limiting it, and did the optimization preserve the intended result?*

**Technical focus:** Spatial Computing • Perception Systems • Edge AI • Systems Architecture • Performance Profiling • Embedded Firmware • C/C++ • Python/PyTorch

Portland, OR · Berkeley, CA · [Website](https://www.jasoneplumb.com/) · [LinkedIn](https://www.linkedin.com/in/jasoneplumb/)

## Latest work: edge AI, measured

### [spatial-ai-perf-slice](https://github.com/jasoneplumb/spatial-ai-perf-slice) — LiDAR 3D detection, stage by stage
Profiled CenterPoint LiDAR detection on an RTX 2060 (OpenPCDet, license-free synthetic scans) and showed the bottleneck moves with the input: the sparse 3D stage took 80% of model time on the initial synthetic input, while the dense 2D stage took 57–71% across 90 scans with points arranged on surfaces. Stage cost models were tested on held-out scans, and the cost of moving sparse processing to the CPU was measured. [Profiling results](https://github.com/jasoneplumb/spatial-ai-perf-slice/blob/mainline/docs/MILESTONE-0.2.md).

### [rk3576-measurement-harness](https://github.com/jasoneplumb/rk3576-measurement-harness) — NPU inference on the Radxa ROCK 4D
Reproducible inference measurement on a Rockchip RK3576: a deterministic CNN baseline, NPU multi-context and process-level concurrency and quantization comparisons, and a keyword-spotting slice from model through live microphone, whole-board energy, and duty cycling. Experiments are pre-registered; every result carries its coverage, provenance, and uncertainty. [Study results](https://github.com/jasoneplumb/rk3576-measurement-harness/blob/main/docs/results-kws-stage6-energy.md).

### [edge-audio](https://github.com/jasoneplumb/edge-audio) — deterministic audio ingest
A zero-dependency C11 component: monotonic PCM frames on a sample-count clock, bounded queues with announced loss, and bit-exact host replay. Host and ESP-IDF (ESP32-S3) adapters; `v0.1.0` released.

### [edge-efficiency-lab](https://github.com/jasoneplumb/edge-efficiency-lab) — whole-board energy and wake behavior
An external shunt-and-Pico instrument, separate from the device under test, for measuring suspend, wake, and energy on edge boards. First target: the Arduino UNO Q (Qualcomm QRB2210 + STM32U585). Fixture in progress.

## Performance and runtime foundations

### [cyclescope](https://github.com/jasoneplumb/cyclescope) — low-overhead C++ tracing
C++20 scope/function tracing with per-thread bounded buffers, Perfetto-compatible output, ThreadSanitizer coverage, and explicit overhead benchmarks against an untraced twin.

### [taskloom](https://github.com/jasoneplumb/taskloom) — concurrency and runtime primitives
Header-only C++20 building blocks centered on a Chase-Lev work-stealing deque with explicit memory-ordering contracts, plus dependency events, streaming statistics, false-sharing isolation, and low-level hardware helpers.

### [cue](https://github.com/jasoneplumb/cue) — deterministic embedded execution
One allocation-free C99 decision kernel runs in a phone shadow path, on microcontroller targets, and in offline replay. Recorded field traces (11k+ real-world steps, zero divergences), cross-architecture CI, and hardware-in-the-loop tests verify execution equivalence.

### [tumbller](https://github.com/jasoneplumb/tumbller) — bare-metal real-time control
Firmware for a self-balancing robot written in bare-metal C on an ATmega328P, with no Arduino core: a 200 Hz cascaded PID on a complementary filter, with tilt, voltage, and stall cutoffs and a watchdog. The control core is hardware-independent C11, so the same code runs on the host in closed-loop tests against a plant model fitted to logs recorded from the robot.

### [FIW](https://github.com/jasoneplumb/FIW) — measurement-driven machine learning
Kinship verification using frozen face encoders and a lightweight learned head. Evaluation changed the architecture: fine-tuning underperformed the simpler frozen-encoder path. Family-disjoint held-out AUC-ROC: **0.784**.

## AI agent execution authority

[**Execution Authority Control Loop**](https://github.com/jasoneplumb/exe-auth-ctrl-loop) ([v0.4.0](https://github.com/jasoneplumb/exe-auth-ctrl-loop/tree/v0.4.0)) is an open-source research prototype for keeping AI-initiated actions within explicit limits, with signed approvals and synchronous revocation. Models can propose or request an action. A separate controller applies policy, and only the execution gateway can carry out an approved action using a short-lived, single-use permission.

This applies the same discipline as my performance work: define the boundary, record what happened, and verify the result independently. [Defensive disclosure](https://doi.org/10.5281/zenodo.21894658).

## Other selected work

- **[webmap.dev](https://github.com/jasoneplumb/webmap.dev)** — production TypeScript PWA for trail navigation and map exploration, with offline maps and live GPS position.
- **[infobento.com](https://github.com/jasoneplumb/infobento.com)** — eInk information display: TypeScript web service plus ESP32 firmware, bench-verified on a reTerminal E1001.

## Engineering approach

1. Freeze a representative workload and correctness check.
2. Define the latency, throughput, or energy boundary precisely.
3. Instrument enough of the pipeline to explain the baseline.
4. Distinguish compute, memory, synchronization, and data-movement limits.
5. Optimize the measured bottleneck rather than the most interesting code.
6. Rerun the same workload and correctness checks after each material change.

## Earlier systems work: Intel Corporation, 1999 – 2025

Software Architect.

**Intel® RealSense™ & Spatial Computing**

- Lead developer on Intel® RealSense™ camera/sensor drivers, SDK, examples, and documentation.
- Partnered with 3D Systems to integrate face and object scanning that reconstructed 3D geometry and imagery, including camera-guided spatial workflows.
- Co-invented camera-driven spatial-computing systems including Portable Virtual Reality (US 7,113,618) and Augmented Reality System (US 7,301,547).
- Led design and development of the Shockwave 3D extension to Macromedia Director 8.5, a joint Intel/Macromedia effort. Later contributed to Universal 3D (ECMA-363), the format Adobe Acrobat 7 used to embed interactive 3D models in PDF documents.

**Performance Analysis, Instrumentation & Graphics Tooling**

- Designed timeline visualization for traced multithreaded execution in GPA Task Analyzer and extended measurement toward dense-thread workloads with very-low-overhead compiler instrumentation; combined tracing for execution sequence with sampling for statistically representative performance analysis.
- Built ETW capture and symbolic stack-analysis infrastructure, DXR sample/performance frameworks, and GPU memory-analysis systems for reasoning about complex allocation, residency, and use.
- Designed Clang-based graphics-API instrumentation that parses large API surfaces and generates capture code for replay and higher-level analysis.

**Embedded, Sensor & Pre-Silicon Systems**

- Built pre-silicon firmware, emulation, SDKs, and host/device messaging for Larrabee; designed lock-free scheduling and a from-scratch OpenCL simulator to validate runtime behavior ahead of hardware.
- Built developer-facing APIs, diagnostics, and automated code-generation systems across hardware/software boundaries.

## Patents and standards

Eight US patents across six inventions, assigned to Intel. Contributor to ECMA-363 Universal 3D.

- **US 6771841: Determining a Bounding Shape for a Collection of Points**
- **US 6927757: Camera Driven Virtual Workspace Management**
- **US 6975328, 7098925, 7245305: Shading of Images Using Texture**
- **US 7113618: Portable Virtual Reality**
- **US 7301547: Augmented Reality System**
- **US 8826234: Relational Modeling for Performance Analysis of Multi-Core Processors**

## Awards & recognition

- **Intel Achievement Award** — processor-scalable 3D playback on the web
- **PAE Excellence Award** — face scanning/customization
- **PCV Division Recognition Award** — RealSense photo/3D capture
- **DPD Division Recognition Award** — RealSense SDK delivery
- **Visual Computing Products Recognition Award** — OpenCL on Android/Atom
- **VCSD Division Recognition Award** — lock-free task scheduler/metascheduler performance

## Education and certifications

- **B.S., Computer Science and Engineering**, Santa Clara University
- **AI Everywhere: Intensive Deep Learning with Applications**, Intel
- **Neural Networks Theory and Applications**, Udemy
- **Certified Scrum Product Owner**, Scrum Alliance
