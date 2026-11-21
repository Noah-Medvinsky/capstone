---
title: User’s Perspective
permalink: /users-perspective/
---

{% assign img = '/assets/img/' | relative_url %}

# User’s Perspective

<p class="lead">You want to know where a protein binds in the genome, and whether a large pretrained AI model is worth the extra cost compared with the tools biologists have used for decades. This project gives you a side-by-side answer you can check for yourself.</p>

## What it is

As a bioinformatics researcher or student, you get a reproducible, side-by-side test of three ways to predict where transcription factors bind to DNA:

- a **motif scan (PWM)**, the classical method that checks whether a sequence spells the protein's known binding "word"
- a **one-hot CNN**, a small neural network that learns patterns directly from the DNA letters
- **HyenaDNA + CNN**, the same network fed by a large DNA language model pretrained on the whole human genome

The experiment rebuilds the binding-site task from Tang et al. (2025, *Genome Biology*) using the authors' public ChIP-seq data for 10 transcription factors in human GM12878 cells, and matches their published results within 0.005. On top of that reproduction, it adds the motif scan, which the original study never compared against.

## Why you would use it

<div class="artifact">
  <figure>
    <img src="{{ img }}results-two-methods.png" alt="Bar chart of test AUROC for CTCF and BACH1. CTCF: PWM 0.94, one-hot CNN 0.99. BACH1: PWM 0.42, below the coin-flip line, and one-hot CNN 0.81.">
  </figure>
  <div>
    <p>DNA language models are expensive to run, and the motif scan is free, fast, and easy to explain. Before you add a large model to your own pipeline, you need to know when it actually helps.</p>
    <p>This project shows you where the line falls. For a protein with a strong, specific motif like CTCF, the motif scan comes close. For a protein with a weak or shared motif like BACH1, it does worse than a coin flip. And in both cases, the pretrained language model doesn't beat a small CNN trained from scratch.</p>
  </div>
</div>

## What you get

- **Results for 10 transcription factors**, all scored on the same held-out test sequences with the same metric
- **Confidence intervals** for the key comparisons, so you can tell which differences are real
- **An error analysis** showing which sequences each method gets wrong and why, including the motif matches the protein ignores
- **A reproduction check** against the published values, so you can trust the pipeline
- **A public repository** with setup instructions, pinned package versions, and 59 automated tests, so you can rerun every result on a laptop without a GPU
- **A research poster** that walks you through the question, the methods, and the findings

<p><a href="{{ site.repo_url }}">View the project code on GitHub →</a></p>
