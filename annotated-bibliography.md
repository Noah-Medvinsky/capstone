---
title: Annotated Bibliography
permalink: /annotated-bibliography/
---

# Annotated Bibliography

<p class="lead">The resources I learned from during the capstone, grouped by theme. Each theme has a short annotation describing how I used its sources, followed by the sources in alphabetical order (APA 7).</p>

## Convolutional Neural Networks for Genomics

<p class="annotation">I had trained neural networks before, but never on DNA. These sources showed me why convolutional networks suit sequence data: their first-layer filters act like learned motifs, which is exactly what makes the comparison with a PWM meaningful. Majdandzic et al. is also where the ChIP-seq datasets I used were first assembled, so reading it told me how the positives and negatives were built.</p>

<ul class="bib">
  <li>Alipanahi, B., Delong, A., Weirauch, M. T., &amp; Frey, B. J. (2015). Predicting the sequence specificities of DNA- and RNA-binding proteins by deep learning. <em>Nature Biotechnology, 33</em>(8), 831–838. https://doi.org/10.1038/nbt.3300</li>
  <li>Koo, P. K., &amp; Ploenzke, M. (2020). Deep learning for inferring transcription factor binding sites. <em>Current Opinion in Systems Biology, 19</em>, 16–23. https://doi.org/10.1016/j.coisb.2020.04.001</li>
  <li>Majdandzic, A., Rajesh, C., &amp; Koo, P. K. (2023). Correcting gradient-based interpretations of deep neural networks for genomics. <em>Genome Biology, 24</em>, 109. https://doi.org/10.1186/s13059-023-02956-3</li>
</ul>

## DNA Language Models

<p class="annotation">This cluster is where the project started. In week 2 I surveyed pretrained DNA models (DNABERT, DNABERT-2, and the models on Hugging Face) and compared candidate papers before choosing Tang et al. (2025) as the study to reproduce. The HyenaDNA paper and model card told me how the model reads single letters and how large its embeddings are, which is what made it possible to run on a laptop.</p>

<ul class="bib">
  <li>Ji, Y., Zhou, Z., Liu, H., &amp; Davuluri, R. V. (2021). DNABERT: Pre-trained bidirectional encoder representations from transformers model for DNA-language in genome. <em>Bioinformatics, 37</em>(15), 2112–2120. https://doi.org/10.1093/bioinformatics/btab083</li>
  <li>LongSafari. (2023). <em>hyenadna-tiny-1k-seqlen-d256</em> [Pretrained model]. Hugging Face. https://huggingface.co/LongSafari/hyenadna-tiny-1k-seqlen-d256</li>
  <li>Nguyen, E., Poli, M., Faizi, M., Thomas, A., Birch-Sykes, C., Wornow, M., Patel, A., Rabideau, C., Massaroli, S., Bengio, Y., Ermon, S., Baccus, S. A., &amp; Ré, C. (2023). HyenaDNA: Long-range genomic sequence modeling at single nucleotide resolution. <em>Advances in Neural Information Processing Systems, 36</em>.</li>
  <li>Patel, A., Singhal, A., Wang, A., Pampari, A., Kasowski, M., &amp; Kundaje, A. (2024). DART-Eval: A comprehensive DNA language model evaluation benchmark on regulatory DNA. <em>Advances in Neural Information Processing Systems, 37</em>.</li>
  <li>Tang, Z., Somia, N., Yu, Y., &amp; Koo, P. K. (2025). Evaluating the representational power of pre-trained DNA language models for regulatory genomics. <em>Genome Biology, 26</em>, 203. https://doi.org/10.1186/s13059-025-03674-8</li>
  <li>Zhou, Z., Ji, Y., Li, W., Dutta, P., Davuluri, R., &amp; Liu, H. (2024). DNABERT-2: Efficient foundation model and benchmark for multi-species genome. <em>International Conference on Learning Representations</em>.</li>
</ul>

## Model Evaluation and Statistics

<p class="annotation">My design specification promised confidence intervals "so that small differences are not over-interpreted," and I had to learn how to deliver that. These sources explain what AUROC actually measures, when precision-recall curves are more informative, and how bootstrap resampling turns a single test set into an interval. They are the reason my one-hot vs. HyenaDNA gap of 0.005 counts as a real result rather than noise.</p>

<ul class="bib">
  <li>Efron, B., &amp; Tibshirani, R. J. (1993). <em>An introduction to the bootstrap</em>. Chapman &amp; Hall.</li>
  <li>Fawcett, T. (2006). An introduction to ROC analysis. <em>Pattern Recognition Letters, 27</em>(8), 861–874. https://doi.org/10.1016/j.patrec.2005.10.010</li>
  <li>Saito, T., &amp; Rehmsmeier, M. (2015). The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. <em>PLoS ONE, 10</em>(3), e0118432. https://doi.org/10.1371/journal.pone.0118432</li>
</ul>

## Software Tools and Libraries

