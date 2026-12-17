# NvidiaSDM — GPU 汇编与 CUDA 编程（简体中文版）

本目录收录三本书的简体中文版：学习编写 PTX、阅读 NVIDIA GPU 原生指令（SASS），以及了解推理引擎实际运行的内核。英文原版见[上一级目录](../README.md)。

| 书（PDF） | 页数 | 适用场景 |
| --- | ---: | --- |
| [GPU 汇编语言程序设计：PTX 与 SASS](./SASS-Guide.pdf) | 389 | 通过例题与习题学习两种语言 |
| [NVIDIA SASS 指令集 — 开发者手册](./NVIDIA-SASS-SDM.pdf) | 3,057 | 查阅指令、操作数、编码及其架构覆盖范围 |
| [TensorRT 内核编程（C/C++），第一卷](./TensorRT-Kernel-Programming.pdf) | 1,080 | 查找某个算子由哪个 TensorRT 内核执行，并从 C++ 调用 TensorRT 自身的内核 |

**作者：** `ai-architect-debug@github`

## 关于译本

- 正文由英文原版逐段机器翻译（Gemma 4），再按术语表统一用词并自动核对：代码块、行内代码、链接、图片与指令助记符均保持原样，不做翻译；参考文献保留原文标题。
- 页码与英文版不同；如译文与原文含义不一致，请以[英文版](../README.md)为准。
- 本书系独立、非官方出版物，并非 NVIDIA 文档。TensorRT 一书依据 TensorRT 10.16.1 发布的库与引擎构建结果撰写：内核分组、参数布局与名称均为推断所得，其他版本可能不同。
