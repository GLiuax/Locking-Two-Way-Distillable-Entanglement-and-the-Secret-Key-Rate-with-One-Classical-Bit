# Locking Two-Way Distillable Entanglement and the Secret Key Rate with One Classical Bit

Ao-Xiang Liu, Xue-Hao Yu, and Cong-Feng Qiao

[Read the manuscript and Supplemental Material](one-bit-locking.pdf) · [LaTeX source](one-bit-locking.tex)

The manuscript addresses the question of [which entanglement measures can be locked](https://oqp.iqoqi.oeaw.ac.at/lockable-entanglement-measures). For the states in Theorem 1, Alice can publicly reveal which of two mixed states she shares with Bob without reducing either distillation rate. Discarding that one classical bit per copy can reduce both rates by arbitrarily large amounts as the local dimension grows.

The proof uses a necessary condition for secret key distillation. A successful protocol gives Alice and Bob a local test that distinguishes their state from white noise. Bounding how fast the probability of accepting white noise can decay limits the secret key rate and hence the singlet yield.

## Reading the paper

The PDF contains the main text and references on pages 1–7. The Supplemental Material begins on page 8. Sections S1–S2 cover singlet recovery and entanglement cost, S3–S5 prove the bounds on key distillation and collective tests, and S6 treats recovery of the bit from a single copy.

## Building the PDF

From the repository root, run the following command with a TeX distribution that includes XeLaTeX, REVTeX 4.2, TikZ, and the TeX Gyre and New TX fonts.

```sh
latexmk -xelatex -interaction=nonstopmode -halt-on-error one-bit-locking.tex
```

The source includes the figure, references, and all six sections of the Supplemental Material.
