<h1 align="center">Power Spectral Density (PSD) of Raw MEG/EEG Data</h1>

<p align="center">
  Computes the power spectral density of raw MEG/EEG data with Welch's method for each channel type, saves it as TSV tables and plots it.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.530"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.530-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Computes the power spectral density of raw MEG/EEG data with Welch's method for each channel type, saves it as TSV tables and plots it.**

Calls `Raw.compute_psd(method='welch')` separately for the EEG, gradiometer and magnetometer channels present in the data and converts the result to dB (EEG in µV²/Hz, gradiometers in (fT/cm)²/Hz, magnetometers in fT²/Hz). It saves one TSV table per channel type (channels × frequencies), a plot of these PSDs (`psd_computed.png`) and the MNE-Python PSD plot of all channels (`psd_mne.png`); `product.json` shows the two plots. Use it to inspect the spectrum of a continuous recording. It needs a continuous raw `.fif` recording with at least one EEG, gradiometer or magnetometer channel.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/psd` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.530](https://doi.org/10.25663/brainlife.app.530) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG recording (raw `.fif`). |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_grad` | `neuro/meeg/psd` (tags `psd`, `grad`, `raw`) | PSD of the gradiometers in dB (`psd.tsv`), written only if the data contain gradiometers. |
| `out_mag` | `neuro/meeg/psd` (tags `psd`, `mag`, `raw`) | PSD of the magnetometers in dB (`psd.tsv`), written only if the data contain magnetometers. |
| `out_eeg` | `neuro/meeg/psd` (tags `psd`, `eeg`, `raw`) | PSD of the EEG channels in dB (`psd.tsv`), written only if the data contain EEG channels. |
| `out_figs` | — | PSD plots: computed PSD per channel type (`psd_computed.png`) and MNE-Python PSD plot (`psd_mne.png`); not archived, shown in `product.json`. |

