# NvidiaSDM — GPU Assembly and CUDA Programming

Four books for learning to write PTX, read native NVIDIA GPU instructions (SASS), debug CUDA kernels, and understand the kernels an inference engine runs. Start with the textbook if you know CUDA C++ but are new to assembly. Keep the instruction manual open for lookups, follow the shorter tools guide to work through a complete kernel on an H100, or read the TensorRT book to see which kernels serve a model and how to call them.

| Book (PDF) | Pages | Best for |
| --- | ---: | --- |
| [GPU Assembly Language Programming with PTX and SASS](./SASS-Guide.pdf) | 519 | Learning both languages through worked examples and exercises |
| [NVIDIA SASS Instruction Set — Developer’s Manual](./NVIDIA-SASS-SDM.pdf) | 2,636 | Looking up an instruction, its operands, encoding, and observed architecture coverage |
| [opennvcc and Visual CUDA C++](./opennvcc-guide.pdf) | 48 | Building, debugging, and profiling a fused multi-head attention kernel |
| [TensorRT Kernel Programming (C/C++), Volume 1](./TensorRT-Kernel-Programming.pdf) | 1,157 | Finding which TensorRT kernel runs for an operator, and calling TensorRT’s own kernels from C++ |

The links open the PDF files in this repository. For large files, use **Download raw file** and open the PDF locally with bookmarks enabled. Page numbers below count from the front cover as PDF page 1, not from the printed page numbers.

## 1. GPU Assembly Language Programming with PTX and SASS

**Author:** `ai-architect-debug@github` · 26 chapters · 6 appendices · 253 homework problems · 78 selected solutions

PTX describes the computation you ask for. SASS shows the instructions a particular compiler chose for a particular GPU. The textbook pairs handwritten PTX with real disassembly and traces the registers, predicates, and memory addresses that produce a result.

| Start on PDF page | Topic |
| ---: | --- |
| 19 | Foundations: architecture, the toolchain, PTX, and reading SASS |
| 105 | Integer and floating-point arithmetic, control flow, memory, and warp operations |
| 213 | Tensor Cores, Hopper and Blackwell features, native code editing, and performance |
| 286 | Documentation, assembler history, microbenchmarking, `nvsasm-rust`, and single-kernel debugging |
| 342 | Applied programming: tiled matrix products, register pressure, transpose, transfers, fusion, grid-wide primitives, CUDA Graphs, and cuBLAS |
| 466 | Reading map from familiar CUDA C++ topics to assembly lessons |
| 481 | Selected homework solutions, with links back to the problems |

## 2. NVIDIA SASS Instruction Set — Developer’s Manual

The manual covers `sm_80` through `sm_120`. It groups instructions by mnemonic and tags their architecture coverage so you can compare forms without switching manuals.

- **PDF page 12:** How to read an instruction entry and interpret the evidence behind it.
- **PDF page 13 — Volume 1, Architecture:** Register files, instruction format, scheduling controls, addressing, and PTX-to-SASS mappings.
- **PDF page 45 — Volume 2, Instruction Set Reference:** Individual instruction forms, modifiers, encodings, and examples.

Useful lookups: `FFMA` (629), `IMAD` (1,092), `ISETP` (1,156), `LDG` (1,250), `LOP3` (1,432), `SHFL` (1,868), and `STG` (1,921).

## 3. opennvcc and Visual CUDA C++

This illustrated guide follows one fused multi-head attention (FMHA) kernel through the command line and the Visual CUDA C++ IDE on an H100.

- **PDF pages 6–15:** Install the tools, use `opennvcc`, and explore the IDE.
- **PDF pages 16–33:** Build and run the kernel, set breakpoints, and inspect its execution.
- **PDF pages 34–38:** Read the timeline and examine one kernel in Nsight Compute.
- **PDF pages 39–46:** Work with PTX and SASS projects and their host loaders.

## 4. TensorRT Kernel Programming (C/C++), Volume 1

**Author:** `ai-architect-debug@github` · 6 chapters · 4 appendices · covers TensorRT 10.16.1 on `sm_90`

TensorRT builds an engine from a model by choosing, for every layer, one of many ready-made GPU kernels. This book is organized like a classic systems-programming text: the instructions those kernels are built from, the kernels themselves (*natives*), the engine-level host functions that choose and launch them (*operators*), and a simplified fused attention as the application. Each kernel family has a short concept introduction with public references, a C++ declaration with meaningful parameter names, its architectures, and the ONNX operators it may serve; each kernel group ends with one example program that loads TensorRT’s own kernels through a small C++ library.

| Start on PDF page | Topic |
| ---: | --- |
| 25 | Introduction: the layers of the book, and calling a kernel by name |
| 32 | How TensorRT works: from ONNX to an engine, to kernels, the driver, and the hardware |
| 38 | CUDA-level kernels: 36 kernel groups, 415 families |
| 754 | Engine-level kernels: 28 operator groups, 62 families |
| 893 | A simplified fused multi-head attention (`fmha_v2`) |
| 903 | From ONNX operators to engine kernels: 122 single-operator models built and read back |
| 914 | Appendices A–C: build environment, kernel-name grammar, interface and numerical checks |
| 922 | Appendix D: 89 kernel parameter structures |

## A first exercise across the books

Open **Example 4-1 on PDF page 87** of the textbook. It computes SAXPY, `y[i] = a * x[i] + y[i]`. Find the final store and trace its data operand backward to the arithmetic instruction. Then trace the store address separately. Which register holds the index, and when does the compiler reuse it?

Use the manual’s `LDG`, `FFMA`, and `STG` entries to check the operand roles. For a larger example, turn to the PTX project on page 39 of the tools guide and repeat the same exercise on the attention kernel.

## Scope and evidence

These are independent, unofficial publications, not NVIDIA documentation. The repository contains the four PDFs; source trees and experiment logs referenced in the books are not bundled here. The TensorRT book describes TensorRT 10.16.1 as observed from its released libraries and engine builds: kernel groupings, parameter layouts and names are inferred, and other versions may differ. A compiler listing demonstrates a particular translation, not execution on every listed architecture. For documented PTX semantics and disassembler usage, consult the [PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/) and [CUDA Binary Utilities](https://docs.nvidia.com/cuda/cuda-binary-utilities/).
