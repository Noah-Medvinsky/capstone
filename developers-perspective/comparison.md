---
title: Comparing the Methods
permalink: /developers-perspective/comparison/
---

{% assign img = '/assets/img/' | relative_url %}

# Comparing the Methods

<p class="theme-intro">With a trustworthy reproduction, the comparison itself becomes the result. Every method is scored on the identical held-out test sequences with the same metric, and the important differences come with confidence intervals so that a gap of 0.005 isn't mistaken for noise or waved away as one.</p>

## The metric: AUROC

AUROC measures how often a randomly chosen bound sequence gets a higher score than a randomly chosen unbound one. Because every dataset is half bound, guessing scores 0.5 and a perfect model scores 1.0. It suits this project because it compares methods that output very different kinds of scores (a log-odds motif score vs. a probability) without needing a cutoff.

## Ten proteins, two methods

<div class="artifact">
  <figure>
    <img src="{{ img }}pwm-vs-cnn.png" alt="Dot plot of test AUROC for 10 transcription factors, with the one-hot CNN above the PWM for every factor.">
  </figure>
  <div>
    <h3>The CNN wins 10 out of 10</h3>
    <div class="table-wrap">
    <table>
      <thead><tr><th>Protein</th><th class="r">PWM</th><th class="r">One-hot CNN</th></tr></thead>
      <tbody>
        <tr><td>ATF2</td><td class="r">0.968</td><td class="r">0.988</td></tr>
        <tr><td>CTCF</td><td class="r">0.943</td><td class="r">0.989</td></tr>
        <tr><td>REST</td><td class="r">0.777</td><td class="r">0.834</td></tr>
        <tr><td>SRF</td><td class="r">0.763</td><td class="r">0.853</td></tr>
        <tr><td>ELK1</td><td class="r">0.756</td><td class="r">0.849</td></tr>
        <tr><td>MAX</td><td class="r">0.658</td><td class="r">0.856</td></tr>
        <tr><td>ZNF24</td><td class="r">0.628</td><td class="r">0.777</td></tr>
        <tr><td>GABPA</td><td class="r">0.616</td><td class="r">0.808</td></tr>
        <tr><td>Arid3</td><td class="r">0.540</td><td class="r">0.789</td></tr>
        <tr><td>BACH1</td><td class="r">0.415</td><td class="r">0.808</td></tr>
      </tbody>
    </table>
    </div>
  </div>
</div>

<div class="pair">
  <figure>
    <img src="{{ img }}pwm-vs-cnn-week4.png" alt="Week 4 version of the PWM vs. CNN chart, with Arid3 and BACH1 CNN results still marked as training.">
    <figcaption>Week 4: two CNNs still training.</figcaption>
  </figure>
  <figure>
    <img src="{{ img }}results-two-methods.png" alt="Poster bar chart of test AUROC for CTCF and BACH1. CTCF: PWM 0.94, one-hot CNN 0.99. BACH1: PWM 0.42, below the coin-flip line at 0.5, and one-hot CNN 0.81.">
    <figcaption>Poster: the same result, cut down to its two clearest cases.</figcaption>
  </figure>
</div>

## Is the difference real? Bootstrap confidence intervals

<div class="artifact wide">
  <figure>
    <img src="{{ img }}ci-ctcf-bach1.png" alt="Two panels of test AUROC with 95% confidence intervals. CTCF: one-hot CNN 0.989, HyenaDNA CNN 0.984, PWM 0.943, HyenaDNA logistic regression 0.783. BACH1: one-hot CNN 0.808, HyenaDNA CNN 0.795, logistic regression 0.798, PWM 0.415.">
  </figure>
  <div>
    <span class="when">Week 5</span>
    <h3>Paired bootstrap on the test set</h3>
    <p>I resampled the test set 1,000 times and re-scored every method on each identical resample, which turns each difference into a 95% confidence interval. Pairing matters: because the methods are compared on the same resampled sequences, the intervals are much tighter than comparing two independent estimates.</p>
  </div>
</div>

<div class="table-wrap">
<table>
  <thead><tr><th>Difference in AUROC</th><th class="r">CTCF</th><th class="r">BACH1</th></tr></thead>
  <tbody>
    <tr><td>One-hot CNN − HyenaDNA CNN</td><td class="r">+0.005 (0.004 to 0.006)</td><td class="r">+0.012 (0.009 to 0.016)</td></tr>
    <tr><td>HyenaDNA CNN − PWM</td><td class="r">+0.041 (0.038 to 0.044)</td><td class="r">+0.380</td></tr>
    <tr><td>HyenaDNA logistic regression − HyenaDNA CNN</td><td class="r">−0.201</td><td class="r">+0.003 (−0.002 to 0.006): a tie</td></tr>
  </tbody>
</table>
</div>

<div class="callout"><strong>What it means.</strong> The pretrained HyenaDNA model never beats the plain one-hot CNN, and the gap is statistically real even when it is only 0.005. That matches the paper's main conclusion. The logistic-regression row is the interesting one: averaging the embeddings fails badly on CTCF, where the signal is a precise motif that averaging blurs, but ties the CNN on BACH1, where the signal turns out to be overall sequence composition.</div>
