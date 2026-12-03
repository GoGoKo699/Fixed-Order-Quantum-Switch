# Thirty milestones for the fixed-order switch

The first 12 milestones assemble the model from channels, clocks, and distinguishability. The next 18 connect the constructive simulation and converse to examples and the limits of the result. Read the [educational bridge](GUIDE_BRIDGE.md) for page-level links to the guide and a worked qubit case. Here **Guide** means the single educational anchor by Taranto, Milz, Murao, Quintino, and Modi.

## Background and preliminaries

### M01 · What does a channel specify at its boundary?

Explain a channel as a completely positive trace-preserving map and identify its exposed input and output. This starts the story with the action a black-box call supplies. **Dependencies** none. **Read** Guide § II B, [scientific model](../science/README.md#model).

### M02 · How do we recover a channel from a joint state?

Explain how applying a channel to one half of a normalized maximally entangled pair represents the map on every matrix element. Translate between a physical Choi state and the guide's trace-$`d`$ convention. **Dependencies** M01. **Read** Guide § II B 4, [bridge](GUIDE_BRIDGE.md#read-four-short-passages).

### M03 · What does an environment tell us about a channel?

Represent one channel using an isometry and a trace, and connect environment basis labels to Kraus operators. The dilation becomes useful when comparing coherent branches that retain different records. **Dependencies** M01. **Read** Guide § II A 1 and § II D 1, [scientific account](../science/README.md).

### M04 · What can an entangled reference reveal about channel error?

Explain why the half-diamond distance allows an untouched reference, and why an unassisted output test is weaker in general. Use this distinction when selecting witnesses for simulation error. **Dependencies** M01–M02. **Read** [bridge](GUIDE_BRIDGE.md#read-four-short-passages), [scientific model](../science/README.md#model).

### M05 · How is a transformation of channels built as a circuit?

Identify the preprocessor, open slot, postprocessor and persistent memory of a one-slot comb. Connecting the slot to a channel turns this higher-order object into an ordinary input-to-output channel. **Dependencies** M01, M03. **Read** Guide § II C 1, especially the constructive superchannel, [scientific model](../science/README.md#model).

### M06 · How does a physical schedule constrain a longer comb?

Follow memory through successive early calls and around a single late call. The causal order refers to when black boxes are queried, even when the resulting data channel acts as if the operations occurred in another order. **Dependencies** M05. **Read** Guide § II C 2 and Definition II.10, [scientific model](../science/README.md#model).

### M07 · What are the switch's two ordered actions?

Match control 0 to $`B\circ A`$ and control 1 to $`A\circ B`$ in the convention of the guide and project. Track the target and final control separately. **Dependencies** M01, M06. **Read** Guide § II E 3, Fig. 35, [scientific model](../science/README.md#model).

### M08 · What must a switch preserve beyond the two ordered outputs?

Follow the cross term of an off-diagonal control input through the paired Kraus products. Explain why a random choice between the two orders can match the diagonal action while deleting information accessible in another control basis. **Dependencies** M03, M07. **Read** Guide § II E 3, Eqs. (2.158)–(2.162), [qubit example](GUIDE_BRIDGE.md#work-through-a-qubit-example).

### M09 · What counts as a program for delayed channel use?

Describe a program obtained from early oracle queries and a fixed decoder that acts after the data arrives. Identify what the encoder is allowed to store and which device calls enter the count. **Dependencies** M05–M06. **Read** Guide § III A 2, Fig. 45, [scientific model](../science/README.md#model).

### M10 · What can be inferred from being correct on average?

Distinguish deterministic approximation, heralded exact retrieval, average process fidelity and minimax diamond error. Explain why the project needs a separate symmetry argument to use an average fidelity formula in a worst-case result. **Dependencies** M04, M09. **Read** Guide § III A 2, Eq. (3.20), [scientific account](../science/README.md).

### M11 · How can a symmetry reduce a channel problem?

Describe averaging over conjugations and read the invariant Choi sectors as the maximally entangled direction and its orthogonal complement. Connect the exact second unitary moment to a finite choice of rotations. **Dependencies** M02, M05. **Read** [bridge and converse](GUIDE_BRIDGE.md#follow-both-directions-of-the-theorem), [converse](../science/README.md#from-a-switch-simulator-to-a-learner).

### M12 · Which two operational tasks does the project compare?

State the fixed-order full-switch task and delayed-input channel learning using the same early-query budget, the same first-slot promise and complete channel error. Explain which step would be invalid if the late data were available during storage. **Dependencies** M04, M06–M11. **Read** [scientific model](../science/README.md#model).

## Narrative and innovation

### M13 · When is one classical bit a complete channel program?

Use the early probe $`|+\rangle`$ to identify the promise $`\{\operatorname{id},\operatorname{Ad}_Z\}`$. Explain how the stored result fixes a known retrieval gate in both control branches. **Dependencies** M07–M09. **Read** [qubit example](GUIDE_BRIDGE.md#work-through-a-qubit-example).

### M14 · How can a quantum program control the placement of a process?

Dilate the fixed decoder on the target, program and fresh ancillary systems. Explain why controlled uses of this known dilation are allowed while the unknown late box is called once at a fixed time. **Dependencies** M03, M06, M09, M13. **Read** [coherent construction](../science/README.md#from-a-learner-to-a-coherent-switch).

### M15 · Why must the two branches share the same decoder environment?

Identify how recording the order in a discarded register suppresses control interference. Show how a common dilation gives the same Kraus labels on both branches, even for a mixed program. **Dependencies** M08, M14. **Read** [bridge, learner to switch](GUIDE_BRIDGE.md#follow-both-directions-of-the-theorem), [coherent construction](../science/README.md#from-a-learner-to-a-coherent-switch).

### M16 · Why does the simulation inherit the learner's error?

With a mathematical filling $`B`$ fixed, view switching as ordinary pre- and postprocessing around the learned channel's slot. Apply contractivity to an input with a reference. Distinguish the known dilation used in this argument from the device resources in the simulator. **Dependencies** M04–M05, M14–M15. **Read** [coherent construction](../science/README.md#from-a-learner-to-a-coherent-switch).

### M17 · Which switch branch exposes the timing obstruction?

Prepare control 1 and discard the final control, giving a channel intended to act as $`A\circ B`$. The extracted circuit retains the actual early query order. Explain why reading just this branch can already give a lower bound on the full switch error. **Dependencies** M04, M06–M08, M12. **Read** [converse](../science/README.md#from-a-switch-simulator-to-a-learner).

### M18 · What can a replacer reveal about late input?

Insert a $`B`$ that emits a prescribed state, forcing that state to be processed after the early stage. Identify why individually supplied states do not on their own give the complete diamond-norm comparison. **Dependencies** M04, M09, M17. **Read** [bridge, switch to learner](GUIDE_BRIDGE.md#follow-both-directions-of-the-theorem), [converse](../science/README.md#from-a-switch-simulator-to-a-learner).

### M19 · How does twirling align the reverse branch with learning?

Insert the unitary and its adjoint at the two facing ends of the preprocessor. Show that composing each tested branch with its matching unitary has the same ideal target $`A`$, so the average is within the original error. **Dependencies** M11, M16–M18. **Read** [converse](../science/README.md#from-a-switch-simulator-to-a-learner).

### M20 · Why do finitely many late unitaries suffice?

Identify the second unitary moment in the Choi action of the twirl. Explain why a design provides exactly that moment and why its inverse channels must belong to the allowed late promise. **Dependencies** M02, M11, M19. **Read** [converse](../science/README.md#from-a-switch-simulator-to-a-learner).

### M21 · What remains of a covariant preprocessor in Choi form?

Interpret the two Choi blocks as a channel sector paired with a subnormalized memory state. Explain why the relative dimensions fix the normalization of the complement sector independently of $`A`$. **Dependencies** M02, M11, M19–M20. **Read** [converse](../science/README.md#from-a-switch-simulator-to-a-learner).

### M22 · How are the two memory states obtained before data arrives?

Inject one half of a maximally entangled pair into the twirled preprocessor. Identify the sector measurement on the output and reference pair and the memory that remains after keeping its classical label. **Dependencies** M09, M21. **Read** [converse](../science/README.md#from-a-switch-simulator-to-a-learner).

### M23 · How does the decoder reconstruct the average channel?

Apply the fixed channel for the stored sector to the actual late data, then run the original postprocessor with the stored memory. Match the resulting Choi state to the sector decomposition, hence match the output even on reference-entangled data. **Dependencies** M04, M21–M22. **Read** [converse](../science/README.md#from-a-switch-simulator-to-a-learner).

### M24 · How do the two constructions give equality?

Follow the inequalities in both directions using the same $`k`$ early queries. Explain how exact simulability and exact learnability follow by applying the two constructions to a zero-error protocol. **Dependencies** M12, M16, M19–M23. **Read** [equivalence theorem](../science/README.md#equivalence-theorem), [bridge](GUIDE_BRIDGE.md#follow-both-directions-of-the-theorem).

### M25 · What is the universal one-query unitary program?

Prepare the unitary's Choi state and explain the covariant measurement and conditional known gate that implement measure-and-rotate retrieval. Distinguish the established unitary learning ingredient from its use in the switch theorem. **Dependencies** M02, M10, M24. **Read** Guide § III A 2, Fig. 45 and Eq. (3.20), [one-query unitary benchmark](../science/benchmarks.md#one-query-unitary-benchmark).

### M26 · How does unitary learning yield the exact switch error?

Connect the process fidelity $`2/d^2`$ to the diamond error $`1-2/d^2`$ through the covariant depolarizing form of the learned channel. Identify the qubit value and the role of a normalized maximally entangled input in the lower bound. **Dependencies** M04, M10, M24–M25. **Read** [one-query unitary benchmark](../science/benchmarks.md#one-query-unitary-benchmark).

### M27 · How does a loadable table differ from a universal gate?

For a classical stochastic channel, describe a program made by caching one sample per selected input. Use a random deterministic table to explain why any unqueried input still has an unknown output. **Dependencies** M09, M17, M24. **Read** [classical stochastic channels](../science/benchmarks.md#classical-stochastic-channels).

### M28 · Where can exact retrieval come from?

Compare an exact program learned by one-use channel discrimination with a program obtained by sampling the output state of a replacer. Explain why a wider promise can change the required memory and query count even when the switch target stays the same. **Dependencies** M09, M13, M24, M27. **Read** [exact programmability](../science/benchmarks.md#exact-programmability), [qubit example](GUIDE_BRIDGE.md#work-through-a-qubit-example).

### M29 · What do finite circuit checks establish?

Check that two implementations agree in the full state of control, target and reference for the tested examples. Relate each numerical check to the proof step it exercises, and identify which general statements rely on the written derivation. **Dependencies** M08, M15, M21–M23, M26. **Read** [verification](../verification/README.md), [scientific account](../science/README.md).

### M30 · When does the learning description answer the scheduling question?

Given a first-slot promise and a fixed early query budget, explain how to derive a simulator from a learner or constrain the simulator by a learning lower bound. Explain why extra late access changes the task, and why a smaller late promise needs a separate converse. **Dependencies** M24, M26–M29. **Read** [equivalence theorem](../science/README.md#equivalence-theorem), [repository overview](../README.md).
