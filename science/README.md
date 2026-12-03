# Fixed-order switch and channel learning

## Model

The target has dimension $`d\ge 2`$. The channels $`A`$ and $`B`$ act on this target and are completely positive and trace preserving. A promise specifies $`A\in\mathcal A`$ and $`B\in\mathcal B`$. A simulator receives ordinary forward black-box calls. It makes every one of its $`k`$ calls to $`A`$ before its single call to $`B`$. It may use adaptive operations in the early block, known gates, private randomness and finite quantum memory. Its output is deterministic, with the entire control and target available to the caller. The simulator has no access to an unknown box's environment, inverse or controlled implementation.

Write $`D(\Lambda,\Gamma)=\tfrac12\|\Lambda-\Gamma\|_\diamond`$. The diamond norm includes inputs entangled with an external reference. For any Kraus operators $`A_i`$ and $`B_j`$, the switch $`S(A,B)`$ is the channel on the control $`C`$ and target with Kraus operators

```math
S_{ij}=|0\rangle\!\langle 0|_C\otimes B_j A_i
       +|1\rangle\!\langle 1|_C\otimes A_i B_j.
```

The shared indices in the two orders are necessary for the off-diagonal control blocks. An isometric change of either Kraus representation induces an isometric change of the switched Kraus family, so the resulting channel is independent of the representations.

A **channel learner** uses $`k`$ calls to $`A`$ to prepare a program state $`\pi_A`$ in advance. A fixed decoder $`R`$ later implements $`L_A(X)=R(X\otimes\pi_A)`$ on an input unavailable during storage. Both optimizations use worst-case half-diamond error.

```math
\begin{aligned}
e_{\mathrm{learn}}(k,\mathcal A)
  &=\inf_{\mathrm{learners}}\sup_{A\in\mathcal A}D(L_A,A),\\
e_{\mathrm{switch}}(k,\mathcal A,\mathcal B)
  &=\inf_{\mathrm{simulators}}\sup_{A\in\mathcal A,\, B\in\mathcal B}
      D(\widehat S(A,B),S(A,B)).
\end{aligned}
```

## Equivalence theorem

Suppose $`\mathcal B`$ contains the conjugation channels $`X\mapsto K^\dagger X K`$ for the support of an exact weighted unitary 2-design in dimension $`d`$. Then for every $`\mathcal A`$ and nonnegative integer $`k`$,

```math
e_{\mathrm{switch}}(k,\mathcal A,\mathcal B)
=e_{\mathrm{learn}}(k,\mathcal A).
```

This applies when $`\mathcal B`$ consists of all channels, all unitary channels, or just the indicated finite design. Each direction converts an actual protocol at error $`\varepsilon`$ into one at error at most $`\varepsilon`$. In particular, exact simulability is equivalent to exact programmability with the same early query budget.

### From a learner to a coherent switch

Prepare $`\pi_A`$ with the $`k`$ early calls, leaving the target untouched. Dilate the known decoder $`R`$ to a unitary on the target, program and padded work registers. Apply this unitary before the physical $`B`$ call on control branch $`0`$ and after the same call on branch $`1`$. Both controlled gates use the same program and workspace. Each branch runs the decoder once, and the discarded registers are traced out after both controlled gates.

For analysis, purify $`\pi_A`$ and dilate $`B`$. The decoder with its prepared program has an isometry for $`L_A`$. On each branch the two isometries act on the same target and write to distinct decoder and $`B`$ environments. Keeping the environment labels in the same order on both branches gives the combined Kraus operators

```math
|0\rangle\!\langle0|_C\otimes B_j L_i
+|1\rangle\!\langle1|_C\otimes L_i B_j.
```

This realizes $`S(L_A,B)`$ including control coherence and reference entanglement. The physical circuit uses only one ordinary $`B`$ call. Its controlled operations act on the dilation of the known decoder.

For any fixed $`B`$, the map $`A\mapsto S(A,B)`$ is realizable as a one-slot superchannel. Choose a unitary dilation of this fixed $`B`$ and condition it to act before or after an ordinary $`A`$ slot, retaining the same $`B`$ environment. The resulting CPTP pre- and postprocessing imply

```math
D(S(L_A,B),S(A,B))\le D(L_A,A).
```

That dilation of $`B`$ certifies the inequality. The simulator itself uses the earlier construction with the black box. This direction holds for every late-channel promise.

### From a switch simulator to a learner

Fix the input control in branch $`1`$ and discard the output control. The reduced simulator takes the form

```math
C_A(B)=T\circ(B\otimes\mathrm{id}_M)\circ M_A,
```

where $`M_A`$ executes all $`k`$ calls to $`A`$ and outputs the $`B`$ input $`b`$ and retained memory $`M`$. The decoder $`T`$ is fixed and acts on the $`B`$ output and memory. Preparation and discarding of the control are CPTP, so $`D(C_A(B),A\circ B)\le\varepsilon`$ for any simulator of error $`\varepsilon`$.

Let $`\mathrm{Ad}_K(X)=KXK^\dagger`$. Twirl the preprocessor by the design with weights $`p_K`$ and discard the sampled $`K`$ label. The resulting channel is

