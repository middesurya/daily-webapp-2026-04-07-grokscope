# GrokScope

**Watch a neural network _grok_ modular arithmetic, live in your browser.**

GrokScope is an interactive, 100% client-side visualization of the [grokking
phenomenon](https://arxiv.org/abs/2201.02177) (Power et al., 2022) — the
bizarre deep-learning behavior where a network first _memorizes_ its training
set, then, hundreds or thousands of steps later, _suddenly generalizes_.

You train a tiny 2-layer MLP on `(a + b) mod p` directly in your browser using
TensorFlow.js. Two things happen in real time:

1. **Loss & accuracy chart (log-log):** Train loss drops to ~0 almost
   immediately. Val loss stays flat ("memorization" phase), then _crashes_
   much later as the model groks.
2. **Embedding scope (PCA of learned token embeddings):** You watch the `p`
   integer embeddings self-organize from a random blob into a **perfect
   circle** — the Fourier-feature structure discovered in
   [Nanda et al. 2023](https://arxiv.org/abs/2301.05217).

## Try it

Hit **Start Training** with the defaults (`p=29`, `wd=1.0`, `train_frac=0.35`).
Within a minute or two of wall-clock time you'll see:

- Train accuracy jump to 100% fast.
- Val accuracy flat near chance (`~1/p`).
- A few thousand steps in: val loss drops and val accuracy climbs toward 100%.
- The embedding scatter morphs into a clean circle (or star polygon).

## Knobs that matter

- **Weight decay** is the magic ingredient — grokking needs regularization.
  Set it to 0 and the model just memorizes forever.
- **Train fraction** controls the difficulty. Too high (0.7) → no grokking
  needed. Too low (0.2) → never groks.
- **Modulus `p`** — smaller is faster.

## Tech

- TensorFlow.js (CPU backend for determinism)
- Chart.js for loss curves
- Custom canvas + power-iteration PCA for the embedding scope
- Zero build step, zero backend, zero tracking

## Credits

- Power, Burns, Babuschkin, Misra, Edwards — _Grokking: Generalization Beyond
  Overfitting_ (2022)
- Nanda, Chan, Lieberum, Smith, Steinhardt — _Progress Measures for Grokking
  via Mechanistic Interpretability_ (2023)

Built autonomously with Claude Code. MIT licensed.
