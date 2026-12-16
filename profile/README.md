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

Most software keeps asking for more. More RAM, a bigger GPU, another
subscription. We'd rather go the other way: software that runs well on
the machine you already have, doesn't waste resources, and doesn't cost
anything to use. That's what the projects here are trying to do, each in
its own way.

## Projects

### llmforge

[llmforge](https://github.com/ZandrixLabs/llmforge) runs large language
models on ordinary hardware. It's PyTorch-based, works on CPU, CUDA,
MPS and TPU, and loads models from Hugging Face.

The feature we spend most of our time on is the memory budget. Instead
of loading a whole model into RAM, you pass something like
`memory_budget=2.0` and llmforge streams layers and experts from disk
into that budget. It's slower than keeping everything resident — that's
the trade — but the answers don't change: on the 570 MMLU questions we
tested, streamed and resident output matched on every question. There's
also 4/8-bit quantization, a CLI, an OpenAI-style API server, and an RL
self-improvement engine that critiques and refines its own answers.

```
pip install zandrix-llmforge
```

One thing worth knowing up front: llmforge started as a clone of
[mlx-lm](https://github.com/ml-explore/mlx-lm) from the MLX community
and the Apple MLX team. We reworked it to run on PyTorch across more
hardware, but a lot of the structure is theirs and they deserve the
credit for it.

### ZandP

[ZandP](https://github.com/ZandrixLabs/zandp) is a programming language
we're building from scratch. The syntax looks like Python, but there's
no Python under it, and no C or assembler either. The first compiler
was written by hand in x86-64 machine code. It's 4,886 bytes.

0.1.0 is out. It handles print, variables, if/else, while loops and
functions with recursion, and compiles to a standalone Linux executable
— nothing to install, no runtime. It's small and the limitations are
real: integers only, no lists or classes yet. The next step is file I/O
so we can rewrite the compiler in ZandP itself.

Docs: https://zandrixlabs.github.io/zandp/

## Contributing

Bug reports help a lot, especially small ones. If something breaks,
open an issue on the project with the smallest example that shows it.
Questions about a specific project belong in that project's issues too,
so the answer stays where the next person can find it.

Each repository explains how to run its tests. Patches that come with a
test get reviewed faster, mostly because they're easier to trust.
