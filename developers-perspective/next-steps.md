---
title: Next Steps
permalink: /developers-perspective/next-steps/
---

{% assign img = '/assets/img/' | relative_url %}

# Next Steps

<p class="theme-intro">The project answered its question: a motif scan finds the motif, but finding the motif isn't enough to predict binding, and a large pretrained DNA language model doesn't beat a small CNN trained from scratch. This last theme summarizes the conclusions, states the limitations honestly, and lays out the improvements those limitations point to.</p>

## Conclusions

- **Reproduction:** every result I re-ran falls within 0.005 of Tang et al. (2025), so the comparisons rest on a verified pipeline.
- **PWM vs. deep models:** the one-hot CNN beats the PWM on all 10 proteins. The gap is small for proteins with strong, specific motifs (CTCF, ATF2) and large for proteins with weak or shared motifs, where the PWM can fall below random guessing (BACH1).
- **Why the PWM fails:** on CTCF, most of its errors are unbound sequences that contain a strong motif. The deep models reject them using the surrounding sequence.
- **Pretraining:** HyenaDNA never beats the plain one-hot CNN, on either protein, and the difference is statistically real.

## Limitations

- **HyenaDNA ran on 2 of the 10 proteins** (CTCF and BACH1). The one-hot CNN and PWM cover all 10.
- **One cell type.** All data comes from GM12878; binding differs between cell types.
- **One small language model.** HyenaDNA-tiny is the smallest version, used without fine-tuning. Larger models, or fine-tuning, might do better.
- **Fixed 200-letter windows.** Binding can depend on DNA farther away than 100 letters on either side.

## Future improvements

<div class="artifact">
  <figure>
    <img src="{{ img }}poster-draft3.png" alt="Draft 3 of my research poster: title Finding the Motif Isn't Enough, with sections for the paper, the story of motifs, results, my path, how it works, the dataset, why the scan fails, limitations, future improvements, and tools.">
    <figcaption>Poster draft 3 for the CSS Colloquium.</figcaption>
  </figure>
  <div>
    <h3>What the limitations point to</h3>
    <ul>
      <li><strong>Run HyenaDNA on the other eight proteins</strong>, which needs only compute time; the pipeline already supports every protein.</li>
      <li><strong>Test larger DNA language models</strong> such as DNABERT-2 or the bigger HyenaDNA versions, and try fine-tuning.</li>
      <li><strong>Combine the PWM with a CNN.</strong> A quick exploratory check suggests the motif score adds the most when training data is scarce: about +0.02 AUROC for REST and +0.014 for GABPA, the smallest datasets, and almost nothing for CTCF. Doing this properly means fitting the combination on validation predictions.</li>
      <li><strong>Add a dinucleotide-frequency control</strong> to test directly whether BACH1's signal is overall composition.</li>
      <li><strong>Extend to other cell types</strong> to see whether the same pattern holds.</li>
    </ul>
  </div>
</div>

## After the quarter

The code, results, and figures stay public in the [project repository]({{ site.repo_url }}), so anyone can rerun the experiment from the setup instructions. I plan to use the project as a portfolio piece for bioinformatics graduate programs, and running HyenaDNA on the remaining proteins is the first extension I would make.
