---
title: 'Inter-Module Surface-Code Communication at Full Distance with d Noisy Links and d/2 Rounds'
date: 2026-12-29
taxonomies:
  tags: [placeholder]
---

![Concept of inter-module temporary encoded lattice surgery (TELS)](/figs/2026-12-29-inter-module-lattice-surgery/fig1.png)

Today, my new paper on reducing the cost of inter-module communication in the surface code appeared on arXiv [arXiv:2612.42235 (2026)](https://arxiv.org/abs/2612.42235).

For a long time, people have been trying to reduce the number of Bell pairs (noisy links) required for inter-module lattice surgery while preserving the full distance of the surface code. However, the best result was $$2d$$ per round when the full distance must be preserved. It could be reduced to $$d$$, but only at the cost of reducing the distance by about $$d/4$$

In the paper, we first reduce the number of required Bell pairs to d while preserving the fault distance. We use the hex-grid implementation of [Quantum 7, 1172 (2023)](https://quantum-journal.org/papers/q-2023-11-07-1172/), in which the qubit connectivity is reduced to three. We noticed that reducing the connectivity is directly connected to reducing the number of Bell pairs for inter-module lattice surgery. To be honest, while we were finalizing lur manuscript, Hillmann and Haug released an arXiv paper [arXiv:2612.14126 (2026)](https://arxiv.org/abs/2612.14126). Anyway, we now know the hook error effects are completely eliminated in the hex-grid circuit [arXiv:2603.01628 (2026)](https://arxiv.org/abs/2603.01628), so inter-module lattice surgery with the hex-grid circuit clearly preserves the full distance.

After running lots of simulations of the above protocol, I came up with an idea that reduces the number of lattice-surgery rounds to asymptotically $$d/2$$ by utilizing temporally encoded lattice surgery [PRX Quantum 3, 010331 (2022)](https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.3.010331). We use a classical iceberg code for the temporal encoding, so that the whole lattice surgery path can be decoded by a matching decoder. In total, we reduce the number of Bell pairs in the protocol for inter-module communication (a logical XX (ZZ) measurement) from $$2d^2$$
 to $$d^2/2$$!

 As a bonus, we apply this to the boundary-connected surface code of [arXiv:2610.03682 (2026)](https://arxiv.org/abs/2610.03682) and confirm that the protocol preserves the full distance even in semi-hyperbolic surface codes.