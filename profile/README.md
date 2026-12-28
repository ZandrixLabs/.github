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

We are Zandrix, an independent engineering organization. We build
software from the ground up where we think the ground matters:
a programming language whose first compiler was written by hand in
machine code, a local inference engine for large language models,
and the identity layer for a personal assistant we are building
toward.

We are small and early, and we would rather say that plainly than
dress it up. There are no commercial products yet. What exists
today is open source, released, and usable, and the long-term
direction is broader than open source alone: research, engineering,
and eventually commercial products built on the same work.

## What we have released

### ZandP

[ZandP](https://github.com/ZandrixLabs/zandp) is our programming
language. The syntax will look familiar if you write Python. There
is no Python under it, and no C or assembler either — the first
compiler was written by hand in x86-64 machine code, 4,886 bytes.
It compiles a `.zp` file to a standalone native executable for
Linux, Windows, or macOS. Nothing to install at runtime.

Latest release: **0.3.0**. The next release, 0.4.0, adds text,
lists, dictionaries, and input, and is still unreleased while we
finish verifying it across all six platform variants. After that
comes file I/O, and then the compiler rewritten in ZandP itself.

Docs: https://zandrixlabs.github.io/zandp/

### llmforge

[llmforge](https://github.com/ZandrixLabs/llmforge) runs Hugging
Face language models locally on PyTorch, from Python, a CLI, or an
OpenAI-style HTTP server. The part we spend most time on is models
that do not fit in memory: pass `memory_budget=2.0` and weights
stream from disk through a 2 GB cache instead of loading resident.
Slower, yes. The answers held up in our tests — streamed and
resident output matched on all 570 MMLU questions we ran for
Granite, Qwen3, and Qwen2.5.

Latest release: **0.3.0**.

```
pip install zandrix-llmforge
```

The package name matters: plain `llmforge` on PyPI belongs to
someone else. Docs: https://zandrixlabs.github.io/llmforge/

llmforge started as a clone of
[mlx-lm](https://github.com/ml-explore/mlx-lm) from the MLX
community and the Apple MLX team, reworked by us to run on PyTorch
across more hardware. Much of the structure is theirs and the
credit is theirs too.

### persona

[persona](https://github.com/ZandrixLabs/persona) is the Assistant
DNA: one signed, encrypted `.dna` file that carries an assistant's
trait genes — warmth, formality, humour, caution, and the rest —
the way human DNA carries traits. A language model is the brain;
this is the part that makes one assistant different from another.
Training a genome needs no model and takes no user information.
Facts about a user belong in memory, never in the DNA.

Latest release: **0.1.0**, early and synthetic-tested only. We say
what it does not do yet in its README, including the privacy gate
our optional adapter has not passed.

```
pip install zandrix-persona
```

## How we work

`main` in each repository is exactly the released version. Work
happens on `dev` through pull requests, tests run before merge, and
documentation ships with the release it describes, not after it.
Where something is unverified — a platform we have not run on, a
gate we have not passed — the README says so. We would rather lose
a little shine than have someone build on a claim we have not
checked.

## Contributing

Bug reports help, especially small ones. If something breaks, open
an issue on that project with the smallest example that shows it.
Pull requests are welcome: we read the whole diff, run our tests,
and merge into `dev` when the change fits. If it does not fit, we
will say why specifically.

Questions that are not bugs can go through the
[contact page](https://zandrixlabs.github.io/contact/).

## License

Each project carries its own license in its repository.
