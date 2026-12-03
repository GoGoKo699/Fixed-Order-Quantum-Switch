# From higher-order operations to a fixed-order switch

Suppose an experimental device can use channel $`A`$ now and channel $`B`$ later. Can it reproduce a quantum switch whose control coherently selects which channel acts first on the target? The question concerns both the target and the output control. A circuit that performs both branches correctly when given a basis-state control can still fail when the control is in a superposition.

The educational anchor is Philip Taranto, Simon Milz, Mio Murao, Marco Túlio Quintino, and Kavan Modi, **A Guide to Higher-Order Quantum Operations**, *PRX Quantum* **7**, 042001 (2026). Use the linked pages of the published PDF. Basic matrix algebra, density operators and tensor products suffice to start. [Published article](https://doi.org/10.1103/92c4-g7qs)

## Read four short passages

| Read | Bring to this project |
|---|---|
| § II B 4, pp. 14–16, especially the Choi representation and the trace constraint on channel Choi operators | Testing a channel on one half of a maximally entangled state records its full linear action. [PDF p. 14](https://journals.aps.org/prxquantum/pdf/10.1103/92c4-g7qs#page=14) |
| § II C 1–2, pp. 25–30, especially Definition II.10 and Eqs. (2.67)–(2.69) | Preprocessing and postprocessing can share a memory across an open slot. A comb records the order of physical calls. [PDF p. 25](https://journals.aps.org/prxquantum/pdf/10.1103/92c4-g7qs#page=25) |
| § II E 3, pp. 56–59, especially Fig. 35 and Eqs. (2.156)–(2.162) | The switch is a channel with a retained control. Its two ordered products enter the same Kraus operator, which accounts for their interference. [PDF p. 56](https://journals.aps.org/prxquantum/pdf/10.1103/92c4-g7qs#page=56) |
| § III A 2, pp. 74–76, especially Fig. 45 and Eq. (3.20) | Store the action of an unknown unitary before its future input arrives. Read the deterministic part for the learning benchmark. [PDF p. 74](https://journals.aps.org/prxquantum/pdf/10.1103/92c4-g7qs#page=74) |

The guide calls the switch's external target input and output $`P`$ and $`F`$, and calls its controls $`C`$ and $`C'`$. Here the input and output target roles belong to the same $`d`$-dimensional type. A reference $`R`$ can remain untouched while being entangled with the target or control. The trace-$`d`$ channel Choi operator in the guide becomes a trace-one state after division by $`d`$. The latter is the physical output from testing with a normalized maximally entangled pair. For the result here, distance is half the diamond norm on the whole output channel, evaluated with an arbitrary reference. The guide's deterministic unitary learning discussion gives average process-fidelity results, which the unitary benchmark translates to diamond distance using symmetry.

## Work through a qubit example

Take the promise $`A\in\{\operatorname{id},\operatorname{Ad}_Z\}`$, where $`\operatorname{Ad}_Z(\rho)=Z\rho Z^\dagger`$. Use the early call on $`|+\rangle`$. The outputs are $`|+\rangle`$ and $`|-\rangle`$, respectively. An $`X`$-basis measurement identifies the channel exactly, and one stored classical bit tells the later circuit whether its known retrieval gate is the identity or $`Z`$.

The circuit applies that known gate before the sole physical $`B`$ query in control branch 0 and after it in branch 1. The gate choice is fixed by the stored bit in both branches. For the test filling $`B=\operatorname{Ad}_X`$ and $`A=\operatorname{Ad}_Z`$, the branch products are $`XZ`$ and $`ZX=-XZ`$. Starting from $`|+\rangle|\psi\rangle`$, the output is $`|-\rangle XZ|\psi\rangle`$. For $`A=\operatorname{id}`$ the control stays $`|+\rangle`$. A control measurement in the $`X`$ basis reads this phase directly. The construction uses an ordinary $`B`$ call and works for every filling of that slot. Choosing $`X`$ here makes the interference visible.

## Follow both directions of the theorem

**From a learner to a switch.** A stored program may be a quantum state and a retrieval channel may have several Kraus operators. Dilate the known retrieval circuit once and use the same program register and environment on both control branches. Apply the dilation on exactly one side of the physical $`B`$ call in each branch. Discard the shared environment at the end. This gives the switch of the learned channel with $`B`$, including the control off-diagonal blocks. With $`B`$ fixed, ordinary channel pre- and postprocessing make this error at most the learner's diamond error.

**From a switch to a learner.** Select the control branch meant to implement $`A\circ B`$. The simulator's actual call to $`A`$ still belongs to the prefix. Its preprocessor sends a target into $`B`$ and retains a memory for the postprocessor. Twirl the preprocessor by inserting a known unitary at its input and its adjoint at the $`B`$-facing output. The promised inverse-unitary fillings of $`B`$ make the averaged preprocessor followed by the postprocessor approximate $`A`$ with the same error bound.

The twirled preprocessor's Choi state has two sectors on its output and input reference pair, the maximally entangled sector and its orthogonal complement. During storage, run the preprocessor on half of a maximally entangled pair and measure this sector. Keep the label and the accompanying memory state. During retrieval, prepare the corresponding fixed channel on the actual late input and feed its output and the stored memory to the postprocessor. The two sectors together reproduce the entire averaged channel, so the reduction applies to inputs entangled with a reference. A finite exact unitary 2-design is enough to perform the twirl.

The guide supplies the language of combs, switch interference and unitary storage. The project supplies the coherent construction with a single unknown late slot and the delayed-input recovery in the converse, which together give equality of worst-case errors for the stated schedule. See the [scientific account](../science/README.md) and the [30-milestone map](MILESTONES.md).
