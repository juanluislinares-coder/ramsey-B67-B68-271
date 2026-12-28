# The book Ramsey number R(B_67, B_68) is 271

Juan Luis Linares O. (ORCID https://orcid.org/0009-0007-6510-8409) · 26 December 2026 · S1N

Spanish version: Ramsey270_es.pdf (source Ramsey270_es.tex) is the same note in Spanish, and LEEME.md is this page in Spanish.

B_k is the book with k pages, that is, k triangles sharing an edge. This package gives a red/blue coloring of K_270 with no red B_67 and no blue B_68. With the upper bound R(B_{n-1}, B_n) <= 4n-1 of Rousseau and Sheehan (1978) this proves R(B_67, B_68) = 271, the case n = 68. The value was known to be 270 or 271.

| File | Content |
|---|---|
| Ramsey270.pdf, Ramsey270.tex | Two-page note with the construction and a check by 67 integer inequalities |
| A_R204165_m135.txt, B_CERO_270.txt | The two sets of residues modulo 135 (the first letter is a label) |
| verify.py | Independent check in Python, no dependencies |
| verificar.s1n | Independent exhaustive check in S1N-PROG |
| Ramsey270.lean | Lean 4 proof of both bounds |
| SHA256SUMS.txt | File hashes |

## Quick check

    python3 verify.py
    shasum -a 256 -c SHA256SUMS.txt

The program needs Python 3.10 or later and takes about a second. It builds the coloring and examines all 36,315 edges. The expected counts are 18,090 red edges with at most 66 pages and 18,225 blue edges with at most 67 pages.

## Formal proof

Ramsey270.lean imports Mathlib and contains both sets and all definitions. The verified environment used Lean 4.29.1 and Mathlib revision 5e932f97dd25535344f80f9dd8da3aab83df0fe6. From a Lean project with this Mathlib revision built, run

    lake env lean /path/to/Ramsey270.lean

To inspect the dependencies, add the following line to a working copy and rerun Lean. The expected axioms are propext, Classical.choice and Quot.sound.

    #print axioms ramsey_B67_B68_eq_271

The theorem states the two adjacent bounds directly. A symmetric coloring on 270 vertices avoids both books, and every symmetric coloring on 271 vertices has a red edge with at least 67 red pages or a blue edge with at least 68 blue pages. The upper bound is due to Rousseau and Sheehan. The file proves it again instead of assuming it. The compiled proof was also checked with leanchecker.

## Provenance

Juan Luis Linares O. directed the work with his S1N system. AI assistance came from Claude, Gemini and OpenAI Codex. The coloring was found by a computer search on one GPU. The proof does not depend on the search.

Related cases by the same author: R(B_63, B_64) = 255 (https://doi.org/10.5281/zenodo.25422277) and R(B_64, B_65) = 259 (https://doi.org/10.5281/zenodo.25432296).

License: CC BY 4.0.
