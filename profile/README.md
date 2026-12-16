# Zandrix

Hi, I'm King. Zandrix is where I build products that are more efficient,
faster, and free.

Most software today asks for more — more RAM, a bigger GPU, a monthly
subscription. I want the opposite. If something can run on the machine
you already own, it should. If it can be fast without being heavy, it
should be. And the people using it shouldn't have to pay for that.

Right now there are two projects here, and they show what I mean in two
very different ways.

## llmforge

[llmforge](https://github.com/ZandrixLabs/llmforge) runs large language
models on ordinary hardware. It's built on PyTorch and works across CPU,
CUDA GPUs, Apple MPS, and TPU, using models straight from Hugging Face.

The part I care about most is the memory budget. Instead of loading a
whole model into RAM at once, you say how much memory it may use —
`memory_budget=2.0` for 2 GB — and llmforge streams the model's layers
and experts from disk into that budget. We verified on real checkpoints
that streamed answers match resident answers on all 570 MMLU questions we
tested, so you trade some speed for a lot less memory without changing
what the model says. There's also 4-bit and 8-bit quantization for making
models smaller still.

You can use it however fits your work: from Python code with
`InferenceEngine`, from the command line, or through its OpenAI-style API
server. It also has an RL self-improvement engine that critiques and
refines its own answers without any fine-tuning. Install it with
`pip install zandrix-llmforge`.

I should be honest about where it came from: I started by cloning
[mlx-lm](https://github.com/ml-explore/mlx-lm) from the MLX community and
the Apple MLX team, then reworked it to run on PyTorch across all these
devices instead of only Apple Silicon. A lot of the structure traces back
to their work, and they deserve the credit for that foundation.

## ZandP

[ZandP](https://github.com/ZandrixLabs/zandp) is a programming language
I'm building from scratch. The syntax looks like Python because I like
how Python reads, but underneath there is no Python. There is no C
either, and no assembler — the first compiler was written by hand in
x86-64 machine code, byte by byte, and the whole compiler is 4,886 bytes.

Version 0.1.0 is out now. It has print, variables, arithmetic, if/else,
while loops, and functions with recursion, and it compiles your program
into a standalone Linux executable with nothing to install and no
runtime. It's small and honest about its limits — integers only for now,
no lists or classes yet. Next I want file reading and writing, then I'll
rewrite the compiler in ZandP itself so the language can build itself.
That's the part I'm most looking forward to.

## The idea

Do more with less. Make it fast. Give it away free.

That's the test for everything that ends up here. If you try any of it
and something breaks, open an issue — I'd rather know.
