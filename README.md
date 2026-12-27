# Rosenblatt mixing and Bernoulli shifts at the exponential threshold

**Zhouding Liu** · 28 December 2026 · 21 pages

[Read the paper (PDF)](Ornstein.pdf) · [Zenodo record](https://doi.org/10.5281/zenodo.25694891) · [How to cite](#citation)

**Ornstein’s question.** If the distant past and future of a stationary process become asymptotically independent in the sense of Rosenblatt, must its shift be isomorphic to an independent and identically distributed (iid) shift?

The paper gives a negative answer even for fair bits. The rate matters. A single process can beat every stretched exponential mixing bound and still fail to be Bernoulli. Exponential decay along even one subsequence forces the Bernoulli property.

> **Author’s statement — Zhouding Liu**  
> I wrote this manuscript entirely myself, without assistance from any large language model (LLM).

AI assistance was used to prepare the GitHub description, README, topics and citation files and to upload the author’s original PDF unchanged.

## The exponential threshold

Theorem 1.1 compares two past–future dependence coefficients. Rosenblatt’s $\alpha(n)$ tests events, while $\rho(n)$ measures maximal correlation between square-integrable functions.

- **Exponential decay along a subsequence.** On a standard Borel alphabet, if $\alpha(n) \le e^{-cn}$ for some $c>0$ and infinitely many $n$, the shift is Bernoulli.
- **Every sublinear exponent.** Given any nonnegative $w(n)=o(n)$, any fixed positive integer $s$ and any $\eta>0$, the paper constructs stationary, $s$-wise independent fair bits with $\rho(n)\to 0$ and $\rho(n)\le e^{-w(n)}$ eventually. Their Ornstein $\bar d$ distance to the class of factors of iid shifts is at least $1/2-\eta$.

For example, taking $w(n)=n/\log(n+1)$ gives a single counterexample satisfying $\rho(n)\le e^{-n^\gamma}$ eventually for each $0<\gamma<1$.

## Guide to the paper

| Result | Where to look |
| --- | --- |
| **Theorem 1.1** · The mixing rate that forces a Bernoulli shift | p. 1 |
| **Theorem 1.2** · With trivial past tail, the distance to iid factors under whole-block mismatch cost tends to zero for Bernoulli shifts and to one otherwise | pp. 1–2 |
| **Theorem 1.3** · For a Rosenblatt-mixing finite-alphabet process that is non-Bernoulli, excess entropy grows faster than the logarithm of the block length | p. 2 |
| **Theorem 1.4** · Sharp coupling costs for independent comparison words with a prescribed marginal | p. 3 |

For the formulation of Donald Ornstein’s question, see Benjamin Weiss, [*Some generic properties of processes*](https://arxiv.org/abs/2507.21620), p. 1, cited as reference [8] in the paper.

## Citation

Liu, Z. (2026). *Rosenblatt mixing and Bernoulli shifts at the exponential threshold*. Zenodo. [https://doi.org/10.5281/zenodo.25694891](https://doi.org/10.5281/zenodo.25694891)

[Download BibTeX](citation.bib) · [Citation File Format](CITATION.cff)

## Keywords and classification

**Keywords** · Ornstein’s question, Rosenblatt strong mixing (alpha-mixing), rho-mixing, maximal correlation, Bernoulli shifts, very weak Bernoulli, Ornstein’s d-bar distance, factors of iid, stationary couplings and joinings, excess entropy, Hamming distance, finite-order independence.

**MSC 2020** · Primary 60G10, 37A35 · Secondary 37A25, 60E15, 60J10.
