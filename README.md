# post-transformer-c-zoo

A curated collection of C and C++ projects for post-Transformer neural architectures, low-level systems programming, and binary instrumentation — targeting edge devices, robotics, and high-performance inference.

---

## Projects

### 1. mamba.c — State Space Model Inference

Minimal, pure-C inference for **Mamba-1, Mamba-2, and Mamba-3** models. Inspired by `llama2.c`. Supports a recurrent mode ideal for saving and restoring internal states during long tasks, with linear scaling that avoids the Transformer KV-cache overhead.

| | |
|---|---|
| **Repo** | [kroggen/mamba.c](https://github.com/kroggen/mamba.c) |
| **Language** | C |
| **License** | MIT |
| **Key advantage** | Minimal footprint, recurrent state saving |

---

### 2. GeNN — Spiking Neural Network Simulator

**GPU-enhanced Neuronal Network** simulation environment. Generates optimized C++ and CUDA/HIP code for spiking neural network simulations. Built for high-performance spike-based models on heterogeneous hardware (NVIDIA, AMD).

| | |
|---|---|
| **Repo** | [genn-team/genn](https://github.com/genn-team/genn) |
| **Language** | C++ |
| **License** | LGPL-2.1 |
| **Key advantage** | Auto-generates high-speed CUDA/HIP kernels for SNNs |

---

### 3. Liquid Time-Constant Networks (LTC)

Reference implementation of **Liquid Neural Networks** from MIT CSAIL. LTCs use ODEs to create networks that adapt their behavior dynamically at inference time — originally demonstrated for autonomous drone and vehicle control in *Science Robotics*. Companion library **ncps** provides PyTorch/Keras RNN layers.

| | |
|---|---|
| **Repo** | [raminmh/liquid_time_constant_networks](https://github.com/raminmh/liquid_time_constant_networks) |
| **Companion** | [mlech26l/ncps](https://github.com/mlech26l/ncps) (Neural Circuit Policies — PyTorch/Keras) |
| **Language** | Python (reference) |
| **License** | Apache-2.0 |
| **Key advantage** | Real-time adaptive control, compact model size |

---

### 4. pykan — Kolmogorov-Arnold Networks (KAN)

Official implementation of **KAN** from MIT. Replaces fixed activation functions on nodes with learnable spline-based activations on edges, yielding smaller and more interpretable models than MLPs. Targets scientific discovery and edge deployment.

| | |
|---|---|
| **Repo** | [KindXiaoming/pykan](https://github.com/KindXiaoming/pykan) |
| **Language** | Python (reference) |
| **License** | MIT |
| **Key advantage** | High interpretability, reduced parameter count |

> **Note:** No dedicated C implementation exists yet. For embedded deployment, consider ONNX export + a C runtime like [onnxruntime](https://github.com/microsoft/onnxruntime) or hand-rolling the spline evaluation in C.

---

### 5. Cosmopolitan Libc — Build Once, Run Anywhere

A C library by Justine Tunney that lets you build a **single executable** that runs natively on Linux, macOS, Windows, FreeBSD, OpenBSD, and NetBSD — no interpreter, no VM. The `cosmocc` toolchain turns GCC into a polyglot compiler. Essential for shipping portable C binaries.

| | |
|---|---|
| **Repo** | [jart/cosmopolitan](https://github.com/jart/cosmopolitan) |
| **Language** | C |
| **License** | ISC |
| **Key advantage** | Single fat binary runs on 6+ OSes unchanged |

---

### 6. e9patch — Static Binary Rewriting

A powerful **static binary rewriter** for x86-64 ELF binaries. Inserts trampolines at arbitrary instructions without displacing surrounding code, preserving correctness even on obfuscated or stripped binaries. Useful for instrumentation, patching, and security research.

| | |
|---|---|
| **Repo** | [GJDuck/e9patch](https://github.com/GJDuck/e9patch) |
| **Language** | C++ |
| **License** | GPL-3.0 |
| **Key advantage** | Patch binaries without recompilation or source |

---

## Why These Six Together?

These projects form a toolkit for building and deploying **next-generation neural architectures on real hardware**:

| Layer | Project | Role |
|---|---|---|
| **Model** | mamba.c | Efficient sequence modeling (no KV cache) |
| **Model** | GeNN | Neuromorphic / spiking networks on GPU |
| **Model** | LTC / ncps | Adaptive continuous-time control |
| **Model** | pykan (KAN) | Interpretable function learning |
| **Toolchain** | Cosmopolitan | Portable C binaries across OSes |
| **Toolchain** | e9patch | Instrument/patch compiled binaries |

---

## Contributing

PRs welcome — especially C/C++ ports of KAN or LTC inference, benchmarks, and integration examples.

## License

This repository is a curated index. Each referenced project retains its own license.
