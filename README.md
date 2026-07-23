# Rank-Selected Smoothing Transforms

**Saturation Rigidity of Bounded Fixed Points and an Atomic Bifurcation**

Guangyu Wang · <billgywang@gmail.com> · July 2026

[`paper/rank-selected-smoothing-transforms.pdf`](paper/rank-selected-smoothing-transforms.pdf)

---

## What this is

A study of the **rank-selected smoothing transform** $T_{m,d}$, a scale-invariant
random recursive distributional operator in which the summands and their random
signs are coupled through the order statistics of a *single* sample:

> draw $m$ i.i.d. copies, keep the top $d$ by magnitude, attach independent
> symmetric signs, normalize the absolute sum.

Formally, with $U_{(1)}\ge\dots\ge U_{(m)}$ the order statistics and
$\eta_i$ independent symmetric Rademacher,

$$X=\sum_{i\le d}U_{(i)}^2,\qquad W=\Big|\sum_{i\le d}\eta_iU_{(i)}\Big|,\qquad
\mathcal G_{m,d}(\nu)=\frac{\mathbb E[X]}{d\,\mathbb E[U^2]},\qquad
T_{m,d}(\nu)=\mathrm{Law}\!\left(W/\sqrt{\mathbb E[W^2]}\right).$$

This is neither a linear smoothing transform nor a max-type recursion: the
"weights" are the indicator of being ranked in the top $d$, so weights and
summands are strongly dependent functions of the same sample.

The operator arises as the linearized shape dynamics of a noisy layered
inference network with an inspect-then-select rule ($m$ = inspection bandwidth,
$d$ = use bandwidth), but is studied here as a probabilistic object in its own
right. The network motivation is confined to Appendix A.

## Main results

| Result | Statement |
|---|---|
| **Lemma 2.2** | Universal deterministic bounds $1\le\mathcal G_{m,d}\le m/d$, no tail assumptions |
| **Theorem 3.1** | No-selection anchor: $\mathcal G_{d,d}=1$ for every shape |
| **Theorem 4.1** | **Saturation rigidity:** any nonzero *bounded-support* fixed point has $\mathcal G=d$ exactly — no finite-$m$ deficit, no top atom required |
| **Proposition 4.4** | The top-atom mass is an exactly **closed one-dimensional coordinate**: $\alpha\mapsto F_{m,d}(\alpha)=2^{1-d}\mathbb P(\mathrm{Bin}(m,\alpha)\ge d)$ |
| **Theorem 4.8** | $F_{m,d}$ has at most two distinct positive roots — unstable $\alpha_-$, stable $\alpha_+$ — via unimodality of the Beta density $F'$ |
| **Proposition 4.10** | Incomplete-Beta continuation gives a well-defined saddle-node value $x_{\rm SN}(d)$ with $m_{\rm atom}=\lceil x_{\rm SN}\rceil$ |
| **Theorem 4.13** | For $m\ge m_{\rm atom}(d)$ a bounded fixed point with a top atom **exists** (Schauder–Tychonoff in the sup-normalized picture) |
| **Proposition 4.15** | $\nu^\dagger_d=\mathrm{Law}(|S_d|/\sqrt d)$ is the canonical $m\to\infty$ asymptotic approximate fixed shape |
| **Theorem 5.1** | The Poisson equation $d\,\mathbb P(\mathrm{Poi}(\lambda){=}d)=\mathbb P(\mathrm{Poi}(\lambda){\ge}d)$ has a unique positive root |
| **Proposition 5.2** | Rigorous lower bound $m_{\rm atom}(d)\ge (d/e)2^{d-1}$ |

The rigidity in Theorem 4.1 comes from the interaction of self-similarity with
the $1$-homogeneity of $\operatorname{ess\,sup}$: it needs only that the support
be bounded, not that the maximum be attained.

**Stated as conjectures, not theorems:** the coarse onset scale
$x_{\rm SN}=\Theta(d2^{d-1})$ (Conjecture 5.3) and the precise Poisson prefactor
$x_{\rm SN}\sim 2^{d-1}\lambda_d/Q_d$ (Conjecture 5.4). Section 5 contains a
quantified diagnosis of *why* the natural total-variation route to the latter
fails.

## Open problems

The central one (Q1′, §10): is $\sup_{\nu\in\mathrm{Fix}(T_{m,d})}\mathcal G(\nu)<d$
for $m<m_{\rm atom}$? This would give $m_{\rm bdd}=m_{\rm atom}$ and close the
classification of bounded fixed points. Appendix B records **three natural
attacks that fail**, with the reason each fails — a fourth-moment identity that
degenerates at criticality, a large-deviation tail dictionary contradicted
numerically, and a tail self-consistency relation that turns out to be a
tautology. These are documented so they are not re-attempted.

## Repository layout

```
paper/    LaTeX source and compiled PDF
code/     rsst.py (core), experiments.py (all numerics), make_figures.py
figures/  generated TikZ figure, produced by make_figures.py
```

## Reproducing the numerics

```bash
pip install numpy scipy
cd code
python experiments.py threshold   # Prop 4.10: x_SN, ceiling, direct search
python experiments.py roots       # Thm 4.8: the two branches
python experiments.py saturation  # Section 9 saturation table
python experiments.py all         # everything (~30 min)
```

Each experiment prints the paper section it supports. To regenerate Figure 1
(the paper `\input`s it, so it is never hand-drawn):

```bash
python make_figures.py > ../figures/fig_saddlenode.tex
cd ../paper && pdflatex rank-selected-smoothing-transforms.tex
```

### A note on the hard invariant

`rsst.check_gain_bounds` enforces $1\le\mathcal G\le m/d$ (Lemma 2.2) on every
reported gain and **raises** on violation. This is not decoration: an earlier
draft of this work reported $\mathcal G=3.49$ for $d=3,m=10$, which is
impossible since $m/d=3.33$. The cause was finite-sample bias in the ratio
estimator for very heavy-tailed inputs, where the empirical second moment is
dominated by a few large values. Every numerical claim in the paper now passes
this test by construction.

### Error bars

Publication-grade gains use `experiments.gain_with_replicas`: $R$ *independent*
runs (different seeds), each time-averaged after burn-in to yield one sample,
with the reported s.e. the run-to-run standard deviation over $\sqrt R$. A
within-run time average is autocorrelated and would understate the variance.

## Status

Independent research preprint, not yet submitted. The rigorous core
(rigidity → closed atomic coordinate → saddle-node → existence) is
self-contained; the reconstruction interpretation is explicitly conditional on
four unproved hypotheses (H1)–(H4), collected in Appendix A, and is presented as
motivation rather than as a theorem.

## Citation

```bibtex
@misc{wang2026rankselected,
  author = {Wang, Guangyu},
  title  = {Rank-Selected Smoothing Transforms: Saturation Rigidity of
            Bounded Fixed Points and an Atomic Bifurcation},
  year   = {2026},
  note   = {Preprint}
}
```

## License

Paper text and figures: [CC BY 4.0](LICENSE-CC-BY-4.0).
Code: [MIT](LICENSE-MIT).
