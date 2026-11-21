---
title: Reproducing the Paper
permalink: /developers-perspective/reproduction/
---

{% assign img = '/assets/img/' | relative_url %}

# Reproducing the Paper

<p class="theme-intro">Before comparing anything, I had to show that my pipeline gives the same answers as the published one. If my CNN scored 0.95 where the authors reported 0.988, any comparison with the PWM could be explained by a bug. My design specification set the bar at 0.01 of the published value for CTCF; every result I re-ran landed within 0.005.</p>

## Getting the authors' code to run

The authors used TensorFlow 2.12 and Keras 2 on Python 3.9, which does not install on current Python. Rather than downgrade my whole environment, I installed current TensorFlow with `tf_keras`, a package that keeps the Keras 2 API and behavior. HyenaDNA runs in PyTorch, installed from the CPU-only index because there is no GPU. Every package version is pinned in the repository so the environment can be rebuilt exactly.

## The first match

<div class="artifact">
  <figure>
    <img src="{{ img }}reproduction-ctcf.png" alt="Chart of five training runs of the one-hot CNN on CTCF. Test AUROC ranges from 0.9875 to 0.9891; the mean of 0.9886 sits just above the published value of 0.988, shown as a dashed line.">
  </figure>
  <div>
    <span class="when">Week 4</span>
    <h3>One-hot CNN on CTCF: 0.9886 vs. 0.988</h3>
    <p>Five training runs with different random seeds, all within a narrow band. The mean lands 0.0006 above the paper's Figure 3. This was the moment the project became trustworthy: the data, the network, and the training settings all match the authors'.</p>
  </div>
</div>

## Every result I re-ran

<div class="table-wrap">
<table>
  <thead><tr><th>Result (test AUROC)</th><th class="r">Mine</th><th class="r">Paper (Fig. 3)</th></tr></thead>
  <tbody>
    <tr><td>CTCF, one-hot CNN (5 runs)</td><td class="r">0.9886 ± 0.0007</td><td class="r">0.988</td></tr>
    <tr><td>CTCF, HyenaDNA CNN (5 runs)</td><td class="r">0.9808 ± 0.0017</td><td class="r">0.981</td></tr>
    <tr><td>BACH1, HyenaDNA CNN (5 runs)</td><td class="r">0.795 ± 0.012</td><td class="r">≈ 0.80</td></tr>
    <tr><td>9 other proteins, one-hot CNN</td><td class="r">0.78–0.99</td><td class="r">match</td></tr>
  </tbody>
</table>
</div>

<div class="artifact reverse">
  <figure>
    <img src="{{ img }}standup3-reproduction.png" alt="Stand-up 3 slide titled Finished reproducing the paper: a table of my results next to the published Figure 3 values, a list of what changed since stand-up 2, and a callout reading 60 training runs.">
    <figcaption>Stand-up 3 slide summarizing the reproduction.</figcaption>
  </figure>
  <div>
    <span class="when">Week 6</span>
    <h3>Which AUROC to report</h3>
    <p>The authors measure AUROC with Keras's built-in metric, which estimates the curve from 200 thresholds. scikit-learn computes it exactly. For HyenaDNA on CTCF, the two give 0.9808 and 0.9839.</p>
    <p>I report both and use each for one job: the Keras number when comparing with the paper, so the methods match, and the exact number when comparing my methods with each other. Catching that difference early saved me from a confusing "my HyenaDNA beats the paper" claim that was really a measurement artifact.</p>
  </div>
</div>

<div class="callout"><strong>Planned vs. actual.</strong> My schedule put the HyenaDNA results in week 5 on a Colab GPU. Testing HyenaDNA-tiny on my laptop first showed it was fast enough on CPU, so the whole reproduction ran locally and finished ahead of schedule.</div>
