---
title: The Deep Learning Model
permalink: /developers-perspective/models/
---

{% assign img = '/assets/img/' | relative_url %}

# The Deep Learning Model

<p class="theme-intro">The deep learning side of the comparison is the one-hot CNN from Tang et al.: a small convolutional neural network that reads the DNA letters directly. I used the authors' exact network and training settings, so any difference from the motif scan comes from the method itself, not from a weaker or stronger version of it.</p>

## The pipeline

<div class="flow" role="img" aria-label="Pipeline: the ChIP-seq dataset is validated, then two methods run on a laptop: the PWM motif scan and the one-hot CNN. Both write to one predictions table, which feeds AUROC with bootstrap confidence intervals and the error analysis.">
  <div class="node">ChIP-seq data, 10 proteins<small>validated: sizes, balance, length, overlap</small></div>
  <div class="arrow">↓</div>
  <div class="branches">
    <div class="node added">Motif scan (PWM)<small>JASPAR motif, both strands</small></div>
    <div class="node">One-hot CNN<small>200 × 4 letters</small></div>
  </div>
  <div class="arrow">↓</div>
  <div class="node">One predictions table<small>both methods, same test sequences</small></div>
  <div class="arrow">↓</div>
  <div class="node added">AUROC with confidence intervals · error analysis</div>
</div>
<p class="legend-inline">Border colors:<span style="background:#4b2e83"></span>from the paper<span style="background:#b8860b"></span>what I added. Everything runs on a laptop CPU.</p>

Both methods write their scores to one predictions table that feeds a single evaluation step. That idea was in my first design, and it is why the two methods are always compared on the identical test sequences.

## Reading DNA as one-hot letters

Each letter becomes four switches: A = 1000, C = 0100, G = 0010, and T = 0001. A 200-letter sequence becomes a 200 × 4 grid of zeros and ones, and the network starts from that raw sequence with random weights. Nothing about motifs is built in; the network has to learn them from the training data.

## The network

The CNN is copied from the authors' repository (MIT license). Three convolution layers learn short patterns, the first of which behave like 64 learned motifs, followed by a dense layer and a single output: the probability that the protein binds.

```python
def chip_cnn(input_shape=(200, 4), output_shape=1):
    inputs = keras.Input(shape=input_shape)
    nn = keras.layers.Conv1D(filters=64, kernel_size=7, padding="same")(inputs)
    ...  # BatchNorm, ReLU, MaxPool, Dropout; then 96 and 128 filters
    nn = keras.layers.Dense(256)(keras.layers.Flatten()(nn))
    outputs = keras.layers.Activation("sigmoid")(keras.layers.Dense(output_shape)(nn))
    return keras.Model(inputs=inputs, outputs=outputs)
```

<div class="callout"><strong>A reproduction detail.</strong> A test in the repository checks that my model matches the authors', so the comparison uses the network they published.</div>

## Training

Training follows the authors' settings exactly: Adam (learning rate 0.001), binary cross-entropy, batch size 256, and early stopping on validation loss. The CNN trains five times per protein with different random seeds, so results are reported as a mean with its spread rather than one lucky run. Across 10 proteins that came to 50 training runs and about 5 hours of training on my laptop CPU; a typical run took about 5 minutes. (Two runs recorded much longer times because the laptop went to sleep mid-run, so I report the real training time, not the raw total.)

<div class="callout"><strong>Infrastructure lesson.</strong> Long runs died when my terminal session closed. Starting them as separate background processes, with each run saving its own results file, fixed it and meant a crash never cost more than one run.</div>
