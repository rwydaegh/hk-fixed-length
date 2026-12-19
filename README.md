# Counterexamples to the optimality of Han–Kobayashi coding at every fixed letter length

Robin Wydaeghe | Department of Information Technology, Ghent University–imec, Belgium | 19 December 2026

[Paper (PDF)](paper.pdf) | [Zenodo](https://doi.org/10.5281/zenodo.25411548) | [Website](https://robinwydaeghe.com/hk-fixed-length/) | [Lean supplement (ZIP)](https://github.com/rwydaegh/hk-fixed-length/releases/download/lean-v2/hk-fixed-length-lean.zip)

For every fixed letter length, we give Gaussian interference channels on which a longer letter achieves a higher sum rate. Each sender can choose any distribution for the inputs within a letter. The channel powers can change with the proposed length limit.

If we allow a positive loss in rate, one finite letter length suffices to approximate every rate pair for all powers and all real cross gains. The paper also gives the order of the worst loss in sum rate at equal cross gain magnitudes from 1/2 up to 1, excluding 1.

## What Lean checks

The Lean files prove Theorems 1, 9 and 10. The [proof guide](SCOPE.md) compares their statements and proofs with the paper. [Check.lean](formal/Check.lean) prints the three statements and lists the axioms used by eight results.

The [original deposit](https://doi.org/10.5281/zenodo.25411549) and the [v1.0 release](https://github.com/rwydaegh/hk-fixed-length/releases/tag/v1.0) contain a partial formalization. This supplement proves both channel estimates left open there. The revised PDF credits the Lean work and links to this repository. The mathematical text is unchanged.

Install Git and [Elan](https://github.com/leanprover/elan). From the repository root, run

```sh
cd formal
lake exe cache get
LEAN_NUM_THREADS=2 lake build +Letters:olean
lake env lean Check.lean
```

The only expected axioms are `propext`, `Classical.choice` and `Quot.sound`. See [README.txt](README.txt) for the build requirements. To check the files in the Lean supplement, run `sha256sum -c SHA256SUMS` at the repository root.

## Citation

Robin Wydaeghe (2026). *Counterexamples to the optimality of Han–Kobayashi coding at every fixed letter length*. Version 1. Zenodo. [doi:10.5281/zenodo.25411549](https://doi.org/10.5281/zenodo.25411549).

The [earlier paper](https://arxiv.org/abs/2612.24778) compares against Gaussian inputs. This paper allows arbitrary input distributions.

Robin Wydaeghe directed the research and helped develop the tools for coordinating OpenAI Codex agents. The agents developed the construction and the upper bound, wrote the proofs and Lean code, and drafted the manuscript.
