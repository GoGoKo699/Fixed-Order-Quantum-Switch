# Verification

From the repository root, with Python 3.10 or later and NumPy installed, run:

```sh
python -m pip install numpy
python verification/verify_switch.py
```

The verifier checks the shared-decoder circuit against the switch Kraus formula on reference-entangled inputs, including nonzero control coherence. It runs the 24-element qubit Clifford twirl, extracts the program by selecting the two Choi sectors, and compares delayed replay with the twirled circuit on reference-entangled late inputs. It also evaluates the independent symmetry-reduced one-query comb optimization using exact arithmetic at dimensions 2, 3 and 4.

The two numerical comparisons agree to floating-point precision. The one-query fidelities are `1/2`, `2/9` and `1/8`. The corresponding worst-case half-diamond errors are `1/2`, `7/9` and `7/8`.

These are finite checks of the construction and its benchmark. The [general proofs](../science/README.md) supply the dimension and query-budget statements.
