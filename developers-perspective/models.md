---
title: The Deep Learning Models
permalink: /developers-perspective/models/
---

{% assign img = '/assets/img/' | relative_url %}

# The Deep Learning Models

<p class="theme-intro">The project compares two deep models against the PWM. Both use the exact same network; the only thing that changes is what the network sees. That design comes from Tang et al., and it makes the comparison fair: any difference in results comes from the input representation, not from a better or worse architecture.</p>

## How the pipeline changed

<div class="artifact">
  <figure>
    <img src="{{ img }}arch-sketch-week3.jpg" alt="Hand-drawn week 3 pipeline: public dataset, then data validation, then two branches. The left branch, labeled Google Colab, runs HyenaDNA embeddings into logistic regression. The right branch, labeled local PC, runs PWM scoring. Both feed a predictions table, then evaluation and error analysis, then figures and tables.">
    <figcaption>My week 3 plan, sketched by hand.</figcaption>
  </figure>
  <div>
    <span class="when">Week 3 plan</span>
    <h3>Two branches, one on Colab</h3>
    <p>The first design had two branches: HyenaDNA embeddings fed into logistic regression on a Google Colab GPU, and the PWM on my laptop. Both would write to one predictions table that feeds a single evaluation step. That last idea survived unchanged, and it is why every method can be compared on the identical test sequences.</p>
    <p>Two things changed. HyenaDNA-tiny turned out to be small enough (1.6 million parameters) to run on my laptop CPU at about 20 seconds per 1,000 sequences, so I dropped Colab. And I added the authors' CNN as the main model, keeping logistic regression as a simpler probe.</p>
  </div>
</div>

<span class="when">Final pipeline</span>
<div class="flow" role="img" aria-label="Final pipeline: the ChIP-seq dataset is validated, then three methods run on a laptop: the PWM motif scan, the one-hot CNN, and HyenaDNA embeddings into the same CNN. All three write to one predictions table, which feeds AUROC with bootstrap confidence intervals and the error analysis.">
  <div class="node">ChIP-seq data, 10 proteins<small>validated: sizes, balance, length, overlap</small></div>
  <div class="arrow">↓</div>
  <div class="branches">
    <div class="node added">Motif scan (PWM)<small>JASPAR motif, both strands</small></div>
    <div class="node">One-hot CNN<small>200 × 4 letters</small></div>
    <div class="node">HyenaDNA + CNN<small>200 × 256 embeddings</small></div>
  </div>
  <div class="arrow">↓</div>
  <div class="node">One predictions table<small>every method, same test sequences</small></div>
  <div class="arrow">↓</div>
  <div class="node added">AUROC with confidence intervals · error analysis</div>
</div>
<p class="legend-inline">Border colors:<span style="background:#4b2e83"></span>from the paper<span style="background:#b8860b"></span>what I added. Everything runs on a laptop CPU.</p>

## The shared network

The CNN is copied from the authors' repository (MIT license). Three convolution layers learn short patterns, the first of which behave like 64 learned motifs, followed by a dense layer and a single output: the probability that the protein is bound.

```python
def chip_cnn(input_shape, output_shape=1):
    """input_shape is (length, channels): (200, 4) for one-hot, (L, 256) for HyenaDNA."""
    inputs = keras.Input(shape=input_shape)
    nn = keras.layers.Conv1D(filters=64, kernel_size=7, padding="same")(inputs)
    ...  # BatchNorm, ReLU, MaxPool, Dropout; then 96 and 128 filters
    nn = keras.layers.Dense(256)(keras.layers.Flatten()(nn))
    outputs = keras.layers.Activation("sigmoid")(keras.layers.Dense(output_shape)(nn))
    return keras.Model(inputs=inputs, outputs=outputs)
```

<div class="callout"><strong>A reproduction detail.</strong> The authors' code builds an extra BatchNorm and 1×1 convolution branch for embedding inputs, but its first convolution reads the raw input instead of that branch, so the branch never reaches the output. I left it out; the resulting network is identical to the one they trained. A test in the repository checks that my model matches theirs.</div>

## Two ways to feed it DNA

<div class="artifact">
  <figure>
    <img src="{{ img }}hf-dna-models.png" alt="Hugging Face model search results for DNABERT-2 and related pretrained DNA models.">
    <figcaption>Week 2: surveying pretrained DNA models on Hugging Face.</figcaption>
  </figure>
  <div>
    <h3>One-hot letters vs. pretrained embeddings</h3>
    <p><strong>One-hot CNN:</strong> each letter becomes four switches (A = 1000, C = 0100, and so on), so the network starts from the raw sequence and random weights.</p>
    <p><strong>HyenaDNA + CNN:</strong> each sequence first passes through HyenaDNA-tiny, a language model pretrained on the whole human genome, which turns every position into 256 numbers. The same CNN trains on those.</p>
    <p>In week 2 I was looking at DNABERT-2. Tang et al. evaluate several models; I chose HyenaDNA-tiny because it processes single letters and is small enough to embed 87,262 sequences on a laptop.</p>
  </div>
</div>

## Training

Training follows the authors' settings exactly: Adam (learning rate 0.001), binary cross-entropy, batch size 256, and early stopping on validation loss. Each model trains five times with different random seeds, so results are reported as a mean with its spread rather than one lucky run. That came to 60 training runs and about 24 hours of computing.

<div class="callout"><strong>Infrastructure lesson.</strong> Full CTCF embeddings take about 9 GB even in half precision, more than fits comfortably in memory, so the training script streams them from disk in chunks. Long runs also died when my terminal session closed; starting them as separate background processes fixed it.</div>
