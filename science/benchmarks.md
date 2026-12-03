# Exact benchmarks

Throughout, the simulator makes all $`k`$ queries to the first slot $`A`$ before one query to $`B`$. We take $`B`$ to be arbitrary or to satisfy the 2-design promise in the [equivalence theorem](README.md#equivalence-theorem). Every learning error below therefore transfers directly to the switch.

## One-query unitary benchmark

For the family of all unknown $`d`$-dimensional unitary channels $`A=\mathrm{Ad}_U`$, one early query gives exactly

```math
e_{\mathrm{switch}}=e_{\mathrm{learn}}=1-\frac{2}{d^2}.
```

In particular, the qubit error is $`1/2`$ even with an arbitrary late channel. For the proof, use normalized Choi vectors $`|V\rangle=(V\otimes I)|\Phi_d\rangle`$ and projectors $`J_V=|V\rangle\!\langle V|`$. The process fidelity of a learned channel $`L_U`$ is $`F_U=\mathrm{Tr}[J_U J(L_U)]`$. Preparing $`\Phi`$ and testing $`J_U`$ proves the pointwise inequality $`D(L_U,\mathrm{Ad}_U)\ge 1-F_U`$.

The optimal Haar-average process fidelity of one-query unitary learning follows from Bisio et al.'s optimal storage and retrieval theorem. Their optimal storing state in the single irreducible fundamental representation is maximally entangled. The optimal retrieval measures the stored $`J_U`$ with the covariant POVM of density $`d^2 J_V`$ against normalized Haar measure and applies the outcome unitary $`V`$. This is optimal over storage and retrieval protocols in the delayed-input model. [Bisio et al., *Optimal quantum learning of a unitary transformation*, Sections III–IV and Theorem 1](https://doi.org/10.1103/PhysRevA.81.032324)

The outcome density is $`d^2\mathrm{Tr}(J_V J_U)=|\mathrm{Tr}(V^\dagger U)|^2`$. At each $`U`$ the process fidelity is consequently

```math
F_U=\frac{1}{d^2}\int |\mathrm{Tr}(W)|^4\,\mathrm dW=\frac{2}{d^2}.
```

Indeed $`|\mathrm{Tr}(W)|^2`$ is the character of the tensor product of the fundamental representation and its conjugate. The representation is the direct sum of a trivial representation and an irreducible adjoint representation. Character orthogonality gives the integral. As every learner's average fidelity is at most this value, its worst-case diamond error is at least $`1-2/d^2`$.

The covariant learner also attains this minimax diamond error. Changing variables $`V=UW`$ or $`V=WU`$ in the retrieval channel gives $`L_U=\mathrm{Ad}_U\circ L_I=L_I\circ\mathrm{Ad}_U`$. Hence $`L_I`$ commutes with conjugation by every unitary and is depolarizing, of the form $`\lambda\,\mathrm{id}+(1-\lambda)\mathcal R_{I/d}`$. Its process fidelity gives $`\lambda=1/(d^2-1)`$. The diamond distance $`D(\mathrm{id},\mathcal R_{I/d})=1-1/d^2`$ follows from a maximally entangled input for the lower bound and the uniform Weyl-unitary decomposition of $`\mathcal R_{I/d}`$ for the upper bound. The identity Weyl term has weight $`1/d^2`$ and the distance from the identity to any other channel is at most one. Therefore $`D(L_U,\mathrm{Ad}_U)=(1-\lambda)(1-1/d^2)=1-2/d^2`$ for all $`U`$.

To use finite hardware, replace the continuous POVM by the effects $`d^2p_V J_V`$ of any exact weighted 2-design with weights $`p_V`$. The resolution of the identity uses the first moment. The learned channel uses the second moment because both the outcome weight and the action $`VXV^\dagger`$ have degree $`(1,1)`$ in $`V`$ and its conjugate. Each applied $`V`$ is a known design gate.

## Classical stochastic channels

Consider every channel of the form $`A(X)=\sum_{x,y}P(y\mid x)\langle x|X|x\rangle |y\rangle\!\langle y|`$ for a stochastic matrix on $`d`$ symbols in a known basis. Set $`q=\min(k,d)/d`$. Then

```math
e_{\mathrm{switch}}=e_{\mathrm{learn}}=(1-q)\left(1-\frac1d\right).
```

For the upper bound, choose a uniform subset of $`\min(k,d)`$ distinct symbols and query each once. Store the sampled outputs indexed by their inputs. Upon receiving the target, measure its symbol $`x`$. Return the stored sample if present and return a fresh uniform sample otherwise. Extra calls when $`k>d`$ can be made on a dummy input. Each symbol is queried with probability $`q`$, so the effective channel after averaging storage is $`qA+(1-q)\mathcal R_{I/d}`$. On an input state with reference, $`A-\mathcal R_{I/d}`$ produces a weighted sum indexed by the input measurement result $`x`$. Each term is a tensor product of a positive subnormalized reference state and the difference between the row $`P(\cdot\mid x)`$ and the uniform distribution. By the trace norm triangle inequality, the half-diamond distance is bounded by the maximum row total variation, at most $`1-1/d`$.

For the lower bound, draw a uniformly random deterministic truth table $`f:[d]\to[d]`$, with all output symbols independent, and let the late symbol $`x`$ be uniform and independent. A call to this channel even on an entangled input can be executed by measuring the target symbol, querying $`f`$ at that symbol, and preparing its classical output. This implementation exactly preserves the action on the reference. Give the learner the input and output symbols of every query as an extra transcript. Conditioned on this adaptive history, the unseen rows are still independent and uniform. To see this, each successive input is sampled by the algorithm's fixed operation on a state that depends only on its previous transcript and internal operations. Revealing the new row changes no conditional distribution of the other unseen rows. The same argument makes the final memory, conditional on the transcript, independent of those rows.

The late symbol is queried with probability at most $`q`$. When it has never been queried, even the stronger learner can predict $`f(x)`$ with probability at most $`1/d`$. Measuring the learned output in the computational basis therefore gives average prediction error at least $`(1-q)(1-1/d)`$, a lower bound on worst-case half-diamond error over $`f`$. This matches the finite protocol with the same query budget.

## Exact programmability

A replacer $`\mathcal R_\rho`$ is learned by a dummy query that stores one copy of $`\rho`$, followed by a decoder that discards its data input and outputs the program. The argument also applies to $`\mathrm{id}_X\otimes\mathcal R_\rho`$ by swapping the stored $`\rho`$ into the replaced subsystem and leaving $`X`$ untouched, even when $`X`$ is entangled with a reference. A jointly teleportation-covariant family with shared corrections can use its Choi state as a program. At one query the general storage-and-retrieval criterion agrees with environment seizability, in which a fixed probe and operation acquire an environment state for a shared simulation map. [Das and Wilde, *Quantum rebound capacity*, Eqs. (4)–(5)](https://doi.org/10.1103/PhysRevA.100.030302)

An optimized query probe can improve on a Choi probe for exact programming. On a qutrit, the two promised unitaries $`I`$ and $`\mathrm{diag}(1,1,-1)`$ send $`(|0\rangle+|2\rangle)/\sqrt2`$ to orthogonal states. Store the distinguishing bit, then apply the known unitary indicated by the bit. Their Choi vectors have absolute overlap $`1/3`$, so using those vectors alone as programs for these distinct unitary channels cannot retrieve the gates exactly. [Nielsen and Chuang, *Programmable quantum gate arrays*](https://doi.org/10.1103/PhysRevLett.79.321)

There are also two-element noisy promises that resist every finite early block. Let $`A_\gamma`$ and $`A_{\gamma'}`$ be qubit amplitude-damping channels with distinct $`\gamma,\gamma'\in(0,1)`$ and Kraus operators

```math
K^{(\gamma)}_0=|0\rangle\!\langle0|+\sqrt{1-\gamma}|1\rangle\!\langle1|,
\qquad
K^{(\gamma)}_1=\sqrt\gamma|0\rangle\!\langle1|.
```

Any early-query strategy produces program states with a nonzero positive component in common for these two possibilities. Inductively, before each query the two possible memory states dominate a common nonzero positive operator. It is enough to select a nonzero rank-one component $`t|v\rangle\!\langle v|`$ of it, including the register to be queried. If $`(|0\rangle\!\langle1|\otimes I)|v\rangle`$ is nonzero, the two jump Kraus operators have proportional nonzero images, giving a shared rank-one component with weight $`t\min(\gamma,\gamma')`$. If the jump vanishes, both no-jump Kraus operators act identically on $`|v\rangle`$. The intervening fixed CPTP operation takes the shared component to another shared nonzero positive component. The initial state is common, and the argument includes arbitrary adaptive memory operations with their records retained as part of the state.

Each damping channel is extreme among CPTP maps. The two diagonal Kraus products and the two off-diagonal products $`K_i^\dagger K_j`$ span the qubit operator space, so Choi's extremality criterion applies. A decoder that implements an extreme channel on a mixed program must implement that same channel on every state appearing with positive weight in a convex decomposition of the program. Normalize a common rank-one component of the two final programs and decompose both along it. Exact decoding would have to implement the two distinct amplitude-damping channels on that same rank-one program, an impossibility. Consequently no finite early block achieves exact simulation for this promise. [Watrous, *The Theory of Quantum Information*, Theorem 2.31](https://cs.uwaterloo.ca/~watrous/TQI/TQI.pdf)
