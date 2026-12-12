# Randomized Algorithms in Deep Learning: A Survey

## Overview

Randomness shows up all over deep learning: in network weights that are randomly fixed and never trained, in stochastic training, in randomized gradient compression, and at inference time. This survey groups these uses by **where randomness enters the pipeline**. It does not group them by application area. Each branch is linked back to a classical randomized primitive:

| Classical primitive | What it gives |
|---|---|
| Random sampling | Cheap, unbiased estimates (minibatches, dropout masks, sampling-based decoding) |
| Random projection | Dimensionality reduction with distance guarantees (Johnson–Lindenstrauss, randomized SVD) |
| Random features | Fixed random maps that approximate kernels and serve as untrained hidden layers |
| Probabilistic amplification | Repetition plus voting or selection to raise success probability |
| Adversarial unpredictability | An adversary cannot target an algorithm whose coins it has not seen (Yao's principle) |

The survey compares the branches on theoretical guarantees, compute and memory cost, empirical evidence, robustness and reproducibility. It also works through a complexity comparison for projection-based training. A theme that recurs throughout: **a guarantee proved for a randomized primitive rarely carries over to the end-to-end method built on it** unless further assumptions are added.

## Figure 1: Taxonomy

![Figure 1: A taxonomy of randomization in deep learning, organized by the point at which randomness is injected into the system.](taxonomy.png)

*Figure 1. A taxonomy of randomization in deep learning, organized by the point at which randomness is injected into the system. Bracketed numbers refer to the [publication list](#publications-in-figure-1) below.*

### The four branches

1. **Architectures & Parameters (§3).** Some weights are drawn at random and stay fixed, and only a readout is trained. This branch covers random Fourier features, RVFL networks and extreme learning machines, echo state networks and reservoir computing, deep randomized networks, and random Transformers.
2. **Data & Training (§4).** Randomness is used as noise or regularization during training. This branch covers SGD and minibatch sampling, dropout and MC dropout, random augmentation and label perturbation (DisturbLabel), random initialization (lottery tickets), and systematic studies of how these techniques interact.
3. **Efficient Large-Model Training (§5).** Random projections and randomized factorizations cut the memory used by optimizer states. This branch covers the Johnson–Lindenstrauss lemma, randomized SVD, Flora (resampled random gradient projection) and Lotus (randomized SVD with adaptive subspace switching).
4. **Inference & Learned Computation (§6).** Randomness is used at inference time, or the model learns to use it. This branch covers temperature and nucleus sampling, seed-conditioning, Transformers that learn randomized algorithms, and repeated sampling with selection (seed voting, self-consistency, best-of-*N* with a verifier).

## Contributions

- **A taxonomy organized by injection point.** It has four branches: architecture, training, optimization and inference (Figure 1).
- **A mapping back to classical primitives, with scoped guarantees.** For each family, the survey states what the primitive guarantees separately from what, if anything, has been proved about the full method.
- **Worked quantitative analyses.** These include the number of repetitions needed for majority-vote amplification compared with one-sided amplification, and a per-matrix comparison of optimizer-state memory and subspace-refresh cost for low-rank and randomized projection methods.
- **An emerging shift.** Recent work on large models moves from treating *randomness as a regularizer* to treating *randomness as a computational resource* (seed-conditioning, learned randomized algorithms).

## Challenges and future directions

- **Reproducibility and variance accounting.** The spread between seeds can be as large as the gap between the methods being compared. Papers should say whether results are seeded replays, report confidence intervals over independent seeds, and give the hardware and determinism settings they used.
- **The theory gap at inference.** Seed-conditioning and learned randomized strategies still lack end-to-end guarantees.
- **When repeated sampling helps.** It is still unclear when voting or selecting over samples actually amplifies success.
- **Derandomization.** We need to find out where randomness can be removed without losing anything.
- **Adversarial settings at scale.** Unpredictability-based robustness has not yet been tested on large models.

**Bottom line:** Randomness in deep learning is better understood as a few classical primitives (sampling, projection, random features, amplification and unpredictability) used at four points in the pipeline than as a collection of unrelated tricks.

## Publications in the taxonomy

| # | BibTeX key | Publication | Venue / year | Link |
|---|---|---|---|---|
| 1 | `rahimi2007random` | Rahimi & Recht, *Random Features for Large-Scale Kernel Machines* | NeurIPS 2007 | [proceedings.neurips.cc](https://proceedings.neurips.cc/paper/2007/hash/013a006f03dbc5392effeb8f18fda755-Abstract.html) |
| 2 | `rudi2017generalization` | Rudi & Rosasco, *Generalization Properties of Learning with Random Features* | NeurIPS 2017 | [arXiv:1602.04474](https://arxiv.org/abs/1602.04474) |
| 3 | `pao1994learning` | Pao, Park & Sobajic, *Learning and Generalization Characteristics of the Random Vector Functional-Link Net* | Neurocomputing 1994 | [doi:10.1016/0925-2312(94)90053-1](https://doi.org/10.1016/0925-2312(94)90053-1) |
| 4 | `huang2006extreme` | Huang, Zhu & Siew, *Extreme Learning Machine: Theory and Applications* | Neurocomputing 2006 | [doi:10.1016/j.neucom.2005.12.126](https://doi.org/10.1016/j.neucom.2005.12.126) |
| 5 | `zhang2016survey` | Zhang & Suganthan, *A Survey of Randomized Algorithms for Training Neural Networks* | Information Sciences 2016 | [doi:10.1016/j.ins.2016.01.039](https://doi.org/10.1016/j.ins.2016.01.039) |
| 6 | `jaeger2001echo` | Jaeger, *The "Echo State" Approach to Analysing and Training Recurrent Neural Networks* | GMD Report 148, 2001 | [PDF (ai.rug.nl)](https://www.ai.rug.nl/minds/uploads/EchoStatesTechRep.pdf) |
| 7 | `gallicchio2020deep` | Gallicchio & Scardapane, *Deep Randomized Neural Networks* | Recent Trends in Learning From Data, 2020 | [arXiv:2002.12287](https://arxiv.org/abs/2002.12287) |
| 8 | `zhong2024random` | Zhong & Andreas, *Algorithmic Capabilities of Random Transformers* | NeurIPS 2024 | [arXiv:2410.04368](https://arxiv.org/abs/2410.04368) |
| 9 | `robbins1951stochastic` | Robbins & Monro, *A Stochastic Approximation Method* | Ann. Math. Statist. 1951 | [doi:10.1214/aoms/1177729586](https://doi.org/10.1214/aoms/1177729586) |
| 10 | `srivastava2014dropout` | Srivastava et al., *Dropout: A Simple Way to Prevent Neural Networks from Overfitting* | JMLR 2014 | [jmlr.org](https://jmlr.org/papers/v15/srivastava14a.html) |
| 11 | `gal2016dropout` | Gal & Ghahramani, *Dropout as a Bayesian Approximation* | ICML 2016 | [arXiv:1506.02142](https://arxiv.org/abs/1506.02142) |
| 12 | `xie2016disturblabel` | Xie et al., *DisturbLabel: Regularizing CNN on the Loss Layer* | CVPR 2016 | [CVF Open Access](https://openaccess.thecvf.com/content_cvpr_2016/html/Xie_DisturbLabel_Regularizing_CNN_CVPR_2016_paper.html) · [arXiv:1605.00055](https://arxiv.org/abs/1605.00055) |
| 13 | `frankle2019lottery` | Frankle & Carbin, *The Lottery Ticket Hypothesis* | ICLR 2019 | [arXiv:1803.03635](https://arxiv.org/abs/1803.03635) |
| 14 | `altarabichi2024rolling` | Altarabichi et al., *Rolling the Dice for Better Deep Learning Performance* | Information Sciences 2024 | [doi:10.1016/j.ins.2024.120500](https://doi.org/10.1016/j.ins.2024.120500) · [arXiv:2404.03992](https://arxiv.org/abs/2404.03992) |
| 15 | `johnson1984extensions` | Johnson & Lindenstrauss, *Extensions of Lipschitz Mappings into a Hilbert Space* | Contemp. Math. 26, 1984 | [doi:10.1090/conm/026/737400](https://doi.org/10.1090/conm/026/737400) |
| 16 | `halko2011finding` | Halko, Martinsson & Tropp, *Finding Structure with Randomness* | SIAM Review 2011 | [doi:10.1137/090771806](https://doi.org/10.1137/090771806) · [arXiv:0909.4061](https://arxiv.org/abs/0909.4061) |
| 17 | `hao2024flora` | Hao, Cao & Mou, *Flora: Low-Rank Adapters Are Secretly Gradient Compressors* | ICML 2024 | [PMLR](https://proceedings.mlr.press/v235/hao24a.html) · [arXiv:2402.03293](https://arxiv.org/abs/2402.03293) |
| 18 | `miao2026lotus` | Miao, Bao & Zhang, *Lotus: Efficient LLM Training by Randomized Low-Rank Gradient Projection with Adaptive Subspace Switching* | ICASSP 2026 | [arXiv:2602.01233](https://arxiv.org/abs/2602.01233) |
| 19 | `holtzman2020nucleus` | Holtzman et al., *The Curious Case of Neural Text Degeneration* | ICLR 2020 | [arXiv:1904.09751](https://arxiv.org/abs/1904.09751) |
| 20 | `nagarajan2025roll` | Nagarajan et al., *Roll the Dice & Look Before You Leap* | ICML 2025 | [PMLR](https://proceedings.mlr.press/v267/nagarajan25a.html) · [arXiv:2504.15266](https://arxiv.org/abs/2504.15266) |
| 21 | `vonoswald2025learning` | von Oswald et al., *Learning Randomized Algorithms with Transformers* | ICLR 2025 | [ICLR proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ee6c4b99b4c0d3d60efd22c1ecdd9891-Abstract-Conference.html) · [arXiv:2408.10818](https://arxiv.org/abs/2408.10818) |
| 22 | `cohen2019certified` | Cohen, Rosenfeld & Kolter, *Certified Adversarial Robustness via Randomized Smoothing* | ICML 2019 | [arXiv:1902.02918](https://arxiv.org/abs/1902.02918) |
| 23 | `wang2023selfconsistency` | Wang et al., *Self-Consistency Improves Chain of Thought Reasoning in Language Models* | ICLR 2023 | [arXiv:2203.11171](https://arxiv.org/abs/2203.11171) |
| 24 | `cobbe2021training` | Cobbe et al., *Training Verifiers to Solve Math Word Problems* | arXiv 2021 | [arXiv:2110.14168](https://arxiv.org/abs/2110.14168) |