```math
M'_A=\sum_K p_K(\mathrm{Ad}_{K^\dagger}\otimes\mathrm{id}_M)
      \circ M_A\circ\mathrm{Ad}_K.
```

Identify the $`B`$ input and output spaces with the same target space. Then

```math
T\circ M'_A=\sum_K p_K C_A(\mathrm{Ad}_{K^\dagger})\circ\mathrm{Ad}_K.
```

Each summand is within $`\varepsilon`$ of $`A`$, since right multiplication by the known $`K`$ cancels the intended $`K^\dagger`$ in the reverse branch. By convexity $`D(T\circ M'_A,A)\le\varepsilon`$. Thus the tested late channels can be just the adjoints of the design gates. The storage circuit below uses none of these black boxes.

Define $`\Phi=|\Phi_d\rangle\!\langle\Phi_d|`$ with $`|\Phi_d\rangle=d^{-1/2}\sum_{j=1}^d |j,j\rangle`$ and let $`J(M'_A)=(M'_A\otimes\mathrm{id}_Q)(\Phi)`$ be its normalized Choi state. The design reproduces the Haar twirl because the Choi action is conjugation by $`K^\dagger\otimes K^\mathsf T`$ on $`bQ`$, and has degree $`(2,2)`$ in the entries of $`K`$ and their conjugates. The two inequivalent irreducible components of $`U\otimes\overline U`$ are the span of $`|\Phi_d\rangle`$ and its orthogonal complement. Schur's lemma gives, with tensor factors ordered as $`bQM`$,

```math
J(M'_A)=\Phi_{bQ}\otimes\sigma_{A,0}
+\frac{I-\Phi_{bQ}}{d^2-1}\otimes\sigma_{A,1}.
```

The positive operators $`\sigma_{A,0},\sigma_{A,1}`$ on $`M`$ have total trace one. They can be obtained by a two-outcome measurement of $`\{\Phi,I-\Phi\}`$ on $`bQ`$ followed by discarding $`bQ`$ and keeping the outcome. The storage stage runs $`M'_A`$ on half of a freshly prepared $`\Phi`$ and performs this measurement before the actual target input arrives. It uses exactly the original $`k`$ calls to $`A`$.

The two normalized Choi blocks on $`bQ`$ describe known channels,

```math
\mathcal D_0=\mathrm{id},\qquad
\mathcal D_1=\frac{d^2\mathcal R_{I/d}-\mathrm{id}}{d^2-1},\qquad
\mathcal R_\rho(X)=\mathrm{Tr}(X)\rho.
```

Both are CPTP. In particular the normalized Choi operator of $`\mathcal D_1`$ is positive with input marginal $`I/d`$. On the late data, conditionally apply $`\mathcal D_0`$ or $`\mathcal D_1`$ according to the stored outcome, and then apply $`T`$ with the stored memory. The induced channel is

```math
X\longmapsto T\!\left(\sum_{i=0}^1\mathcal D_i(X)\otimes\sigma_{A,i}\right)
             = (T\circ M'_A)(X).
```

The equality is of linear maps by their Choi operators, so it holds on every external reference extension. All operations after storage are independent of the unknown $`A`$ and use no fresh queries. Taking infima proves the converse. In finite dimension the Haar moments used here have a finite positive quadrature by the finite-dimensional convex hull theorem. A supplied exact design gives the corresponding explicit finite randomization. For qubit targets, the projective Clifford group is one such design. [Dankert, Cleve, Emerson and Livine, *Exact and approximate unitary 2-designs and their application to fidelity estimation*](https://doi.org/10.1103/PhysRevA.80.012304)

## Consequences and related work

[Benchmarks](benchmarks.md) derives the exact one-query error for arbitrary unitary first slots, a finite query law for classical stochastic first slots, and exact programmability examples and obstructions. The theorem concerns the schedule $`A^k`$ followed by one $`B`$. A schedule with late $`A`$ calls has a different resource model. The result is about query timing and worst-case error. Gate count depends on the chosen learner and decoder.

Chiribella, D'Ariano, Perinotti and Valiron describe a switch variant supplied with program states for both boxes in Section V.A. The theorem here obtains the first program from its early black-box queries and implements the coherent switch with the second box still unknown. It also extracts a delayed-input learner from a purported simulator, including at nonzero error. [*Quantum computations without definite causal structure*](https://doi.org/10.1103/PhysRevA.88.022318)

Bavaresco and colleagues prove query obstructions for broader allowed schedules and give exact constructions for some promises with extra interleaved queries. Recent preprints establish broad exact and approximate lower bounds for unrestricted channel pairs or different promises. Here the first promise alone determines the minimax error under the specified early/late timing, and an exact unitary design suffices to witness the converse. [Bavaresco et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC12635086/) · [Cheng](https://arxiv.org/abs/2611.10615) · [Li](https://arxiv.org/abs/2611.16229) · [Goldin](https://arxiv.org/abs/2611.04573)

See the [comparison of access models](../references/RELATED_WORK.md) and [bibliography](../references/BIBLIOGRAPHY.md).
