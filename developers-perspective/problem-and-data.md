---
title: The Problem and the Data
permalink: /developers-perspective/problem-and-data/
---

{% assign img = '/assets/img/' | relative_url %}

# The Problem and the Data

<p class="theme-intro">Transcription factors are proteins that switch genes on and off by binding to short DNA "words" called motifs. The question behind this project is whether a computer can predict where a transcription factor actually binds, and in particular, whether having the right word in the sequence is enough. Everything else depends on getting the data right, so this theme covers what the data is, where it comes from, and how I checked it before training anything.</p>

## Choosing a paper instead of a dataset

<div class="artifact">
  <figure>
    <img src="{{ img }}paper-first-page.png" alt="First page of Tang et al. 2025, Genome Biology: Evaluating the representational power of pre-trained DNA language models for regulatory genomics.">
    <figcaption>Tang et al. (2025), Genome Biology. Open access, CC BY-NC-ND 4.0.</figcaption>
  </figure>
  <div>
    <span class="when">Week 3</span>
    <h3>Anchoring the project on Tang et al. (2025)</h3>
    <p>My original design was an interactive dashboard, and it left too many decisions open at once: which dataset, which model, and how to build negative examples. My expert's advice was to pick one published paper and mimic it as closely as possible. I compared three candidates (Tang et al., DART-Eval, and DNABERT) and chose Tang et al. because its Task 2 is a CTCF binding task with public data and public code.</p>
    <p>Building on a paper settled almost every open question in one step, and it gave me a benchmark: if my numbers land near the published ones, my pipeline works.</p>
  </div>
</div>

## What one example looks like

<div class="artifact reverse">
  <figure>
    <img src="{{ img }}dataset-sizes.png" alt="Horizontal bar chart of dataset sizes for 10 transcription factors. CTCF has the most sequences at 87 thousand, followed by BACH1 at 48 thousand and Arid3 at 45 thousand; REST has the fewest at 13 thousand.">
    <figcaption>Sequences per transcription factor (train, validation, and test combined).</figcaption>
  </figure>
  <div>
    <h3>Ten datasets from one human cell type</h3>
    <p>Each example is a 200-letter DNA sequence from GM12878, a human B-cell line. The label says whether the protein was bound there:</p>
    <ul>
      <li><strong>Bound (positive):</strong> the sequence sits under a ChIP-seq peak, so the protein was physically found there.</li>
      <li><strong>Not bound (negative):</strong> the sequence is open, accessible DNA (a DNase I hypersensitive site) with no ChIP-seq peak for that protein.</li>
    </ul>
    <p>Every dataset is exactly half bound and half not bound. The negatives are open DNA, not random DNA, so both groups look like places where a protein <em>could</em> bind: both are accessible to proteins, and many negatives contain motif-like words. A method can’t just separate active DNA from background; it has to tell which open regions this particular protein actually uses.</p>
  </div>
</div>

<div class="table-wrap">
<table>
  <thead><tr><th>CTCF split</th><th class="r">Sequences</th><th class="r">Bound</th><th>Used for</th></tr></thead>
  <tbody>
    <tr><td>Train</td><td class="r">61,083</td><td class="r">50.0%</td><td>Learning model weights</td></tr>
    <tr><td>Validation</td><td class="r">8,726</td><td class="r">50.2%</td><td>Early stopping and the PWM cutoff</td></tr>
    <tr><td>Test</td><td class="r">17,453</td><td class="r">49.9%</td><td>Every reported number</td></tr>
  </tbody>
</table>
</div>

## Validating before trusting

<div class="artifact">
  <figure>
    <img src="{{ img }}validate-code.png" alt="Python function validate that opens the HDF5 file, prints split shapes and the share of positives, checks sequence lengths and ambiguous bases, and counts test sequences that also appear in training.">
    <figcaption>The validation step of my data script.</figcaption>
  </figure>
  <div>
    <span class="when">Week 3</span>
    <h3>Testing the checks on fake data first</h3>
    <p>The paper's full Zenodo archive is about 38.5 GB, so my download script pulls out only the files I need. Before running it on real data, I built a small synthetic file in the authors' exact format and confirmed that every check fires: split sizes, label balance, sequence length, ambiguous bases, and overlap between training and test.</p>
    <figure>
      <img src="{{ img }}validate-synthetic.png" alt="Terminal output of the validation script on synthetic data: split shapes, positive shares, sequence length 200, one ambiguous base, and zero test sequences in train or validation.">
    </figure>
  </div>
</div>

<div class="callout"><strong>What validation found.</strong> CTCF's splits are clean: no sequence appears in both training and test, including reverse complements. Five of the other nine datasets contain a few duplicate sequences across the authors' splits, at most 0.51% of a test set (GABPA), all of them bound. I kept the published splits so my results stay comparable to the paper and documented the duplicates in the repository.</div>

<div class="callout"><strong>Infrastructure lesson.</strong> The Zenodo download kept dropping, and one corrupted file taught me to verify a checksum before using any downloaded data. The final script resumes interrupted downloads and checks every file.</div>
