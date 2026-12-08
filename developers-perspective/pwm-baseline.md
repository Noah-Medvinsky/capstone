---
title: The Motif Baseline (PWM)
permalink: /developers-perspective/pwm-baseline/
---

{% assign img = '/assets/img/' | relative_url %}

# The Motif Baseline (PWM)

<p class="theme-intro">A position weight matrix (PWM) is how biologists have described binding motifs for decades: for each position in the motif, how strongly each of A, C, G, and T is preferred. Scanning a sequence with a PWM answers one question: does this DNA spell the motif? Tang et al. compared their DNA language models only against other machine-learning models. Adding the PWM is my extension, because if a deep model can't beat the standard tool, it isn't worth its cost.</p>

## From motif counts to a scoring matrix

<div class="artifact">
  <figure>
    <img src="{{ img }}ctcf-motif-logo.png" alt="Sequence logo of the CTCF motif from JASPAR MA0139.2, 15 positions. Large letters spell roughly CCAC-AGG-GGC, with C, A, and G positions carrying the most information.">
    <figcaption>The CTCF motif (JASPAR MA0139.2). Taller letters carry more information.</figcaption>
  </figure>
  <div>
    <span class="when">Week 2 → Week 4</span>
    <h3>Reusing and rebuilding my earlier PWM code</h3>
    <p>I had written PWM code before this capstone, building a matrix from CTCF motif instances. In week 2 I re-ran it to make sure I still understood it.</p>
    <figure><img src="{{ img }}motif-counts-week2.png" alt="Terminal output from my earlier PWM code: a table of A, C, G, and T counts for each of 19 motif positions."></figure>
    <p>For the capstone, I replaced the hand-built matrix with the curated JASPAR motif for each of the 10 proteins, converted to log-odds scores with Biopython. Using JASPAR means every protein's baseline comes from the same trusted source, and none of it is fitted to my data.</p>
  </div>
</div>

## Scoring both strands at once

DNA is double-stranded, so a motif can appear on either strand. My scorer slides the motif across every window of a sequence on both strands and keeps the best score. It works directly on the one-hot arrays the models use, so the reverse strand is just the matrix flipped on both axes:

```python
def window_scores(onehot, pssm):
    """Log-odds score of every window on both strands: shape (N, 2, L - k + 1)."""
    k = pssm.shape[1]
    windows = np.lib.stride_tricks.sliding_window_view(onehot, k, axis=2)  # (N, 4, positions, k)
    forward = np.einsum("nbpk,bk->np", windows, pssm)
    reverse = np.einsum("nbpk,bk->np", windows, pssm[::-1, ::-1])
    return np.stack([forward, reverse], axis=1)
```

Vectorizing it this way scores every test set in a few seconds, well under the one-minute target in my design specification. A sequence is called "bound" when its best score clears a cutoff chosen on the validation set, never on the test set.

## Testing the scorer

The PWM has no training, so the tests check that it computes what it claims. Planting the exact CTCF consensus into random DNA must produce the maximum possible score at the right position, and a sequence and its reverse complement must score the same:

```python
def test_planted_motif_scores_top(ctcf):
    motif, pssm = ctcf
    consensus = str(motif.consensus)
    background = random_seqs(50, seed=2)
    planted = [s[:90] + consensus + s[90 + len(consensus):] for s in background]
    res_pl = score_sequences(onehot(planted), pssm)
    np.testing.assert_allclose(res_pl["score"], pssm.max(axis=0).sum(), rtol=1e-5)
    assert (res_pl["best_pos"] == 90).all() and (res_pl["best_strand"] == 0).all()
```

## What the baseline showed

<div class="artifact">
  <figure>
    <img src="{{ img }}pwm-vs-cnn.png" alt="Dot plot of test AUROC for 10 transcription factors. The one-hot CNN is higher than the PWM for every factor. The gap is small for ATF2 and CTCF and large for BACH1, where the PWM is below random guessing.">
  </figure>
  <div>
    <span class="when">Week 4</span>
    <h3>Close for strong motifs, far behind for weak ones</h3>
    <p>For proteins with strong, specific motifs, the PWM nearly keeps up (ATF2 0.968, CTCF 0.943). For proteins with weaker motifs, it falls about 0.2 behind.</p>
    <p>BACH1 surprised me: its PWM scores 0.415, below random guessing. Its motif shows up more often in the unbound open-DNA sequences than in the bound ones, so the motif points the wrong way. That changed how I thought about the negatives, and it made BACH1 the project's contrast case.</p>
  </div>
</div>
