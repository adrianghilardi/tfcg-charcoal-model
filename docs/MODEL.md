# Python model specification

## Spatial inputs and domain

The five rasters in `data/InRaster` share a 557 × 696 grid in EPSG:32737 at 25 m cell size. One cell is 0.0625 ha. The loader checks alignment, north-up orientation and projected metre coordinates, and derives cell area from the supplied transform. The reserve is the valid footprint of `forest_reserve.tif`. The reporting domain is the intersection of that reserve with valid cells in `harvest_calendar_year.tif`: 4,214 cells or 263.375 ha. The reserve contains 52,789 cells or 3,299.3125 ha. The reporting domain begins with 17,420.8125 Mg of mapped air-dried AGB. The AGB raster and carrying biomass K are both in Mg/ha and are multiplied by cell area when expressed in Mg/cell. The larger valid calendar footprint includes 70 cells outside the reserve and must not be used as the reporting area.

The harvest calendar is used as supplied. Zero values are unscheduled. The first-rotation calendar schedules 3,548 reporting cells, or 221.75 ha. Water and slope rules leave 178.6875, 118.25 and 221.75 ha statically eligible under reference, conservative and intensive rules, respectively; an annual biomass threshold can further reduce harvest.

`dtem.tif` supplies elevation in metres. Slope is the maximum absolute gradient to the eight adjacent cells, converted to degrees. `rivers.tif` supplies non-null water cells; Euclidean distance to them is rounded down to integer metres before comparing it with the buffer. The 25 m grid is computational and does not establish the original observational resolution. Source acquisition and raster preparation remain to be documented by the authors.

## Annual update

The three configurations in `config/main_1000.json` simulate 2015–2086 in three 24-year rotations. Each year a cell is harvested only when its calendar year matches the year within that rotation, its water distance meets the buffer, its slope is at most the ceiling, and its pre-harvest biomass density meets the minimum threshold in Mg/ha. The code converts that density threshold to Mg/cell by multiplying by the raster cell area in hectares before comparing it with cell stock. Equality is allowed at the thresholds. A cell below the biomass threshold waits until its next scheduled rotation.

Let B be pre-harvest biomass in Mg per cell and ρ the retained proportion. An eligible cell contributes `H = (1−ρ)B` Mg of gross harvested air-dried AGB, including twigs and leaves. The live stock remaining in that cell is `ρB`. In other cells H is zero and the live stock remains B. The model multiplies biomass density and carrying biomass K (both Mg/ha) by the cell area in hectares to express both in Mg per cell. Annual growth is then applied to the post-harvest stock b using k = K × cell area:

```
0 < b < k:     B_next = k*b / (q*k + (1−q)*b)
b = 0 or b≥k: B_next = b
```

This is the one-year state update derived from the logistic biomass–age relation `b(a)=k/(1+c q^a)` with `0<q<1`; c cancels from the update. Smaller q implies faster growth. Zero biomass does not recruit, and stock above the sampled k is neither grown nor forcibly reduced. These boundary conditions require ecological evaluation. The model does not explicitly represent species, coppice, fire, grazing or stand structure.

Post-growth stock is summed over the reporting domain.

## Kiln feedstock and carbonization

For year *t*, let Hₜ be gross harvested AGB summed over the reporting cells after retention. The parameter *f* (`twig_leaf_fraction`) is the mass fraction of Hₜ in twigs and leaves. Kiln yield ηₜ is the annual draw `yield_pct / 100`. The mass balance in Mg for that year is

```text
Twig and leaf residue = f × Hₜ
Kiln feedstock        = (1 − f) × Hₜ
Potential charcoal    = ηₜ × (1 − f) × Hₜ
```

