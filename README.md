# Quartic bounds and rational slices toward Vandiver's conjecture

Anonymous manuscript, version 1, released 2 December 2026.

**Paper:** [PDF](paper/vandiver-quartic-bounds-and-slices.pdf) · [LaTeX source](paper/main.tex)

The manuscript is entitled *Unconditional Vanishing of A40(p) and A52(p) for All Odd Primes p, an All-Weight Quartic Radical Bound, and Rational-Slice Estimates*.

Its principal results concern:

- all-prime vanishing of the fixed cyclotomic class-group components A40 and A52, with cyclotomic-unit certificates;
- an explicit quartic bound for the logarithm of the squarefree radical of the order of K2e(Z), using specified intermediate results in Alpöge's released Lean development;
- an effective rational-slice exceptional-set estimate improving the qualitative Guo–Tao estimate;
- real-subfield lattice estimates and the applications stated in the manuscript.

The radical bound concerns the distinct prime divisors of a group order, and must be distinguished from a bound on the complete torsion order. The results do not establish the full Vandiver conjecture. Auxiliary GRH statements, where included, are explicitly labelled in the paper.

This is a research preprint. It has not undergone external peer review. Formal verification covers parts of the supporting project, rather than every argument in this manuscript. The manuscript contains its AI-assistance disclosure and references to prior work, including the earlier pointwise K-group paper. This release is a separate manuscript.

The document has no author byline or PDF author metadata. Bibliographic references retain their correct author names. The hosting account and earlier related publications may link to the contributors; this is content anonymity, not an unlinkability guarantee.

`AUTHORSHIP-COMMITMENT.txt` contains a SHA-256 commitment to a privately retained, randomly salted authorship statement binding the author list to these exact paper and source bytes. The names and opening data are not in this repository. The commitment does not identify an author unless opened.

`RELEASE-MANIFEST.sha256` binds the public payload. The RFC 3161 evidence in `timestamp/` binds that manifest to an independently signed timestamp. A timestamp records the existence of exact bytes; it does not certify correctness or authorship. See `timestamp/VERIFICATION.txt` for the verification commands and certificate information.

The single-file source uses pdfLaTeX and standard AMS/LaTeX packages. Compile twice to resolve cross-references:

```sh
cd paper
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
```

The public source and PDF are the manuscript release. Full research working directories, private notes, build logs and large cluster evidence are not bundled here. No additional reuse licence is granted by this repository.
