# Host-Mass Dependence of Planetary Near-Commensurability Varies with Dynamical Order

**Leslie Yarbrough** — Independent Researcher, Antioch, TN

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.INSERT_DOI.svg)](https://doi.org/10.5281/zenodo.INSERT_DOI)

Canonical analysis and manuscript for the paper "Host-Mass Dependence of
Planetary Near-Commensurability Varies with Dynamical Order."

## Repository structure

```
├── README.md                 ← this file
├── data/
│   └── multi_planet_systems.csv  ← frozen 2026-04-27 NASA Exoplanet Archive catalog
├── code/
│   └── system_level_extension.py ← exact conditional Dirichlet sampler + statistical tests
├── manuscript/
│   ├── main.tex              ← AJ AASTeX manuscript source
│   └── references.bib        ← verified bibliography
├── results/
│   ├── canonical_results.json   ← canonical summary output (seed 20260711)
│   └── canonical_systems.csv    ← per-system observed/null output
└── figures/
    └── make_figures.py       ← figure-generation code
```

## Reproduction

```bash
# Run the full analysis
python code/system_level_extension.py \
  data/multi_planet_systems.csv \
  --output results/reproduced_results.json \
  --draws 2000 --hill 8 --seed 20260711

# Regenerate figures
python figures/make_figures.py
```

The canonical run uses NumPy PCG64 seed `20260711`, 2000 draws per feasible
system, and requires every included system to receive exactly 2000 draws.

## Methods summary

- **326 systems** (1150 planets) selected from the NASA Exoplanet Archive,
  requiring ≥3 planets per host with valid periods, host mass <1.6 M☉
- **System-conditioned null:** preserves host mass, planet count, masses, and
  period boundaries while randomizing interior periods subject to an
  eight-mutual-Hill-radius separation
- **Exact Dirichlet sampler:** each feasible system gets 2000 realizations;
  no rejection attrition
- **Two classifiers:** a broad 14-ratio set and a first-order-only set (2:1,
  3:2, 4:3, 5:4)
- **26 null-infeasible systems** are geometrically too compact for the adopted
  null and are analyzed separately

## Citation

```bibtex
@misc{yarbrough2026hostmass,
  author       = {Yarbrough, Leslie},
  title        = {{Host-Mass Dependence of Planetary Near-Commensurability
                   Varies with Dynamical Order}},
  year         = 2026,
  doi          = {10.5281/zenodo.INSERT_DOI},
  publisher    = {Zenodo},
  note         = {Frozen NASA Exoplanet Archive catalog 2026-04-27}
}
```

## License

See LICENSE.
