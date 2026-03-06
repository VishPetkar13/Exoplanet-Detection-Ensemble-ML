# Data Directory

This folder holds input data files for the project. The lightcurve image datasets are **not committed to this repository** due to file size constraints — see the instructions below to obtain them.

---

## Required Files

### 1. `Kepler_data.xlsx`
CSV/Excel export from the NASA Exoplanet Archive containing confirmed exoplanet data.

**Download from:** https://exoplanetarchive.ipac.caltech.edu/  
**Tables needed:**
- Confirmed Planets (Kepler / TESS)
- Kepler False Positive Probabilities Table

---

### 2. `FP_names.xlsx`
Excel file with two columns:
- `TESS` — TIC star IDs for confirmed false positive signals
- `TESS_orbit` — Corresponding orbital periods (in days)

This file is used by `01_Lightkurve_generation_file.ipynb` to generate light curve images.

---

## Lightcurve Image Data (Google Drive)

The generated light curve images used for training and testing are hosted on Google Drive:

🔗 [Access Lightcurve Data on Google Drive](https://drive.google.com/drive/folders/1bHKSrFBcqKJlM1fjqJnrFaDe0S0o9z2M?usp=drive_link)

Download and place the folders as follows:

```
data/
└── lightcurves/
    ├── Training-70_30/
    │   ├── exoplanet/          ← ~444 confirmed exoplanet light curve images
    │   └── false_positive/     ← ~417 confirmed false positive images
    ├── Training-80_20/
    │   ├── exoplanet/
    │   └── false_positive/
    └── Test-30/
        ├── exoplanet/          ← Held-out test images (never seen during training)
        └── false_positive/
```

**Total dataset:** 634 confirmed exoplanet images + 596 false positive images  
**Sources:** Kepler, K2, and TESS missions via the NASA Exoplanet Archive
