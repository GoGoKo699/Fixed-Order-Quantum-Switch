# Related work

The access model matters. This project compares a circuit with all calls to the early black box before one later call against a learner that uses the same early calls to store a program. Success is measured on the complete control-target channel in half-diamond norm. The [scientific account](../science/README.md) states the exact promises.

| Source | Relevant result and relation |
| --- | --- |
| [Chiribella, D’Ariano, Perinotti and Valiron](https://arxiv.org/abs/0912.0195) | Section V.A uses supplied programs for both operations in its discussion of the program SWITCH. Section VII gives the coherent switch and the representation-independent Kraus form. Here the early program is obtained from its actual queries, the late slot is a black box, and the analysis gives both directions with the same quantitative error. |
| [Bavaresco et al.](https://doi.org/10.1038/s41467-025-64996-6) | The go theorem uses an interleaved extra query for a unitary slot. The paper also rules out prescribed finite budgets for broader channel promises and studies restricted approximate simulations. Its interleaved construction and the early/late constraint here ask about different schedules. |
| [Bisio et al.](https://arxiv.org/abs/0903.0543) | Optimal storage and measure-and-rotate retrieval for group unitaries supply the learning benchmark. The [unitary example](../science/benchmarks.md) transfers the corresponding score to full fixed-order switch error. |
| [Das and Wilde](https://arxiv.org/abs/1904.10344) | Environment-seizability uses a fixed decoder and a program obtainable from one call. This is the one-query exact storage condition in the present reduction. Their application is adaptive communication. |
| [Cheng](https://arxiv.org/abs/2611.10615), [Li](https://arxiv.org/abs/2611.16229) and [Goldin](https://arxiv.org/abs/2611.04573) | These preprints analyze broader exact or approximate query obstructions for standard circuits. The present theorem instead gives a promise-dependent equality at one specified schedule. |

The nearest proof ingredients are standard deterministic combs, Schur decomposition of the unitary twirl, and Stinespring dilation. The operational step is that the twirled early stage yields a program even with the original input held back. The causal lower bound therefore tests the full late-input channel. The shared decoder dilation supplies the matching full-control circuit.
