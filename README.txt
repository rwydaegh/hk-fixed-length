Counterexamples to the optimality of Han–Kobayashi coding at every fixed letter length
Robin Wydaeghe
Second Lean supplement, 19 December 2026

This supplement proves Theorems 1, 9 and 10 in Lean 4. The paper is a
separate PDF. SCOPE.md explains the definitions, points to the main results
and describes differences between the formal proofs and the paper.

The original supplement on Zenodo is available with version 1 of the paper
at https://doi.org/10.5281/zenodo.25411549. It left two channel estimates
unproved. The present supplement includes both proofs.

To verify the files, run the following command in this directory.

    sha256sum -c SHA256SUMS

On macOS, use shasum -a 256 -c SHA256SUMS instead.

Install Git and Elan (https://github.com/leanprover/elan). The formal
directory specifies Lean 4.36.0 and pins Mathlib and its dependencies in
lake-manifest.json. The first build needs internet access and several GB
of disk space. Run these commands on Linux, macOS or Windows with WSL.

    cd formal
    lake exe cache get
    LEAN_NUM_THREADS=2 lake build +Letters:olean
    lake env lean Check.lean

The last command prints three statements and checks eight results. Expected
axioms are propext, Classical.choice and Quot.sound. See Check.lean for
the names. Lake may also suggest switching to Lean's new module system
for imports from Mathlib. These messages do not affect the proofs.

The source files are UTF-8. No third-party library is bundled.

OpenAI Codex agents wrote the Lean code as part of the research directed
by Robin Wydaeghe.
