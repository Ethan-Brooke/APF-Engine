# APF Engine

Python research code, numerical examples, and executable checks associated with the Admissibility Physics corpus by Ethan Brooke.

**Read the research:** [Reading guide](https://admissibilityphysics.com/start-here.html) · [Published papers and supplements](https://admissibilityphysics.com/reading-room.html) · [Topic routes](https://admissibilityphysics.com/topics.html)

## Looking for the Lean proofs?

This repository contains the Python computations. For the formal reconstruction, start with [The Quantum Chain V1.9](https://github.com/Ethan-Brooke/The-Quantum-Chain), [try the record experiment](https://admissibilityphysics.com/#record-test) or [read the proof and its limits](https://admissibilityphysics.com/quantum-chain/#proof). In one specified system drawn in Spencer-Brown’s calculus, Lean verifies a trace rule for shares of recording cost. Interpreting those shares as probabilities remains open.

## Interpreting results

A passing Python check reports the outcome of its implemented calculation or test. Its meaning depends on the supplied inputs, assumptions, and the result it checks. It does not, by itself, establish a physical premise or turn a conditional argument into an unconditional derivation.

For the current foundation and scope, read [Paper 13 and its supplement](https://admissibilityphysics.com/papers/paper-13/). For any individual result, consult its source paper, exact edition, hypotheses, and the relevant check implementation. Formal proofs, where provided, should be cited by their specific statement and premises.

## Versions and reproducibility

When reporting an engine result, record the repository commit, Python environment, command, and output. Do not transfer a check count from an older README, badge, or paper companion to a different revision.

The [Reading Room](https://admissibilityphysics.com/reading-room.html) is the complete published catalog; this repository's historical paper table is not a current corpus inventory.

## Run the code

```bash
git clone https://github.com/Ethan-Brooke/APF-Engine.git
cd APF-Engine
pip install -e .
python verify_all.py
```

Record the commit, environment, command and output when reporting results; this documentation update does not assert a fresh passing count.

## Repository layout

- `apf/`: research modules and registered checks.
- `apf/_module_manifest.py`: module index and taxonomy.
- `verify_all.py`: executable check runner.
- `scripts/` and `examples/`: supporting tools and worked examples.

## Citation and historical results

The engine's [Zenodo record](https://doi.org/10.5281/zenodo.18529115) provides its release history. Cite the specific version and code revision used.

The [previous README](history/github-refresh-2026-12-06/README.md) preserves the dated prediction scorecard, its named assumptions, the former corpus table and original release claims. Those are historical statements, not a current run receipt.

## Author and license notice

Ethan Brooke · [ORCID 0009-0001-2261-4682](https://orcid.org/0009-0001-2261-4682)

The previous README states CC-BY-4.0, while package metadata states MIT. Those pre-existing notices are preserved in history and package metadata; this documentation refresh does not change licensing.
