---
title: Reproducing the Paper
permalink: /developers-perspective/reproduction/
---

{% assign img = '/assets/img/' | relative_url %}

# Reproducing the Paper

<p class="theme-intro">Before comparing anything, I had to show that my pipeline gives the same answers as the published one. If my CNN scored 0.95 where the authors reported 0.988, any comparison with the PWM could be explained by a bug. My design specification set the bar at 0.01 of the published value for CTCF; every result I re-ran landed within 0.005.</p>

## Getting the authors' code to run

The authors used TensorFlow 2.12 and Keras 2 on Python 3.9, which does not install on current Python. Rather than downgrade my whole environment, I installed current TensorFlow with `tf_keras`, a package that keeps the Keras 2 API and behavior. Every package version is pinned in the repository so the environment can be rebuilt exactly.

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
    <tr><td>9 other proteins, one-hot CNN</td><td class="r">0.78–0.99</td><td class="r">match</td></tr>
  </tbody>
</table>
</div>

<span class="when">Week 6</span>
### Which AUROC to report

The authors measured AUROC with Keras's built-in metric, which estimates the curve from 200 thresholds. scikit-learn computes it exactly. For the one-hot CNN on CTCF, the two give 0.9886 and 0.9890.

I report both and use each for one job: the Keras number when comparing with the paper, so the methods match, and the exact number when comparing the CNN with the motif scan. Catching that difference early saved me from claiming my model beat the paper when the gap was really a measurement artifact.

<div class="callout"><strong>Planned vs. actual.</strong> My schedule put training on a Google Colab GPU. A quick test on my laptop showed the CPU was fast enough, so the whole reproduction ran locally and finished ahead of schedule.</div>
