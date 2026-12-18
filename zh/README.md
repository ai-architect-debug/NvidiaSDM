# NvidiaSDM — GPU 汇编与 CUDA 编程（简体中文版）

本目录收录四本书的简体中文版：学习编写 PTX、阅读 NVIDIA GPU 原生指令（SASS）、了解推理引擎实际运行的核心算子，以及把深度学习模型看作由核心算子组成的计算图。英文原版见[上一级目录](../README.md)。

| 书（PDF） | 页数 | 适用场景 |
| --- | ---: | --- |
| [GPU 汇编语言程序设计：PTX 与 SASS](./GPU-Assembly-Language-Programming-with-PTX-and-SASS_cn.pdf) | 389 | 通过例题与习题学习两种语言 |
| [NVIDIA SASS 指令集 — 开发者手册](./NVIDIA-SASS-Instruction-Set-Developers-Manual_cn.pdf) | 3,057 | 查阅指令、操作数、编码及其架构覆盖范围 |
| [TensorRT 核心算子编程（C/C++），第一卷](./TensorRT-Kernel-Programming-Volume-1_cn.pdf) | 1,080 | 查找某个算子由哪个 TensorRT 核心算子执行，并从 C++ 调用 TensorRT 自身的核心算子 |
| [深度学习核心算子编程思想](./Thinking-in-DNN-Kernels_cn.pdf)（初稿） | 975 | 从模型的计算图一路追到 GPU 实际启动的核心算子：算子融合、编译器、推荐系统、大模型与模型服务 |

**作者：** `ai-architect-debug@github`

## 《深度学习核心算子编程思想》（初稿）

副标题：从推荐系统到大模型的AI工业应用进化之旅。全书 54 章、6 个附录，每章都有可运行、输出经过核对的示例程序，并介绍相关历史事件与“幕后人物”。示例运行于 NVIDIA H100（TensorRT），部分章节另用 NVIDIA A100 与 AMD Instinct MI250X；每章标注其内容是通用的还是针对特定厂商。本版为供审阅的初稿，内容与示例可能调整。

## 关于译本

- 正文由英文原版逐段机器翻译（Gemma 4），再按术语表统一用词（kernel 一律译作“核心算子”）并自动核对：代码块、行内代码、链接、图片与指令助记符均保持原样，不做翻译；参考文献保留原文标题。
- 页码与英文版不同；如译文与原文含义不一致，请以[英文版](../README.md)为准。
- 本书系独立、非官方出版物，并非 NVIDIA 文档。TensorRT 一书依据 TensorRT 10.16.1 发布的库与引擎构建结果撰写：核心算子分组、参数布局与名称均为推断所得，其他版本可能不同。
