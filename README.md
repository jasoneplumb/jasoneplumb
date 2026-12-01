# Jason E. Plumb

**Independent Systems & Performance Architect · Edge AI · Embedded Systems · Computer Vision**

**Make complexity measurable.** AI can generate options; evidence determines which are worth pursuing.

I work on performance-sensitive systems where the useful question is not just *is it fast?* but *where is the time (and energy) going, what resource is limiting it, and did the optimization preserve the intended result?*

Across 26 years at Intel, I worked on GPU performance tooling, low-overhead instrumentation, developer platforms, embedded and sensor systems, pre-silicon software, computer vision, and runtime systems. I now combine that experience with AI-assisted analysis and reproducible measurement to help teams make consequential technical decisions.

[Website](https://www.jasoneplumb.com/) · [LinkedIn](https://www.linkedin.com/in/jasoneplumb/)

## Latest work: edge AI, measured

### [rk3576-measurement-harness](https://github.com/jasoneplumb/rk3576-measurement-harness) — NPU inference on the Radxa ROCK 4D
Reproducible inference measurement on a Rockchip RK3576: a deterministic CNN baseline, NPU multi-context and process-level concurrency, and a keyword-spotting slice from model through live microphone, whole-device energy, and duty cycling. Experiments are pre-registered; every result carries its coverage, provenance, and uncertainty.

### [spatial-ai-perf-slice](https://github.com/jasoneplumb/spatial-ai-perf-slice) — LiDAR 3D detection, stage by stage
Structural profiling of CenterPoint on OpenPCDet with license-free synthetic scans. Density, NMS, and CPU sweeps show that input structure decides which stage dominates the frame, and corrected an earlier result that overstated the sparse backbone's share (80% vs. 29–43%).

### [edge-audio](https://github.com/jasoneplumb/edge-audio) — deterministic audio ingest
A zero-dependency C11 component: monotonic PCM frames on a sample-count clock, bounded queues with announced loss, and bit-exact host replay. Host and ESP-IDF (ESP32-S3) adapters; `v0.1.0` released.

### [edge-efficiency-lab](https://github.com/jasoneplumb/edge-efficiency-lab) — whole-board energy and wake behavior
An external shunt-and-Pico instrument, separate from the device under test, for measuring suspend, wake, and energy on edge boards. First target: the Arduino UNO Q (Qualcomm QRB2210 + STM32U585). Fixture in progress.

### [speccheck](https://github.com/jasoneplumb/speccheck) — specification conformance for agent-built software
For every ID a `SPEC.md` declares, find where code and tests cite it, join the test results, and report one evidence-backed status, with an optional judge that can only downgrade. Ships the spec-writing, spec-review, and spec-build agent skills used across these repositories.

## Performance and runtime foundations

### [cyclescope](https://github.com/jasoneplumb/cyclescope) — low-overhead C++ tracing
C++20 scope/function tracing with per-thread bounded buffers, Perfetto-compatible output, ThreadSanitizer coverage, and explicit overhead benchmarks against an untraced twin.

### [taskloom](https://github.com/jasoneplumb/taskloom) — concurrency and runtime primitives
Header-only C++20 building blocks centered on a Chase-Lev work-stealing deque, plus dependency events, streaming statistics, false-sharing isolation, and low-level hardware helpers with explicit memory-ordering contracts.

### [cue](https://github.com/jasoneplumb/cue) — deterministic embedded execution
One allocation-free C99 decision kernel runs in a phone shadow path, on microcontroller targets, and in offline replay. Recorded field traces (11k+ real-world steps, zero divergences), cross-architecture CI, and hardware-in-the-loop tests verify execution equivalence.

### [tumbller](https://github.com/jasoneplumb/tumbller) — bare-metal real-time control
Firmware for a self-balancing robot written in bare-metal C on an ATmega328P, with no Arduino core: a 200 Hz cascaded PID on a complementary filter, with tilt, voltage, and stall cutoffs and a watchdog. The control core is hardware-independent C11, so the same code runs on the host in closed-loop tests against a plant model fitted to logs recorded from the robot.

### [FIW](https://github.com/jasoneplumb/FIW) — measurement-driven machine learning
Kinship verification using frozen face encoders and a lightweight learned head. Evaluation changed the architecture: fine-tuning underperformed the simpler frozen-encoder path. Family-disjoint held-out AUC-ROC: **0.784**.

## Other selected work

- **[webmap.dev](https://github.com/jasoneplumb/webmap.dev)** — production TypeScript PWA for trail navigation and map exploration, with offline maps and live GPS position.
- **[infobento.com](https://github.com/jasoneplumb/infobento.com)** — eInk information display: TypeScript web service plus ESP32 firmware, bench-verified on a reTerminal E1001.
- **[Execution Authority Control Loop](https://github.com/jasoneplumb/exe-auth-ctrl-loop)** — deterministic host-owned control for AI-initiated effects, with policy applied outside the models. [Paper / DOI](https://doi.org/10.5281/zenodo.21894658).

## Engineering approach

1. Freeze a representative workload and correctness check.
2. Define the latency, throughput, or energy boundary precisely.
3. Instrument enough of the pipeline to explain the baseline.
4. Distinguish compute, memory, synchronization, and data-movement limits.
5. Optimize the measured bottleneck rather than the most interesting code.
6. Rerun the same workload and correctness checks after each material change.

## Earlier systems work

At Intel, I worked across:

- Performance analysis and observability: timeline visualization, tracing, sampling, compiler-assisted instrumentation, ETW, symbolic stacks, DXR, and GPU memory analysis
- Intel(R) RealSense(TM) firmware, SDK/API design, sensor pipelines, IMU capability, and 3D scanning workflows
- Pre-silicon firmware, emulation, SDKs, host/device messaging, lock-free scheduling, and OpenCL simulation for Larrabee
- Camera-driven spatial computing, 3D graphics, and technology standardized as ECMA-363 Universal 3D

Patents:

- **US 6771841: Determining a bounding shape for a collection of points**
- **US 6927757: Camera driven virtual workspace management**
- **US 6975328, 7098925, 7245305: Shading of images using texture**
- **US 7113618: Portable Virtual Reality**
- **US 7301547: Augmented Reality System**
- **US 8826234: Relational Modeling for Performance Analysis of Multi-Core Processors**
