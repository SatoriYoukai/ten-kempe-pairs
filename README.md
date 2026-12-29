# All ten color pairs in a near-diameter graph in four dimensions

Siyuan Li · [Paper](main.pdf) · [LaTeX source](main.tex) · [Checksums](SHA256SUMS)

The answer to the [question following Proposition 6.2 on page 13 of Hexagon 2612.11433v1](https://hexagonmath.org/pdf/2612.11433v1#page=13) is yes. At a vertex of degree five, a single coloring of the graph with that vertex removed can realize all ten alternating paths with their required four-critical witnesses. Both examples are four-colorable. The four-dimensional Borsuk problem remains open here.

An edge joins points at distance at least $\ell$. The two constructions make different choices about which data stay fixed.

- [Theorem 1](main.pdf#page=1) uses the same 31-vertex graph for every $\ell<1$ sufficiently close to one. The [point sets](main.pdf#page=3) have diameter one and lie in one body of constant width one with no four points mutually at distance at least 0.96.
- [Theorem 2](main.pdf#page=2) works in the ordinary ball of diameter one for $0.998\le\ell<1$. Its [construction](main.pdf#page=4) allows the graph to vary. The [minimum number of points](main.pdf#page=5) has order $(1-\ell)^{-1}$ as $\ell$ tends to one.
- For the fixed graph, the [nearest extendible coloring](main.pdf#page=6) changes 16 of 30 entries. The [last section](main.pdf#page=7) bounds the number of edges necessarily shorter than one.

## Rebuilding the paper

The arguments require no numerical verification. Run `tectonic main.tex` to build the PDF. The supplied copy was built with Tectonic 0.17.0 and `SOURCE_DATE_EPOCH=1798502400`. The timestamp is fixed for reproducibility. It does not record the date of discovery or publication.

## A fixed unit star for all ten Kempe pairs

[Companion note](fixed.pdf) · [LaTeX source](fixed.tex)

In the [fixed-graph construction of the first paper](main.pdf#page=3), the five neighbors approach a common limit. [Theorem 1 of this note](fixed.pdf#page=1) keeps the vertex and all five neighbors at fixed positions, with five edges of length exactly one. For every sufficiently high threshold below one, one coloring after deletion realizes all ten pairs in the same body of constant width one. The examples remain four-colorable. Internal vertices on the paths can still approach each other.

Build the note with `tectonic fixed.tex`. The supplied copy uses Tectonic 0.17.0 and `SOURCE_DATE_EPOCH=1798569000`. The two papers use fixed build timestamps for reproducibility. These timestamps do not date discovery, writing or publication. The Git history records the separate versions.

## Contributions

Siyuan Li organized this project and set its goals and review criteria. OpenAI Codex with GPT models developed the construction and proofs, wrote this paper and conducted internal reviews. There has been no independent human verification. We make no claim of priority or of optimality for the example size or short-edge bound.
