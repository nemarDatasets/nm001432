[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001432-blue)](https://doi.org/10.82901/nemar.nm001432)

# Data for: Brain control of bimanual movement enabled by recurrent neural networks

## What this dataset is

This BIDS `ieeg` derivative dataset contains 13 research sessions of unimanual and bimanual dual-cursor control intracortical recordings from participant `sub-T5` enrolled in the BrainGate2 pilot clinical trial (NCT00912041), released on Dryad alongside Deo et al. (2024, *Scientific Reports*, doi:10.1038/s41598-024-51617-3).

## Source and license

- **Upstream source**: https://datadryad.org/dataset/doi:10.5061/dryad.sn02v6xbb (`doi:10.5061/dryad.sn02v6xbb`, version `7`)
- **License**: `CC0-1.0`
- **Companion publication**: Deo, D., Willett, F., Avansino, D., Hochberg, L., Henderson, J., & Shenoy, K. (2024). *Brain control of bimanual movement enabled by recurrent neural networks*. Scientific Reports, doi:10.1038/s41598-024-51617-3 (preprint: doi:10.1101/2023.04.21.537581).

## Converted vs. omitted upstream files

- **Converted**: All 13 session `.mat` files from `bimanualData.zip` (`ses-01`..`ses-13`) converted to continuous `50 Hz` `IEEE_FLOAT_32` BrainVision `ieeg` files (`acq-neural`: `192` Utah-array channels `UTAH001`-`UTAH192` of `-3.5*RMS` threshold crossings in 20 ms bins), 4-D dual-cursor and dual-target positions in companion `acq-kin` BrainVision `MISC` channels, and trial timing/effector conditions (`unimanual_right`, `unimanual_left`, `bimanual`) in `*_events.tsv`.
- **Omitted**: The original `bimanualData.zip` and `.mat` containers were omitted after conversion; calendar dates were replaced by sequential session IDs (`ses-01`..`ses-13`) with `acq_time=n/a`.

## Contents

- **Participants**: `1` (`sub-T5`; `age` and `sex` set to `n/a` in `participants.tsv`).
- **Sessions & recordings**: `13` sessions (`13` BrainVision recordings totaling **16.0908 hours**).
- **Channels**: `192` `SEEG`-typed Utah-array channels at `50 Hz`.

## Ethics

> This pilot clinical trial was approved under an Investigational Device Exemption (IDE) by the US Food and Drug Administration (Investigational Device Exemption #G090003). Permission was also granted by the Stanford University Institutional Review Board (protocol #20804) and the Mass General Brigham IRB (protocol #2009P000505).

Source: Deo et al. (2024), *Scientific Reports*, doi:10.1038/s41598-024-51617-3.
