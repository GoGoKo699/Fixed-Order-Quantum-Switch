# Fixed-Order Quantum Switch

How well can a circuit simulate the coherent quantum switch if every query to channel $`A`$ must finish before the sole query to channel $`B`$?

The optimal worst-case half-diamond error equals the error of **learning $`A`$ for later use** with the same number of calls. The result applies to any promised family of $`d`$-dimensional channels in the early slot and arbitrary channels in the late slot. The converse already holds for late unitaries from a finite exact unitary 2-design.

| Early-channel promise | Fixed-order result |
| --- | --- |
| Arbitrary unknown unitary on $`d`$ levels, one early call | Optimal half-diamond error $`1-2/d^2`$. |
| Arbitrary $`d`$-symbol stochastic channel, $`k`$ early calls | Optimal half-diamond error $`\bigl(1-\min(k,d)/d\bigr)(1-1/d)`$. |
| Distinct qubit amplitude-damping channels with rates in $`(0,1)`$ | Exact simulation is impossible for every finite early query budget. |

The simulator stores a program for $`A`$, then uses the **same known decoder dilation** coherently on either side of the physical call to $`B`$. It retains one program and environment across the two control branches. For the converse, a unitary average converts the simulator's early stage into a program that can accept data arriving later. The conversion preserves the worst-case error on inputs that are entangled with a reference.

The counted resources are the early calls to $`A`$ and one ordinary forward call to $`B`$. The circuit uses known controls, internal memory and a decoder. The query result assumes these internal operations are available. The analysis concerns a fixed early/late schedule.

## Read and reproduce

- [Scientific account](science/README.md) gives the exact model, circuit construction and converse.
- [Benchmarks](science/benchmarks.md) develops the unitary, stochastic and amplitude-damping cases.
- [Learning map](learning/MILESTONES.md) and [tutorial bridge](learning/GUIDE_BRIDGE.md) connect an introduction to quantum combs to the proof.
- [Verification](verification/README.md) states what the executable checks establish.
- [Related work](references/RELATED_WORK.md) compares the access models and credits the inherited ingredients.

## Purpose and contact

This repository serves as a record of the work and a guide for the author’s self-directed learning. For discussion or potential collaboration, please contact Ruge Lin at [gogoko699@gmail.com](mailto:gogoko699@gmail.com).