<details>
<summary><b>Parameters</b> (11)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `fmin` | number | `required` | Min frequency of interest (Hz). |
| `fmax` | number | `required` | Max frequency of interest (Hz). |
| `average` | boolean | `required` | `true` averages the Welch segments with the mean; `false` or blank passes `None` to MNE (unaggregated segments). |
| `tmin` | number | `required` | Start time (s) of the data used. Blank or 0 is passed as `None` (start of the recording). |
| `tmax` | number | `required` | End time (s) of the data used. Blank or 0 is passed as `None` (end of the recording). |
| `n_fft` | number | `required` | Length of the FFT used; must be >= `n_per_seg`. Segments are zero-padded if `n_fft` > `n_per_seg`. |
| `n_overlap` | number | `required` | Number of points of overlap between segments; MNE adjusts it to be <= `n_per_seg`. |
| `n_per_seg` | number | `required` | Length of each Welch segment. Blank or 0 is passed as `None`, which sets it equal to `n_fft`. |
| `window` | string | `required` | Windowing function, passed to MNE (see `scipy.signal.get_window()`), e.g. `hamming`. |
| `reject_by_annotation` | boolean | `required` | If `true`, annotated segments whose description begins with `bad` are omitted before the PSD is computed; if `false`, no rejection based on annotations is performed. |
| `proj` | boolean | `required` | Apply the SSP projection vectors to the data. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.530](https://doi.org/10.25663/brainlife.app.530).
2. Select the input `mne`: a `neuro/meeg/mne/raw` dataset from your project.
3. Set the frequency range `fmin` and `fmax` and, if needed, the Welch parameters (`n_fft`, `n_overlap`, `n_per_seg`, `window`), the time range (`tmin`, `tmax`), `average`, `reject_by_annotation` and `proj`.
4. Press **Execute**.
5. The PSD tables (`psd.tsv` in `out_grad`, `out_mag` and `out_eeg`) are saved to your project; the PSD plots (`out_figs`) are shown on the process page.

### Locally

You need Singularity/Apptainer, which pulls the image `brainlifemeeg/mne:1.12.1` named in `main`.

1. Clone the App with its `brainlife_utils` submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/psd.git
   cd psd
   ```

2. Create a `config.json` with the input path and the parameters:

   ```bash
   cat > config.json <<'EOF'
   {
       "mne": "/path/to/sub-01_task-example_raw.fif",
       "fmin": 0,
       "fmax": 40,
       "average": true,
       "tmin": null,
       "tmax": null,
       "n_fft": 2048,
       "n_overlap": 0,
       "n_per_seg": null,
       "window": "hamming",
       "reject_by_annotation": true,
       "proj": false
   }
   EOF
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The tables are written to `out_grad/`, `out_mag/` and `out_eeg/` (for the channel types present in the data), the plots to `out_figs/`, and `product.json` to the current directory.

## Configuration Parameters

The input path is the config key `mne` (a raw `.fif` file). The App reads every key below directly, so each must be present in `config.json` (an absent key raises a `KeyError`), and `load_config()` converts blank strings to `None` before use; the `config.json` shipped with the App holds example values, not defaults. Only `mne`, `fmin` and `fmax` are checked up front: if one of them is missing or blank, the App stops with an error message in `product.json`.

| key | type | default | description |
|---|---|---|---|
| `fmin` | number | `required` | Min frequency of interest (Hz). |
| `fmax` | number | `required` | Max frequency of interest (Hz). |
| `average` | boolean | `required` | `true` averages the Welch segments with the mean (MNE `average='mean'`); `false` or blank passes `None` to MNE (unaggregated segments). The App only tests whether the value is true or false, so any non-blank value, including the strings `median` or `None`, counts as `true`. Applies to the three per-channel-type PSDs. |
| `tmin` | number | `required` | Start time (s) of the data used. Blank or 0 is passed as `None` (start of the recording). |
| `tmax` | number | `required` | End time (s) of the data used. Blank or 0 is passed as `None` (end of the recording). |
| `n_fft` | number | `required` | Length of the FFT used; must be >= `n_per_seg`. Segments are zero-padded if `n_fft` > `n_per_seg`. If `n_per_seg` is `None`, `n_fft` must be <= the number of time points in the data. |
| `n_overlap` | number | `required` | Number of points of overlap between segments; MNE adjusts it to be <= `n_per_seg`. |
| `n_per_seg` | number | `required` | Length of each Welch segment. Blank or 0 is passed as `None`, which sets it equal to `n_fft`. Applies to the three per-channel-type PSDs. |
| `window` | string | `required` | Windowing function, passed to MNE (see `scipy.signal.get_window()`), e.g. `hamming`. |
| `reject_by_annotation` | boolean | `required` | If `true`, annotated segments whose description begins with `bad` are omitted before the PSD is computed; if `false`, no rejection based on annotations is performed. Applies to the three per-channel-type PSDs. |
| `proj` | boolean | `required` | Apply the SSP projection vectors to the data. |

## Technical Details

- The PSD is computed with `Raw.compute_psd(method='welch')` on a copy of the data restricted to one channel type at a time (EEG, gradiometers, magnetometers); channel types that are absent are skipped. The result is converted to dB (`10 * log10`) after scaling to µV²/Hz (EEG), (fT/cm)²/Hz (gradiometers) or fT²/Hz (magnetometers).
- Each `psd.tsv` has one row per channel (index `channels`) and one column per frequency (`freqs`, Hz); the values are in dB.
- `out_figs/psd_computed.png` plots the same PSD values as the tables, one panel per channel type present. `out_figs/psd_mne.png` is the PSD of all channels from `Raw.compute_psd(method='welch')` plotted with `Spectrum.plot` (dB, linear frequency axis); it uses `fmin`, `fmax`, `tmin`, `tmax`, `proj`, `n_fft`, `n_overlap` and `window`, but not `n_per_seg`, `reject_by_annotation` or `average`, for which MNE's defaults apply.

## Limitations

- Only EEG, gradiometer and magnetometer channels get a table and a panel in `psd_computed.png`; other channel types are not written to the tables.
- The data must contain at least one EEG, gradiometer or magnetometer channel.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Power Spectral Density (PSD) of Raw MEG/EEG Data. brainlife.io App. [doi:10.25663/brainlife.app.530](https://doi.org/10.25663/brainlife.app.530)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