<p class="annotation">Most of my learning by doing happened here. I already knew Python, pandas, and NumPy; I learned Biopython's motifs module to build the PWMs, Hugging Face Transformers and PyTorch to run HyenaDNA, and enough about TensorFlow versions to get the authors' Keras 2 code running on current Python with tf_keras. The authors' GitHub repository and Zenodo archive were the reference I checked my code against at every step.</p>

<ul class="bib">
  <li>Abadi, M., Barham, P., Chen, J., Chen, Z., Davis, A., Dean, J., Devin, M., Ghemawat, S., Irving, G., Isard, M., Kudlur, M., Levenberg, J., Monga, R., Moore, S., Murray, D. G., Steiner, B., Tucker, P., Vasudevan, V., Warden, P., … Zheng, X. (2016). TensorFlow: A system for large-scale machine learning. In <em>12th USENIX Symposium on Operating Systems Design and Implementation</em> (pp. 265–283).</li>
  <li>Cock, P. J. A., Antao, T., Chang, J. T., Chapman, B. A., Cox, C. J., Dalke, A., Friedberg, I., Hamelryck, T., Kauff, F., Wilczynski, B., &amp; de Hoon, M. J. L. (2009). Biopython: Freely available Python tools for computational molecular biology and bioinformatics. <em>Bioinformatics, 25</em>(11), 1422–1423. https://doi.org/10.1093/bioinformatics/btp163</li>
  <li>Paszke, A., Gross, S., Massa, F., Lerer, A., Bradbury, J., Chanan, G., Killeen, T., Lin, Z., Gimelshein, N., Antiga, L., Desmaison, A., Köpf, A., Yang, E., DeVito, Z., Raison, M., Tejani, A., Chilamkurthy, S., Steiner, B., Fang, L., … Chintala, S. (2019). PyTorch: An imperative style, high-performance deep learning library. <em>Advances in Neural Information Processing Systems, 32</em>.</li>
  <li>Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., &amp; Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. <em>Journal of Machine Learning Research, 12</em>, 2825–2830.</li>
  <li>Tang, Z., Somia, N., Yu, Y., &amp; Koo, P. K. (2023). <em>Data for: Evaluating the representational power of pre-trained DNA language models for regulatory genomics</em> [Data set]. Zenodo. https://doi.org/10.5281/zenodo.8279715</li>
  <li>Wolf, T., Debut, L., Sanh, V., Chaumond, J., Delangue, C., Moi, A., Cistac, P., Rault, T., Louf, R., Funtowicz, M., Davison, J., Shleifer, S., von Platen, P., Ma, C., Jernite, Y., Plu, J., Xu, C., Le Scao, T., Gugger, S., … Rush, A. M. (2020). Transformers: State-of-the-art natural language processing. In <em>Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing: System Demonstrations</em> (pp. 38–45).</li>
</ul>

## Transcription Factor Binding and Motifs

<p class="annotation">These sources gave me the biology behind the question: what CTCF does, how ChIP-seq finds where a protein is bound, and how a position weight matrix represents a binding motif. JASPAR supplied the curated motif for each of my 10 proteins. Reading about how negatives come from open chromatin is what helped me understand why BACH1's motif points the wrong way.</p>

<ul class="bib">
  <li>ENCODE Project Consortium. (2012). An integrated encyclopedia of DNA elements in the human genome. <em>Nature, 489</em>(7414), 57–74. https://doi.org/10.1038/nature11247</li>
  <li>Kim, T. H., Abdullaev, Z. K., Smith, A. D., Ching, K. A., Loukinov, D. I., Green, R. D., Zhang, M. Q., Lobanenkov, V. V., &amp; Ren, B. (2007). Analysis of the vertebrate insulator protein CTCF-binding sites in the human genome. <em>Cell, 128</em>(6), 1231–1245. https://doi.org/10.1016/j.cell.2006.12.048</li>
  <li>Ong, C.-T., &amp; Corces, V. G. (2014). CTCF: An architectural protein bridging genome topology and function. <em>Nature Reviews Genetics, 15</em>(4), 234–246. https://doi.org/10.1038/nrg3663</li>
  <li>Rauluseviciute, I., Riudavets-Puig, R., Blanc-Mathieu, R., Castro-Mondragon, J. A., Ferenc, K., Kumar, V., Lemma, R. B., Lucas, J., Chèneby, J., Baranasic, D., Khan, A., Fornes, O., Gundersen, S., Johansen, M., Hovig, E., Lenhard, B., Sandelin, A., Wasserman, W. W., Parcy, F., &amp; Mathelier, A. (2024). JASPAR 2024: 20th anniversary of the open-access database of transcription factor binding profiles. <em>Nucleic Acids Research, 52</em>(D1), D174–D182. https://doi.org/10.1093/nar/gkad1059</li>
  <li>Stormo, G. D. (2000). DNA binding sites: Representation and discovery. <em>Bioinformatics, 16</em>(1), 16–23. https://doi.org/10.1093/bioinformatics/16.1.16</li>
</ul>