All three scenarios use a fixed *f* of **0.124**. Chidumayo (1991, table 5) estimated mean oven-dry masses of 78.36 Mg/ha of wood and 2.67 Mg/ha of leaves across five large plots in mature Zambian miombo. Of the wood, 70.97 Mg/ha was log wood. The study counted small stems (under 5 cm diameter at breast height) as twig wood and separated twig wood from larger stems at about 3 cm butt diameter. The twig-wood components amounted to 2.80 and 4.59 Mg/ha, respectively. The excluded fraction of whole aboveground mass was therefore `1 − 70.97 / (78.36 + 2.67) = 0.12415…`, rounded to 0.124 for the model. The same study found that suitable log wood made up less than half the wood mass in young coppice up to at least 12 years after felling. Applying the mature-stand fraction to young regrowth can therefore overestimate feedstock. [Chidumayo (1991), tables 5 and 7](https://doi.org/10.1016/0960-8524%2891%2990110-6)

The 2015 kiln survey in Kilosa, which included Ulaya Mbuyuni, weighed the wood producers selected and omitted leaves and very small branches. That protocol supports the component choice but provides no mass for the discarded material. Diameter choices also vary locally. A dry-miombo study in Iringa, Tanzania, reported that charcoal makers generally used wood down to a 5 cm top diameter. [Morgan-Brown and Samweli (2016), §§2.1–2.2](https://www.tfcg.org/wp-content/uploads/2018/05/MJUMITA-Charcoal-Kiln-Study-2015-FINAL.pdf) · [Mwakalukwa et al. (2014), §2.2](https://doi.org/10.1155/2014/531256)

The executable model applies the published oven-dry component fraction to air-dried AGB as a regional proxy. This assumes a similar residual moisture content across the wood and excluded components. The Monte Carlo intervals condition on this fixed fraction. The Kilosa study calculated yield per unit of oven-dry input wood, so comparison with observed charcoal requires a common wood moisture basis. The model uses the configured yields directly on air-dried feedstock. [Morgan-Brown and Samweli (2016), §§2.3–2.4](https://www.tfcg.org/wp-content/uploads/2018/05/MJUMITA-Charcoal-Kiln-Study-2015-FINAL.pdf)

## Sampling and outputs

Each scenario has 1,000 realizations. K and q are drawn once per realization, shared by all cells and years; kiln yield is drawn independently each year. Independent NumPy PCG64 child streams use seed 20260917. Normal draws are rejected unless K>0, 0<q<1 and 0<yield<100%. Configured means and SDs describe normals before rejection. In the intensive scenario the accepted q mean is approximately 0.904, below its nominal 0.95. Initial-map uncertainty and correlations are not sampled.

The three scenarios vary harvest rules, biological assumptions and kiln yield together. The author-supplied scenario settings and the shared literature-derived exclusion fraction are specified in `config/main_1000.json`.

| Scenario | K (Mg/ha), mean ± SD | q, mean ± SD | Water buffer (m) | Maximum slope (°) | Minimum biomass (Mg/ha) | Retained biomass (%) | Twigs and leaves (% of gross harvest) | Kiln yield (%), mean ± SD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Reference | 90 ± 9 | 0.82 ± 0.082 | 50 | 15 | 1 | 10 | 12.4 | 19.4 ± 4.52 |
| Conservative | 100 ± 10 | 0.75 ± 0.075 | 100 | 10 | 3 | 20 | 12.4 | 23 ± 2.66 |
| Intensive | 80 ± 8 | 0.95 ± 0.095 | 0 | 90 | 0 | 1 | 12.4 | 18.2 ± 5.18 |

The 0.82/0.95/0.75 values are the dimensionless annual multiplier q in the logistic-age equation. Because r = −ln(q) for a one-year step, the lower conservative q corresponds to faster growth. Each scenario uses 1,000 realizations and the same fixed initial AGB map.

`results.npz` stores yearly post-growth standing biomass, gross harvested AGB and potential charcoal, plus diagnostics and every parameter draw. In `annual_results.csv`, `kiln_feedstock_mg` and `twig_leaf_residue_mg` sum to `harvest_mg`. Stocks are in Mg and flows in Mg/year. Rotation summaries average each realization's 24 yearly values and then summarize across realizations. The 2.5th and 97.5th percentiles are conditional simulation ranges, not confidence intervals for measured production. Raster inputs, configurations, source code, unit tests, numerical results and figure scripts support computational reproduction from the analytical rasters. Independent field validation and upstream raster reconstruction remain outside this release.
