# Quantum Walk Search for Marked Vertices as a Model of Cognitive Search

Final project for EE5105 Quantum Information Science (NTU, Fall 2026).
Author: ChiaAn Lin.

This project studies the marked-vertex search algorithm of Ambainis, Gilyén,
Jeffery and Kokainis (AGJK, [arXiv:1903.07493](https://arxiv.org/abs/1903.07493))
numerically on small graphs, and asks whether the same quantum-walk dynamics
can serve as a process-level model of cognitive search (semantic retrieval and
multi-alternative choice).

## Main findings

All results come from exact classical simulation on small graphs. They are
numerical evidence, not proofs.

- **Scaling (E1, E6).** The quantum search time follows
  `T_q ~ HT^γ` with γ between 0.44 and 0.52 on complete graphs, cycles, grids
  and hypercubes, and 0.52 (95% CI 0.49–0.54) pooled over small-world and
  scale-free graphs. This is consistent with the square-root law in the
  classical hitting time HT. With four sizes per family the intervals are wide,
  and the cycle's interval sits just above 1/2.
- **Marked-set structure (E2).** Every sampled independent marked set was easier
  than every sampled clustered set. On the AGJK torus at L = 18
  (HT = 10.3, HT⁺ = 57.1) the walk reaches p_max = 0.978 at t = 6. This is one
  size, so it cannot separate √HT from √HT⁺ scaling and is not a test of
  AGJK's Conjecture 3.
- **Partial measurement (E5).** A measurement that can end the search helps
  finding clustered targets at moderate deadlines (about 0.45 versus 0.33 at
  T = 40 on a grid, with measurement rate p ≈ 0.2–0.3). A single target gets no
  quantum benefit.
- **Cognitive layer (E3, E4).** On a hand-built 19-concept semantic graph the
  continuous-time quantum walk has the larger early activation area for a
  far, cross-community target, and the classical walk for a near one. In a
  three-option choice task with a detection readout, the share of the
  uncoupled option moves from 1/3 to about 0.499. These are model-level
  predictions; no behavioral data are fitted, and nothing here claims that
  cognition is quantum.

## Repository layout

| Path | Contents |
|---|---|
| `code/` | Simulation code (`src/`), 72 tests (`tests/`), experiment configs, notebooks, raw and processed results, figures |
| `report/` | LaTeX source of the paper (`main.tex`, `sections/`), compiled `main.pdf`, `RESULTS_SUMMARY.md` |
| `slides/` | Beamer source of the presentation |
| `proposal/` | Project proposal |

## Quick start

```bash
cd code
mamba env create -f environment.yml
mamba activate qwalk-cognition
python -m pytest -q
```

Or use `pip install -r requirements.txt` in an existing environment.

Reproduce everything (tests, experiments E1–E6, figures, results manifest,
paper):

```bash
cd code
make all
```

The full experiment run is slow (the E4 robustness sweep alone takes more than
ten minutes). `make report` needs the LaTeX engine
[tectonic](https://tectonic-typesetting.github.io/) (`brew install tectonic`).
Seeds and parameters are in `code/configs/`. To recompile only the paper:

```bash
cd report
tectonic -X compile main.tex
```

More detail on the code layout is in [`code/README.md`](code/README.md).

## Experiments

| ID | Question |
|---|---|
| E1 | Does quantum search time scale like √HT on four graph families? |
| E2 | How do independent versus clustered marked sets and HT⁺ affect search (AGJK torus)? |
| E3 | Semantic activation: continuous-time quantum walk versus classical walk |
| E4 | Multi-alternative choice with option coupling |
| E5 | Partial measurement: detection versus finding |
| E6 | Small-world and scale-free graphs |

## Limitations

Graphs are small, there are few sizes per family, the AGJK torus was simulated
at a single size, the semantic graph is a toy example, and the measurement
model is a simple projective check rather than a full open-system model.

## References

The main reference is AGJK, *Quadratic speedup for finding marked vertices by
quantum walks* ([arXiv:1903.07493](https://arxiv.org/abs/1903.07493)). The full
bibliography is in `report/refs.bib`.
