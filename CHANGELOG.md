# Changelog

## v0.4.0 — 2026-12-08

- Separates gross harvested AGB, twigs and leaves left out of the kiln, and air-dried wood loaded. All three scenarios use a fixed excluded fraction of 0.124 derived from Table 5 of Chidumayo (1991).
- Applies the sampled charcoal mass yield to the loaded wood and records both wood and excluded residue in the annual results.
- Provides the three rerun 1,000-realization ensembles, updated figures and reference hashes. The same harvest and growth rules, five rasters and seed are used as in v0.3.0.
- Archives the source and results at [Zenodo](https://doi.org/10.5281/zenodo.24986666).

## v0.3.0 — 2026-09-19

- Provides the final five-raster Python workflow for the reference, conservative and intensive scenarios.
- Uses Mg/ha consistently for mapped AGB, carrying biomass and the minimum harvest threshold.
- Rejects physically invalid normal draws and records all accepted draws.
- Runs 1,000 Monte Carlo realizations per scenario for 2015–2086 with fixed seed 20260917.
- Regenerates manuscript input, scenario and workflow figures from the release package.
- Adds locked dependencies, cross-platform tests, input verification, exact reference-output hashes and fresh-clone instructions.
- Archives complete numerical outputs and figures with the tagged source at Zenodo DOI 10.5281/zenodo.22847506.
