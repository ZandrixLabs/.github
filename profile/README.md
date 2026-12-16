# ZandrixAI

Building AI that runs on your own machine — offline by default, online only when a task truly needs it.

ZandrixAI is where King builds the pieces of a personal AI assistant in the spirit of Jarvis: a local inference engine to think with, and a programming language built from scratch to build on.

## Projects

### llmforge

Run large language models on the hardware you already own. llmforge is a PyTorch inference engine for Hugging Face LLMs with a simple idea at its center: you set a memory budget, and the engine streams model layers and experts from disk into that budget instead of demanding everything fit in RAM or VRAM at once.

- Connect through code (`InferenceEngine` in Python) or through its OpenAI-style API server
- Expert streaming for MoE models and dense layer streaming, selected by a float-GB `memory_budget`
- CPU, CUDA, MPS, and TPU device support, with streamed weights cached in the chosen device's memory
- 4-bit and 8-bit quantization

Install: `pip install zandrix-llmforge`

Repository: https://github.com/ZandrixAI/llmforge

llmforge began as a port of [mlx-lm](https://github.com/ml-explore/mlx-lm) by the MLX community, with PyTorch swapped in for MLX. Credit to the MLX LM community for the foundation.

### ZandP

A Python-like programming language built from scratch — starting from hand-written machine code, with no other language underneath. The stage-0 compiler is hand-encoded x86-64 machine code; the next step is self-hosting, rewriting the compiler in ZandP itself.

Repository: https://github.com/ZandrixAI/zandp

## Vision

A personal AI that belongs to its owner: local first, private by default, and honest about what it can and cannot do. Every project here is a piece of that — the engine, the language, and the assistant they power.

## Contact

- GitHub: https://github.com/ZandrixAI
- PyPI: `zandrix-llmforge`
