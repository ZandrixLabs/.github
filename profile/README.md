<p align="center">
  <img src="https://github.com/ZandrixLabs.png" alt="Zandrix logo" height="140">
</p>

<h1 align="center">Zandrix</h1>

<p align="center">
  Engineering the next generation of technology.<br>
  <em>Engineering beyond limitations.</em>
</p>

<p align="center">
  <a href="https://zandrixlabs.github.io/">Website</a>
  ·
  <a href="https://zandrixlabs.github.io/projects/">Projects</a>
  ·
  <a href="https://zandrixlabs.github.io/downloads/">Downloads</a>
  ·
  <a href="https://zandrixlabs.github.io/contact/">Contact</a>
</p>

----

Zandrix is an independent technology organization focused on research,
engineering, and the development of innovative software and computing
technologies. We create open-source projects, explore emerging
technologies, and build software products designed to solve real-world
problems. Our work spans artificial intelligence, systems engineering,
programming languages, developer tools, and other areas of computing.

We are starting with open-source projects. The long-term direction is
broader: research and development, open-source development, engineering
innovation, and commercial software and product development. We are
young and small, and we say so plainly — two public projects today, no
commercial products yet.

Our mission is to research, engineer, and develop innovative
technologies that make computing more capable, efficient, accessible,
and useful.

## Projects

### llmforge

[llmforge](https://github.com/ZandrixLabs/llmforge) runs large language
models on ordinary hardware. It is PyTorch-based, works on CPU, CUDA,
MPS and TPU, and loads models from Hugging Face. Latest release:
**0.2.1**.

The feature we spend most of our time on is the memory budget. Instead
of loading a whole model into RAM, you pass something like
`memory_budget=2.0` and llmforge streams layers and experts from disk
into that budget. It is slower than keeping everything resident — that
is the trade — but the answers do not change: on the 570 MMLU
questions we tested, streamed and resident output matched on every
question. There is also 4/8-bit quantization, a CLI, and an
OpenAI-style API server.

```
pip install zandrix-llmforge
```

The package name is `zandrix-llmforge`; plain `llmforge` on PyPI
belongs to someone else. Docs:
https://zandrixlabs.github.io/llmforge/

llmforge started as a clone of
[mlx-lm](https://github.com/ml-explore/mlx-lm) from the MLX community
and the Apple MLX team. We reworked it to run on PyTorch across more
hardware, but a lot of the structure is theirs and they deserve the
credit for it.

### ZandP

[ZandP](https://github.com/ZandrixLabs/zandp) is a programming language
we are building from scratch. The syntax looks like Python, but there
is no Python under it, and no C or assembler either. The first compiler
was written by hand in x86-64 machine code — 4,886 bytes. Latest
release: **v0.2.0**, with compilers for Linux, Windows and macOS.

The limitations are real: integers only, no lists, dicts or classes
yet. The roadmap adds the features needed to rewrite the compiler in
ZandP itself, then self-hosting. Docs:
https://zandrixlabs.github.io/zandp/ — downloads for every variant are
on the [Downloads page](https://zandrixlabs.github.io/downloads/).

## Contributing

Bug reports help a lot, especially small ones. If something breaks,
open an issue on the project with the smallest example that shows it,
or reach us through the
[contact page](https://zandrixlabs.github.io/contact/) — email gets a
ticket confirmation and a follow-up when the issue is resolved.

## License

Each project carries its own license in its repository.
