<p align="center">
  <img src="https://github.com/ZandrixLabs.png" alt="Zandrix logo" height="140">
</p>

<h1 align="center">Zandrix</h1>

<p align="center">
  We build products that are more efficient, faster, and free.
</p>

<p align="center">
  <a href="https://github.com/ZandrixLabs/llmforge">llmforge</a>
  ·
  <a href="https://github.com/ZandrixLabs/zandp">ZandP</a>
  ·
  <a href="https://pypi.org/project/zandrix-llmforge/">PyPI</a>
</p>

----

Hi, I'm King. Most software today asks for more — more RAM, a bigger
GPU, a monthly subscription. Zandrix is where I build the opposite:
software that does more with the machine you already own, runs fast
without being heavy, and is free for the people using it.

## Projects

**[llmforge](https://github.com/ZandrixLabs/llmforge)** — run large
language models on ordinary hardware. Built on PyTorch for CPU, CUDA,
MPS, and TPU, with Hugging Face models. Give it a memory budget like
`memory_budget=2.0` and it streams the model's layers and experts from
disk into that budget instead of loading everything into RAM — verified
to give identical answers streamed and resident on 570 MMLU questions.
Use it from Python code, the command line, or its OpenAI-style API
server. `pip install zandrix-llmforge`

llmforge started as a clone of
[mlx-lm](https://github.com/ml-explore/mlx-lm) by the MLX community and
the Apple MLX team, reworked to run on PyTorch across more hardware.
Credit to them for the foundation.

**[ZandP](https://github.com/ZandrixLabs/zandp)** — a programming
language built from scratch. Python-like syntax, but no Python, no C,
and no assembler underneath: the first compiler was written by hand in
x86-64 machine code and is 4,886 bytes. Version 0.1.0 compiles print,
variables, if/else, while, and functions with recursion into standalone
Linux executables. Next step is self-hosting — rewriting the compiler
in ZandP itself.

## Get involved

- Try a project and tell me what breaks — open an issue on its
  repository. Bug reports with a small example are the most useful
  thing you can send.
- Questions about a project belong in that project's issues, so the
  answer stays where the next person can find it.
- Contributions are welcome. Each repository explains how it works and
  how to run its tests.

## The idea

Do more with less. Make it fast. Give it away free.

That's the test for everything that ends up here.
