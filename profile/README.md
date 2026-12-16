# ZandrixAI

Hi, I'm King. This is where I build the pieces of the AI assistant I have
wanted for a long time — something like Jarvis, but mine. It should run on
my own machine, work offline by default, and only go online when a task
really needs it.

Two projects live here so far.

[llmforge](https://github.com/ZandrixAI/llmforge) is the brain. It runs
Hugging Face language models with PyTorch, and the part I care about most
is that you don't need a huge machine for it. You give it a memory budget,
like `memory_budget=2.0`, and it streams the model's layers and experts
from disk into that budget instead of loading everything into RAM at once.
You can use it from Python code or through its API server, whichever fits
your app. Install it with `pip install zandrix-llmforge`.

I should be honest about where llmforge came from: I started by cloning
[mlx-lm](https://github.com/ml-explore/mlx-lm) from the MLX community and
replacing MLX with PyTorch, then kept building on top of it. Credit to
them for the foundation.

[ZandP](https://github.com/ZandrixAI/zandp) is a programming language I'm
building from scratch. The syntax looks like Python because I like how
Python reads, but underneath there is no Python, no C, no assembler — the
first compiler was written by hand in x86-64 machine code. The next step
is to rewrite the compiler in ZandP itself, so the language can build
itself.

That's the direction for everything here: local first, private by
default, and honest about what works and what doesn't yet. If you try any
of it and something breaks, open an issue — I'd rather know.
