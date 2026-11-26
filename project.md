---
title: Project Overview
permalink: /project/
description: A one-page walkthrough of my capstone. I reproduced a 2025 Genome Biology benchmark for predicting where proteins bind DNA, then tested it against the classic motif scan.
---

<span class="eyebrow">Capstone research · UW Bothell · Autumn 2026</span>

# Finding the Motif Isn’t Enough

<p class="lead">A one-page walkthrough of my capstone. I worked with a bioinformatics professor to reproduce a recent research paper on predicting where proteins bind to DNA. Then I added my own test: does deep learning actually beat the decades-old motif scan that biologists still use?</p>

<p>Noah Medvinsky · B.S. Applied Computing, Minor in Data Science<br>
Faculty expert: Prof. Wooyoung Kim (bioinformatics, UW Bothell)</p>

<div class="stats">
  <div class="stat"><b>1</b><span>paper reproduced</span></div>
  <div class="stat"><b>10</b><span>DNA-binding proteins tested</span></div>
  <div class="stat"><b>10 / 10</b><span>where deep learning beat the motif scan</span></div>
  <div class="stat"><b>59</b><span>automated tests</span></div>
</div>

## Why I did this

I picked a bioinformatics capstone because I wanted to learn how the computing and machine learning skills I’d built as a software engineer could answer questions in biology. Prof. Wooyoung Kim, who works on machine learning for bioinformatics, agreed to be my faculty expert. We chose a recent paper I could rebuild from scratch and then extend.

## The question, in plain words

DNA is written in four letters: A, C, G, and T. Proteins called **transcription factors** attach to short “words” in that code, called **motifs**, and switch nearby genes on or off. Knowing where they attach helps explain how cells control their genes.

For decades the standard way to predict binding has been a **motif scan** (a position weight matrix, or PWM): slide the protein’s known motif along the DNA and flag close matches. Newer methods use **deep learning** to read the raw letters and learn the patterns themselves. My example protein throughout is **CTCF**, which folds DNA into loops. This is the motif it looks for:

<figure>
  <img src="{{ '/assets/img/ctcf-motif-logo.png' | relative_url }}" alt="Sequence logo of the CTCF motif from JASPAR. Taller letters are more important positions in the binding word.">
  <figcaption>The CTCF motif (JASPAR MA0139.2). Taller letters matter more.</figcaption>
</figure>

But a motif is only a candidate site. Plenty of DNA contains the word without the protein ever binding there. **Can a model that reads the whole sequence tell the difference?**

## Step 1: Recreate the paper

I rebuilt the transcription-factor-binding task from Tang et al. (2025), *Genome Biology*, “Evaluating the representational power of pre-trained DNA language models for regulatory genomics.” I used the same ChIP-seq data from human B cells (GM12878): 87,262 CTCF sequences, half binding and half not, split into training, tuning, and test sets that never overlap.

I trained the paper’s one-hot CNN five times, plus a version built on the pretrained DNA language model HyenaDNA. Both landed on the published numbers.

<figure>
  <img src="{{ '/assets/img/reproduction-ctcf.png' | relative_url }}" alt="Five training runs of the one-hot CNN on the CTCF test set, all between 0.987 and 0.989 AUROC, with a mean of 0.9886 just above the published 0.988.">
  <figcaption>One-hot CNN on CTCF: my mean AUROC is 0.9886 vs. 0.988 published. HyenaDNA + CNN: 0.981 vs. 0.981.</figcaption>
</figure>

## Step 2: My addition, testing against the motif scan

The paper compares deep learning models with each other, but not with the motif scan most biologists actually use. So I added one. I scored every sequence against the protein’s known JASPAR motif and compared it with the one-hot CNN on **10 different proteins**, using bootstrap confidence intervals to check that the gaps were real.

<figure>
  <img src="{{ '/assets/img/pwm-vs-cnn.png' | relative_url }}" alt="Dot plot of test AUROC for 10 transcription factors. The one-hot CNN is higher than the PWM motif scan for every protein. The gap is small for ATF2 and CTCF and large for BACH1, where the motif scan is below random guessing.">
  <figcaption>The CNN wins on all 10. With a strong motif (CTCF, ATF2) the scan nearly keeps up; with a weak one (BACH1) it does worse than a coin flip.</figcaption>
</figure>

## Step 3: Asking why

To see *where* the motif scan fails, I compared the mistakes each method makes on the 17,453 CTCF test sequences.

<figure>
  <img src="{{ '/assets/img/error-onehot.png' | relative_url }}" alt="Bar chart of mistakes only one method makes on CTCF. The motif scan makes 1,773 mistakes the CNN does not, 1,073 of them false alarms. The one-hot CNN makes 377 mistakes the scan does not.">
  <figcaption>The motif scan makes 1,773 mistakes the CNN avoids. The CNN makes 377 the scan avoids.</figcaption>
</figure>

<div class="callout"><strong>The key finding:</strong> all 1,073 of the motif scan’s false alarms contain a strong CTCF motif, yet CTCF doesn’t bind there. Finding the motif isn’t enough; the surrounding sequence matters, and the CNN learns to use it.</div>

## Limitations and next steps

- **One cell type.** All the data comes from human B cells. Next: test more cell types.
- **Short windows.** Each sequence is 200 letters. Next: try longer context, where DNA language models should help most.
- **One motif per protein.** The scan uses a single JASPAR motif. Next: combine the motif scan with the CNN, which helped most on the smaller datasets in an early test.

## Tools

Python · TensorFlow / Keras · PyTorch · Hugging Face · scikit-learn · NumPy · pandas · Jupyter · pytest · GitHub

## Go deeper

- **[Project code on GitHub]({{ site.repo_url }})**: the full, reproducible pipeline with tests.
- **[Developer’s Perspective]({{ '/developers-perspective/' | relative_url }})**: the detailed, step-by-step write-up.
- **[Annotated Bibliography]({{ '/annotated-bibliography/' | relative_url }})**: the papers and tools behind the project.

<p class="status-note">Reference: Tang, Z., Somia, N., Yu, Y., &amp; Koo, P. K. (2025). Evaluating the representational power of pre-trained DNA language models for regulatory genomics. <em>Genome Biology, 26</em>, 203. <a href="https://doi.org/10.1186/s13059-025-03674-8">https://doi.org/10.1186/s13059-025-03674-8</a></p>
