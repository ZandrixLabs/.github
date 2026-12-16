# Zandrix

Hi, I'm King. Zandrix is where I build products that are more efficient,
faster, and free.

Most software today asks for more — more RAM, a bigger GPU, a monthly
subscription. I want the opposite. If something can run on the machine
you already own, it should. If it can be fast without being heavy, it
should be. And it should be free for the people using it.

Two projects live here so far.

[llmforge](https://github.com/ZandrixLabs/llmforge) runs large language
models on ordinary hardware. Instead of loading a whole model into memory
at once, you give it a budget — like `memory_budget=2.0` — and it streams
the model's layers and experts from disk into that budget. Big models,
small machine, no cloud bill. You can use it from Python code or through
its API server, and install it with `pip install zandrix-llmforge`.

I should be honest about where llmforge came from: I started by cloning
[mlx-lm](https://github.com/ml-explore/mlx-lm) from the MLX community and
replacing MLX with PyTorch, then kept building on top of it. Credit to
them for the foundation.

[ZandP](https://github.com/ZandrixLabs/zandp) is a programming language
I'm building from scratch. The syntax looks like Python because I like
how Python reads, but underneath there is no Python, no C, no assembler —
the first compiler was written by hand in x86-64 machine code and is only
4,886 bytes. The next step is to rewrite the compiler in ZandP itself, so
the language can build itself.

That's the idea behind everything here: do more with less, make it fast,
and give it away free. If you try any of it and something breaks, open an
issue — I'd rather know.
