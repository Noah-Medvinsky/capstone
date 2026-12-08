---
title: Error Analysis
permalink: /developers-perspective/error-analysis/
---

{% assign img = '/assets/img/' | relative_url %}

# Error Analysis

<p class="theme-intro">AUROC says which method is better, but not why. The error analysis looks at individual test sequences: where the motif scan and the deep model disagree, and what those sequences have in common. This is where the project's title comes from.</p>

## Four groups of sequences

Each CTCF test sequence gets a yes/no call from the PWM (its validation-set cutoff) and from the one-hot CNN (probability of at least 0.5, averaged over five runs), which sorts the 17,453 sequences into four groups:

<div class="table-wrap">
<table>
  <thead><tr><th>Group</th><th class="r">Sequences</th><th>What they look like</th></tr></thead>
  <tbody>
    <tr><td>Both correct</td><td class="r">14,843</td><td>The easy cases</td></tr>
    <tr><td>Only the PWM wrong</td><td class="r">1,773</td><td>1,073 non-binding sequences that contain a strong motif; 700 binding sequences with a weak one</td></tr>
    <tr><td>Only the CNN wrong</td><td class="r">377</td><td>Mostly binding sequences it scores too low (254)</td></tr>
    <tr><td>Both wrong</td><td class="r">460</td><td>Hard for any method</td></tr>
  </tbody>
</table>
</div>

## The figure, two ways

<div class="pair">
  <figure>
    <img src="{{ img }}error-scatter-cnn.png" alt="Scatter plot of 17,453 CTCF test sequences, PWM motif score on the x-axis and one-hot CNN probability on the y-axis, with dashed lines at each method's cutoff. Many non-binding sequences sit in the lower right: high motif score, low CNN probability.">
    <figcaption>Scatter version: every sequence, by PWM score and CNN probability.</figcaption>
  </figure>
  <figure>
    <img src="{{ img }}error-onehot.png" alt="Horizontal bar chart of mistakes only one method makes. PWM: 1,773, of which 1,073 are non-binding sequences called binding. One-hot CNN: 377, of which 123 are non-binding sequences called binding.">
    <figcaption>Poster version: only the mistakes that matter.</figcaption>
  </figure>
</div>

My first version was a scatter plot of all 17,453 sequences. It is accurate, and the cluster in the lower right (strong motif, but the CNN says no) is the whole story, but it takes a minute of explaining before anyone sees it. Rebuilding it as a bar chart of the mistakes only one method makes tells the same story at a glance: 1,773 against 377, almost five times fewer. Feedback at my week 6 stand-up meeting confirmed that bar charts were the easiest to read, so the poster uses this version.

## Same motif, different answer

All 1,073 of the PWM's false alarms contain a motif hit. Two real test sequences show the problem side by side: both contain the core CTCF word <code>AGGTGGC</code> and score almost the same on the PWM (16.0 and 15.6), but only one binds. The CNN gives them probabilities of 1.00 and 0.10.

<pre>Binding      TCCAGT<b>AGGTGGC</b>AA   PWM 16.0   CNN 1.00
Not binding  CCCACA<b>AGGTGGC</b>AG   PWM 15.6   CNN 0.10</pre>

The CNN uses the surrounding sequence to reject motifs that the protein ignores in the cell.

## BACH1: when there is no useful motif

On BACH1, the PWM's best cutoff calls almost everything binding, so it can't be meaningfully split into groups the same way. The CNN's errors tell a different story: the binding sequences it misses have a GC content of 0.456, compared with 0.687 for the binding sequences it gets right. This suggests that for BACH1 the CNN relies on overall G and C content rather than on a specific motif.

<div class="callout"><strong>Takeaway.</strong> For a protein with a strong motif, a PWM finds the motif but can't tell which copies the protein actually uses. For a protein without a useful motif, the PWM has nothing to find. In both cases, a model that reads the whole sequence does better.</div>
