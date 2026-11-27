# DUD-Net: NMR Spectral Denoising

Research code and accompanying data for the DUD-Net NMR spectral denoising study.

> **Release status:** research-code release / reproducibility package. The files in this repository are the files supplied with the release package, with documentation added. The training and evaluation scripts have not yet been refactored into a portable command-line package. In particular, some scripts still contain machine-specific absolute paths and imports from project modules that are not included here. See [REPRODUCIBILITY.md](REPRODUCIBILITY.md) before running them.

## Repository contents

```text
.
├── train/
│   ├── DUD.py
│   ├── DUD_uncertain.py
│   ├── train_DUD_20000SS.py
│   └── train_DUD_uncertain_20000SS.py
├── test/
│   ├── test_cal_0408.py
│   └── test_uncertain_cal_0418.py
├── data/
│   ├── mix_noise.mat
│   ├── mix_noise_N3_50reps.mat
│   ├── ISTNet_N3_50reps.mat
│   └── Peak_i_50reps_autoLabel_R2017a_range_SD_full.m
├── weights/
│   └── net_params_100_8192.pth
├── README.md
├── DATA_DICTIONARY.md
├── REPRODUCIBILITY.md
├── requirements.txt
├── .gitignore
└── LICENSE_STATUS.md
```

## Overview

DUD-Net is a deep-learning approach for denoising NMR spectra. The supplied Python code implements ISTA-Net-inspired networks, including a model variant that predicts an uncertainty-related output. The supplied MATLAB script performs peak-level evaluation over repeated model outputs, including TP, FP, FN, TPR/recall, precision, FDR, pooled statistics, confidence intervals, and weak-peak detection.

The included data contain 8192-point real-valued spectra and 50 repeated noise realizations / corresponding model outputs for the N3 condition. The exact variables and their array dimensions are documented in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

## Software requirements

A Python environment with PyTorch, NumPy, SciPy, h5py, Matplotlib, pandas, scikit-learn, openpyxl, and TensorBoard is needed by the supplied scripts. See [requirements.txt](requirements.txt).

The code was developed in a GPU-oriented environment. CUDA is optional only after adapting the scripts to use CPU-compatible device placement. The current training and testing scripts contain direct `.cuda()` calls and fixed GPU selections, so they are not currently device-agnostic.

## Data and checkpoint

- `data/`: MATLAB `.mat` files used in the supplied repeated-noise evaluation and related comparisons.
- `weights/`: supplied PyTorch state-dictionary checkpoint (`net_params_100_8192.pth`).

The checkpoint is provided as supplied. Its compatibility should be checked against the intended model class and software versions before use. The repository does not claim that every script can load this checkpoint without configuration changes.

## Getting started

1. Clone the repository.
2. Create and activate a Python environment.
3. Install dependencies: `pip install -r requirements.txt`.
4. Read [REPRODUCIBILITY.md](REPRODUCIBILITY.md) and update the data paths, model imports, checkpoint paths, and device settings for your environment.
5. Use [DATA_DICTIONARY.md](DATA_DICTIONARY.md) to identify the variables in each `.mat` file.

There is intentionally no one-line run command yet: the supplied scripts reference additional project modules and data paths that are not part of this archive. Do not interpret the scripts as a self-contained, turnkey reproduction workflow.

## Reproducibility and limitations

- The network input length is hard-coded as `8192` in the supplied model implementations.
- The scripts use absolute paths from the original development environment (for example, `/home/project/...`).
- The testing scripts import multiple model implementations and utilities from external project directories that are not included in this release.
- Training scripts expect additional training data and sampling / initialization matrices that are not included in the supplied archive.
- Some scripts select CUDA devices and call `.cuda()` directly.
- MATLAB evaluation requires the Signal Processing Toolbox for `findpeaks` (and may require compatible MATLAB table/statistics functionality for all reported analyses).

These limitations should be resolved or explicitly documented with the exact environment and commands before describing the repository as fully reproducible. See [REPRODUCIBILITY.md](REPRODUCIBILITY.md).

## Citation

If you use this code or data, please cite the associated DUD-Net publication:

> **[Add the final published article citation here: authors, title, journal, year, volume, pages, and DOI.]**

Please also cite any third-party methods or software whose code or concepts are used in your work.

## License

No license has been assigned in this release package. See [LICENSE_STATUS.md](LICENSE_STATUS.md). Until the authors select and add a license, standard copyright applies and reuse, redistribution, and modification permissions are not granted by default.

## Contact

For questions about the code or data, please contact the corresponding author of the associated publication.
