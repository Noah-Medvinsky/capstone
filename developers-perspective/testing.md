---
title: Testing and Reproducibility
permalink: /developers-perspective/testing/
---

{% assign img = '/assets/img/' | relative_url %}

# Testing and Reproducibility

<p class="theme-intro">In an experiment, a bug doesn't crash anything: it just produces a wrong number that looks fine. So the testing plan in my design specification focused on one question: can each result be trusted? That means the data is what it claims to be, each method computes what it claims to, nothing leaks from the test set into training, and someone else can rerun everything and get the same answers.</p>

## What the tests check

<div class="artifact">
  <figure>
    <img src="{{ img }}tests-week4.png" alt="Terminal output of pytest in week 4: test_data.py 21 passed, test_hyena.py 6 passed, test_metrics.py 5 passed, test_models.py 3 passed, test_pwm.py 20 passed; 55 passed in 268.79 seconds.">
    <figcaption>Week 4: 55 tests. Four comparison tests were added in week 5.</figcaption>
  </figure>
  <div>
    <span class="when">Week 4 → Week 5</span>
    <h3>59 tests, all passing</h3>
    <p>The suite grew alongside the code: each new part of the pipeline arrived with tests for it. The current run passes all 59 in about four minutes.</p>
  </div>
</div>

<div class="table-wrap">
<table>
  <thead><tr><th>Test file</th><th class="r">Tests</th><th>What it protects against</th></tr></thead>
  <tbody>
    <tr><td><code>test_data.py</code></td><td class="r">21</td><td>Wrong counts, unbalanced labels, sequences that aren't 200 letters of A/C/G/T, and leakage between training and test, including reverse complements, for all 10 proteins</td></tr>
    <tr><td><code>test_pwm.py</code></td><td class="r">20</td><td>A scorer that misses a planted motif, scores the two strands differently, or silently accepts bad input</td></tr>
    <tr><td><code>test_hyena.py</code></td><td class="r">6</td><td>Embeddings with the wrong shape, or that change between runs or between batched and single-sequence extraction</td></tr>
    <tr><td><code>test_metrics.py</code></td><td class="r">5</td><td>Metric code that disagrees with small hand-calculated examples</td></tr>
    <tr><td><code>test_compare.py</code></td><td class="r">4</td><td>A bootstrap that doesn't pair methods on the same resamples or mishandles multiple runs</td></tr>
    <tr><td><code>test_models.py</code></td><td class="r">3</td><td>A CNN that differs from the authors' network</td></tr>
  </tbody>
</table>
</div>

## Leakage: the test that matters most

If a test sequence also appears in training, the model can memorize it, and every result looks better than it is. DNA adds a twist: a sequence and its reverse complement are the same piece of DNA read from the other strand, so both have to be checked.

```python
def test_no_reverse_complement_overlap_with_test(data):
    """A training sequence's reverse complement in the test set would also leak."""
    test = set(data["test"][0])
    train_rc = {reverse_complement(s) for s in data["train"][0]}
    assert not train_rc & test
```

For CTCF, both checks pass with zero overlap. For five other proteins, the authors' own splits contain a handful of duplicates (at most 0.51% of a test set); the test enforces a cap so anything larger would fail, and the repository documents the exact counts.

## Invalid input fails loudly

The scorer refuses input it can't handle instead of returning a plausible-looking number. An unknown base (an N in the sequence) raises an error rather than being scored as if it were missing:

```python
def test_unknown_base_raises(ctcf):
    x = onehot(random_seqs(1, seed=5))
    x[0, :, 50] = 0  # an N: no base set at this position
    with pytest.raises(ValueError):
        window_scores(x, ctcf[1])
```

## Reproducibility

- **Pinned environment:** every package version is fixed in `requirements.txt`, including the CPU build of PyTorch.
- **Fixed random seeds:** each training run records its seed, so any single run can be repeated.
- **Every prediction saved:** each method writes one prediction per test sequence, so the confidence intervals and error analysis can be recomputed without retraining.
- **No GPU required:** the full pipeline, including HyenaDNA, runs on a laptop CPU.
- **Step-by-step README:** the repository walks through downloading the data, running each method, and regenerating every table and figure.
