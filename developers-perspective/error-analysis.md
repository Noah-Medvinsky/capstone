---
title: Error Analysis
permalink: /developers-perspective/error-analysis/
---

{% assign img = '/assets/img/' | relative_url %}

# Error Analysis

<p class="theme-intro">AUROC says which method is better, but not why. The error analysis looks at individual test sequences: where the motif scan and the deep model disagree, and what those sequences have in common. This is where the project's title comes from.</p>

## Four groups of sequences

Each CTCF test sequence gets a yes/no call from the PWM (its validation-set cutoff) and from HyenaDNA (probability of at least 0.5, averaged over five runs), which sorts the 17,453 sequences into four groups:

<div class="table-wrap">
<table>
  <thead><tr><th>Group</th><th class="r">Sequences</th><th>What they look like</th></tr></thead>
  <tbody>
    <tr><td>Both correct</td><td class="r">14,656</td><td>The easy cases</td></tr>
    <tr><td>Only the PWM wrong</td><td class="r">1,764</td><td>1,072 unbound sequences that contain a strong motif; 692 bound sequences with a weak one</td></tr>
    <tr><td>Only HyenaDNA wrong</td><td class="r">564</td><td>Mostly bound sequences it scores too low (394)</td></tr>
    <tr><td>Both wrong</td><td class="r">469</td><td>Hard for any method</td></tr>
  </tbody>
</table>
</div>

## The figure, two ways

<div class="pair">
  <figure>
    <img src="{{ img }}error-scatter.png" alt="Scatter plot of 17,453 CTCF test sequences, PWM motif score on the x-axis and HyenaDNA probability on the y-axis, with dashed lines at each method's cutoff. Many unbound sequences sit in the lower right: high motif score, low HyenaDNA probability.">
    <figcaption>Week 5: every sequence, by PWM score and HyenaDNA probability.</figcaption>
  </figure>
  <figure>
    <img src="{{ img }}error-bars.png" alt="Horizontal bar chart of mistakes only one method makes. PWM: 1,764, of which 1,072 are unbound sequences called bound. HyenaDNA: 564, of which 170 are unbound sequences called bound.">
    <figcaption>Week 6 onward: only the mistakes that matter.</figcaption>
  </figure>
</div>

My first version was a scatter plot of all 17,453 sequences. It is accurate, and the cluster in the lower right (strong motif, but HyenaDNA says no) is the whole story, but it takes a minute of explaining before anyone sees it. Rebuilding it as a bar chart of the mistakes only one method makes tells the same story at a glance: 1,764 against 564, about three times fewer. Feedback at stand-up 3 confirmed that bar charts were the easiest to read, so the poster uses this version.

## Same motif, different answer

<div class="artifact">
  <figure>
    <img src="{{ img }}standup3-errors.png" alt="Stand-up 3 slide on the CTCF error analysis: the bar chart of single-method errors, notes on what it shows, and a callout reading 3 times fewer errors unique to HyenaDNA.">
    <figcaption>Stand-up 3 slide on the error analysis.</figcaption>
  </figure>
  <div>
    <h3>The motif alone isn't enough</h3>
    <p>All 1,072 of the PWM's false alarms contain a motif hit. Two real test sequences show the problem side by side: both contain the core CTCF word <code>AGGTGGC</code> and score almost the same on the PWM (16.0 and 15.6), but only one is bound. HyenaDNA gives them probabilities of 1.00 and 0.03.</p>
    <pre>Bound      TCCAGT<b>AGGTGGC</b>AA   PWM 16.0   HyenaDNA 1.00
Not bound  CCCACA<b>AGGTGGC</b>AG   PWM 15.6   HyenaDNA 0.03</pre>
    <p>The models use the surrounding sequence to reject motifs that the protein ignores in the cell.</p>
  </div>
</div>

## BACH1: when there is no useful motif

On BACH1, the PWM's best cutoff calls almost everything bound, so it can't be meaningfully split into groups the same way. The deep models' errors tell a different story: the bound sequences HyenaDNA misses have a GC content of 0.455, compared with 0.68 for the bound sequences it gets right. Together with the logistic-regression tie, this suggests that for BACH1 the models rely on overall G and C content rather than on a specific motif.

<div class="callout"><strong>Takeaway.</strong> For a protein with a strong motif, a PWM finds the motif but can't tell which copies the protein actually uses. For a protein without a useful motif, the PWM has nothing to find. In both cases, a model that reads the whole sequence does better.</div>
