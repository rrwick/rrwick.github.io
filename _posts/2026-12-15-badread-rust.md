---
layout: post
title:  "Badread: Python-to-Rust AI rewrite"
date:   2026-12-15
author: Ryan Wick
---

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25221054.svg)](https://doi.org/10.5281/zenodo.25221054)


As AI coding agents grow in capability, using them to rewrite bioinformatics tools (e.g. from a slower language like Python to a faster language like Rust) has become a hot topic of discussion. So I decided to take the plunge and do an AI-assisted Python-to-Rust rewrite of my long-read simulator tool [Badread](https://github.com/rrwick/Badread). It was written in single-threaded Python and was quite slow, making it a good candidate for a Rust-based reimplementation.



## Pitfalls to avoid

The [rewrites.bio manifesto](https://rewrites.bio) lists these potential risks of AI-based rewrites:
1. Correctness: are you sure the rewritten tool truly behaves like the original?
2. Attribution: who gets credit for the rewritten tool?
3. Fragmentation: multiple different AI rewrites of a tool could make the landscape a confusing mess.

Badread is my own tool, so the attribution and fragmentation problems are covered. In fact, I was largely inspired to do this based on what Heng Li said in [this blog post](https://lh3.github.io/2026/04/17/the-ai-rewrite-dilemma):
> One defensive strategy is to fight fire with fire: preemptively rewrite your own tool in Rust by yourself such that another Rust rewrite by a third party would be of little added value.

To help ensure correctness, Badread has a `--seed` option for its [pseudorandom number generation](https://en.wikipedia.org/wiki/Random_seed). Given the same inputs, options and seed, Badread's output is deterministic. So the goal for this Rust rewrite is straightforward: for a given seed, the new Badread should produce the _exact same reads_ as the old Python-based Badread. This level of compatibility probably isn't important to most users, since Badread uses a different seed with each run by default. But it is very helpful for testing the correctness of the new implementation.



## Badread v0.5.0

Using GPT-6.3 Astra[^astra], I asked for a Rust rewrite of Badread that was functionally 100% identical to Badread v0.4.2 (the last Python version). To help make the final code more readable (to me), I asked it to follow the Python implementation as closely as possible and to mimic the structure/style of other hand-written Rust projects of mine[^readability].

One thing I've learned about AI coding is that a project often involves far more small decisions than I initially realise. Left to its own devices, AI will simply make these decisions for me, and while I usually agree with the AI's calls, I don't always. So I took the process slowly, at each step having the AI "ask me clarifying questions" to ensure we stayed on the same page.

Most of the project was a straightforward Python-to-Rust translation, but in order to ensure identical behaviour, the AI had to reimplement some pieces of code that were not part of Badread: [Python's RNG](https://github.com/rrwick/Badread/blob/v0.5.0/src/random/mt.rs), [NumPy's RNG](https://github.com/rrwick/Badread/blob/v0.5.0/src/random/legacy.rs) and [edlib's global alignment](https://github.com/rrwick/Badread/blob/v0.5.0/src/alignment/edlib.rs).

The result was [Badread v0.5.0](https://github.com/rrwick/Badread/releases/tag/v0.5.0). It is 100% Rust, ~10× faster than the old Python-based implementation and easier to install (it compiles to a standalone executable binary). And at least on my Mac and Linux servers, it generates the exact same reads as Badread v0.4.2 when given the same input, settings and seed.



## Badread v0.6.0

My insistence on identical output in Badread v0.5.0 made testing correctness much easier, but it also meant sticking closely to the original Python implementation, warts and all. And having to reproduce both Python's and NumPy's RNGs just to match the old output felt a bit silly. So I then started work on another version, aiming for functional equivalence but with some fixes and enhancements. Hence the two releases in quick succession: v0.6.0 is best for most users, but v0.5.0 preserves exact compatibility with the Python version.

[Badread v0.6.0](https://github.com/rrwick/Badread/releases/tag/v0.6.0) uses a Rust RNG library (dropping the reimplemented RNGs), meaning that a given seed will produce different reads than in earlier versions, though seeded output is still deterministic and independent of thread count. It has more performance optimisations, adds multithreading and includes a bunch of miscellaneous small refinements. I also reworked how read headers are formatted, fixing a long-standing rough edge of Badread.



## Rustyread

While [Rustyread](https://github.com/natir/rustyread) is not directly related to my AI-assisted rewrite of Badread, its author Pierre Marijon deserves a shout-out. This is a Rust-based reimplementation of `badread simulate` written in 2021 – before the modern era of AI, so presumably all written by Pierre.

Rustyread's README calls it "a drop in replacement" for `badread simulate`[^training]. This is largely true for CLI compatibility with Badread v0.2.0 (the current version when Rustyread was written), but there are algorithmic differences. Some are trivial, e.g. using a different RNG. But some are more significant. For example, Rustyread uses a single-pass approach to adding read errors, while Badread periodically realigns the read to check its accuracy. In my tests, the two tools produced slightly different read accuracies when given the same settings.

Overall, Rustyread is an impressive piece of work with a strong focus on computational performance. But it's not a precise reimplementation of Badread's algorithm, so its output can differ.



## Performance

I ran these benchmarks on my MacBook (M4 Max), generating 250 Mbp of simulated reads from a _Klebsiella_ reference genome. I used Badread's default settings and matched them as closely as possible in Rustyread[^identity]. Each benchmark was run three times, and the table shows the shortest runtime and lowest RAM usage.

| Version          | Language | Threads | Runtime<br>(m:s) |  Max RAM<br>(MB) | Speedup vs<br>Badread v0.4.2 |
|----------------- |:---------|--------:|-----------------:|-----------------:|-----------------------------:|
| Badread v0.4.2   | Python   |       1 |          15:03.2 |              588 |                         1.0× |
| Badread v0.5.0   | Rust     |       1 |          01:17.9 |              115 |                        11.6× |
| Badread v0.6.0   | Rust     |       1 |          00:43.9 |              109 |                        20.6× |
| Badread v0.6.0   | Rust     |       2 |          00:22.7 |              113 |                        39.9× |
| Badread v0.6.0   | Rust     |       4 |          00:12.5 |              121 |                        72.3× |
| Badread v0.6.0   | Rust     |       8 |          00:07.4 |              126 |                       122.1× |
| Rustyread v0.4.1 | Rust     |       1 |          00:35.7 |              675 |                        25.3× |
| Rustyread v0.4.1 | Rust     |       2 |          00:24.0 |              678 |                        37.7× |
| Rustyread v0.4.1 | Rust     |       4 |          00:10.0 |              681 |                        90.0× |
| Rustyread v0.4.1 | Rust     |       8 |          00:05.1 |              683 |                       176.9× |

Not too shabby! Badread v0.5.0 got ~10× faster just by moving to Rust. Badread v0.6.0 brought another ~2× speedup from algorithmic improvements and then more from multithreading. Overall, Badread is now more than 100× faster than the old Python implementation. I hope it can shed its reputation as the slowest of the long-read simulators.

Compared to Badread v0.6.0, Rustyread was usually a bit faster but used more RAM. And as mentioned above, its algorithm diverges a bit, so it's not quite an equivalent tool.



## Final thoughts

People often talk about vibe coding in binary terms (vibe-coded or not), but I think of it as a spectrum:
<figure style="display: grid; grid-template-columns: 1fr 1fr; gap: 0.5em 1em; margin: 1.5em 0;">
  <strong>Full-human</strong>
  <strong style="text-align: right;">Full-vibe</strong>
  <div aria-hidden="true" style="grid-column: 1 / -1; height: 5px; border-radius: 5px; background: linear-gradient(to right, #218cad, #a66acf);"></div>
  <div style="font-size: 0.9em;">100% hand-written<br>No help from AI</div>
  <div style="font-size: 0.9em; text-align: right;">100% AI-written<br>No human review</div>
</figure>

In 2026, the full-human end of the spectrum feels anachronistic, like using a typewriter. But the full-vibe end of the spectrum can be reckless, especially for scientific code. As discussed above, AI is very good at making assumptions and filling in gaps, and a rapidly vibe-coded project can diverge from the intended goal. So most of my work now resides somewhere in the middle of this spectrum. For less critical code or things that are easy to verify (e.g. formatting terminal output), I can lean to the vibe side. For the scientific algorithm at the core of a program, I want to stay closer to the human side. As AI continues to get better, there is always the temptation to let it take the reins, and it takes some willpower to resist!

For this Badread rewrite, the initial port to Rust (v0.4.2 to v0.5.0) was pretty vibey. I did look at the code, but I was mostly relying on exact-same-output tests to verify correctness. The later refinements (v0.5.0 to v0.6.0) were in the middle – AI did most of the heavy lifting, but I was inspecting and sometimes editing the code at each step.

Overall, I'm happy with the result and now wondering which of my other repos could benefit from the same treatment. As Heng said in the above quote, I might want to do it myself before someone else does...



## Footnotes

[^astra]: As of December 2026, GPT-6.3 Astra is OpenAI's latest model, and I did the rewrite using Codex, OpenAI's coding harness.

[^readability]: I was lucky enough to learn Rust before the modern AI era, so while this Badread rewrite was done by AI, it is not a black box to me – I can read the code myself.

[^training]: Rustyread does not reimplement Badread's model-training commands, but most users probably don't use those.

[^identity]: Rustyread requires integer identity values, so I used `--identity 95,99,2` instead of Badread's default `--identity 95,99,2.5`.
