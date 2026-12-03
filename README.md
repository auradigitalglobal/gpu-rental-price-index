# GPU rental price index (weekly medians)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24800321.svg)](https://doi.org/10.5281/zenodo.24800321)

Weekly rental prices for 44 data-center and consumer GPU models, in US dollars per GPU-hour, as medians across cloud providers. On-demand prices and 3-, 6- and 12-month reservations. Updated every Monday with the last complete week (Monday to Sunday).

Live table and charts: **https://auradigitalglobal.com/gpu-rental-prices/**

## Files

| File | What it holds |
|---|---|
| `data/latest.csv` | The most recent complete week |
| `data/gpu-rental-prices-weekly.csv` | All weeks published so far, one row per GPU, term and week |

Weeks in this release: 26 October 2026 to 29 November 2026 (5 weeks).

## Columns

| Column | Meaning |
|---|---|
| `week_start`, `week_end` | The week the row covers (Monday to Sunday) |
| `gpu` | GPU model as named by the source |
| `vram_gb` | GPU memory in GB |
| `power_w` | Rated board power in watts |
| `term` | `on_demand`, `res_3`, `res_6` or `res_12` (3-, 6- and 12-month reservations) |
| `median_usd_per_gpu_hour` | Median price across providers; each provider counts once |
| `min_usd_per_gpu_hour`, `max_usd_per_gpu_hour` | Lowest and highest price for the model in that week, as aggregated by the source |
| `providers` | Number of providers behind the median |
| `offerings` | Number of priced offerings behind the median |
| `source`, `license` | Attribution and licence of every row |

## Method

1. Daily listings come from the GetDeploying GPU rental price history.
2. For each GPU model, term and week, each provider's own median is taken first, then the median across providers, so a provider with many listings does not outweigh one with a single listing.
3. A model is included when at least 3 providers list it on demand. Reservation rows are kept when at least 2 providers list that term.
4. VRAM and board power are joined from the GetDeploying GPU models file.

These are advertised prices, not prices paid. They include listings that may be waitlisted or sold out at times, and they do not include storage, egress, interruptible or spot capacity.

## Source and licence

Data: [GetDeploying, GPU rental price history](https://getdeploying.com/dataset/gpu-prices), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Changes by Aura Digital: selection of GPU models and terms as described above, weekly medians across providers, and the joined VRAM and power columns.

This dataset is released under the same licence, **CC BY 4.0**. When you reuse it, credit GetDeploying as the source of the underlying data and Aura Digital for the weekly medians, and link to https://auradigitalglobal.com/gpu-rental-prices/.

## Citation

Cite the dataset with its DOI, which always points to the latest version: https://doi.org/10.5281/zenodo.24800321 (see also `CITATION.cff`).

## Maintainer

[Aura Digital EOOD](https://auradigitalglobal.com/), Sofia. Questions and corrections: office@auradigitalglobal.com.
