Counterexamples to the optimality of Han–Kobayashi coding at every fixed letter length
Robin Wydaeghe
Supplement to version 1, 19 December 2026

This archive contains a partial formalization in Lean. The paper is a
separate PDF. Read SCOPE.md for the precise limits of the formal results.
In particular, the main theorem still has unproved channel hypotheses in
Lean. A successful build checks the statements in the source files.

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

The final command prints the axioms for selected results. The only expected
axioms are propext, Classical.choice and Quot.sound. See Check.lean for
the names. The source files are UTF-8. No third-party library is bundled.

OpenAI Codex agents wrote the Lean code as part of the research directed
by Robin Wydaeghe.
