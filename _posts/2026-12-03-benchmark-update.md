---
layout: post
title:  "Benchmark update: GoldRush, Shasta and new versions"
date:   2026-12-03
author: Ryan Wick
---

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24766431.svg)](https://doi.org/10.5281/zenodo.24766431)

Since my [last update](https://rrwick.github.io/2026/07/24/benchmark-update.html) to the [Autocycler paper](https://doi.org/10.1093/bioinformatics/btaf474) benchmarks, some tools have gotten new versions:
- [Autocycler](https://github.com/rrwick/Autocycler): v0.6.2 → v0.6.3 → v0.7.0 → v0.8.0 → v0.8.1
- [Flye](https://github.com/mikolmogorov/Flye): v2.9.6 → v2.9.7
- [Hybracter](https://github.com/gbouras13/hybracter): v0.14.0 → v0.14.1
- [Ilesta](https://github.com/yvlaere/Ilesta): v1.2.1 → v1.3.0 → v1.4.0 → v1.5.0 → v1.5.1
- [Myloasm](https://github.com/bluenote-1577/myloasm): v0.6.0 → v0.7.0 → v0.7.1
- [Plassembler](https://github.com/gbouras13/plassembler): v1.8.3 → v1.8.4 → v1.8.5 → v1.8.6 → v1.9.0[^plassembler]


I also added two new assemblers to the benchmark:
- [GoldRush](https://github.com/BirolLab/goldrush) v1.2.2
- [Shasta](https://github.com/paoloshasta/shasta) v0.14.0

GoldRush has been around for a while, but I had missed it, so it's new to me. I had known about Shasta, but it performed poorly on bacterial genomes in my [2019 benchmark](https://f1000research.com/articles/8-2138), so I had dismissed it. But Shasta has gotten many updates since that old benchmark, so I decided to give it another shot.



## Updated results

All of the plots in this post use a pseudo-log transform on the y-axis.

Below is an updated Figure 2 from the Autocycler paper, with current versions for all tools. Error counts are shown on the y-axes (lower is better):

<p align="center"><picture><source srcset="/assets/images/autocycler_update_3_figure_2-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/autocycler_update_3_figure_2.png" alt="Autocycler benchmark updated results" width="100%"></picture></p>

For a detailed breakdown of error types, see this updated Figure S1: <a href="/assets/images/autocycler_update_3_figure_s1.png" target="_blank">detailed results by error type</a>.

This is an updated Figure S5, showing runtime and memory usage (lower is better):
<p align="center"><picture><source srcset="/assets/images/autocycler_update_3_figure_s5-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/autocycler_update_3_figure_s5.png" alt="Autocycler benchmark updated results" width="100%"></picture></p>

And for the tools with updated versions, here are some plots that show their metrics across versions[^versions]:<br><a href="/assets/images/autocycler_update_3_flye.png" target="_blank">Flye</a>, <a href="/assets/images/autocycler_update_3_hybracter.png" target="_blank">Hybracter</a>, <a href="/assets/images/autocycler_update_3_ilesta.png" target="_blank">Ilesta</a>, <a href="/assets/images/autocycler_update_3_myloasm.png" target="_blank">Myloasm</a>, <a href="/assets/images/autocycler_update_3_autocycler.png" target="_blank">Autocycler</a> and <a href="/assets/images/autocycler_update_3_autocycler_fast.png" target="_blank">Autocycler-fast</a>.



## Discussion

Regarding the assemblers with new versions, Hybracter and Myloasm performed similarly to the last versions I tested. As advertised in its [release notes](https://github.com/mikolmogorov/Flye/releases/tag/2.9.7), the new version of Flye is mainly about speed: v2.9.7 took 23% less time to run than v2.9.6. Ilesta has had a lot of development since my last update, and its assemblies were much improved, but runtime sometimes increased. Finally, the Autocycler pipelines didn't change much, since Autocycler's consensus algorithm hasn't changed, so any differences were due to the updates in the input assemblers.

GoldRush performed quite poorly in this benchmark – for most error types it was the worst of all tested tools. [Its paper](https://www.nature.com/articles/s41467-023-38716-x) demonstrated it on big eukaryotic genomes, so bacterial genomes might be outside its niche. I had tentatively added it to [Autocycler helper](https://github.com/rrwick/Autocycler/wiki/Autocycler-helper) (how I ran it for this benchmark), but based on these results, I decided to not keep it as a supported assembler in Autocycler helper.

Shasta, on the other hand, did better than I expected. It wasn't the best assembler on any tested metric, but it performed similarly well to other assemblers that I regularly use. So I decided that Shasta does deserve a place in Autocycler helper, and I've released a new version that includes it: [Autocycler v0.8.2](https://github.com/rrwick/Autocycler/releases/tag/v0.8.2).



## Footnotes

[^plassembler]: Plassembler only assembles plasmids, so it isn't tested directly in this benchmark. But it's used by Hybracter, Autocycler and Autocycler-fast, so its new version might change results for those pipelines.

[^versions]: I didn't test every version of these tools, just the current version plus any previous benchmark results that I already had.
