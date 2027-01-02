# Estimating Galaxy Redshifts from Colours with Machine Learning

Khadijah Al-Salem 2026

## Problem

Measuring a galaxy's redshift precisely requires a spectrum, which is slow to obtain. This project tests how well redshift can be estimated from brightness in five filters (u, g, r, i, z) instead.

## Data

- 8,327 galaxies from the Sloan Digital Sky Survey (SDSS) with spectroscopic redshifts between 0.01 and 0.5.
- My first query returned 5,000 galaxies, all at redshift 0.010–0.026. A plot revealed this sampling bias, so I replaced the sample by selecting the same four fibre numbers (100–103) from every observation.

## Method

- **Inputs:** four colours (u−g, g−r, r−i, i−z) and r-band magnitude.
- **Model:** Random Forest regression (scikit-learn, 200 trees).
- **Test:** trained on 80% of galaxies and tested on the remaining 20%, then checked with 5-fold cross-validation (100 trees).

## Results

| Input | Mean absolute error (test set) |
|---|---|
| Baseline: always predict the mean | 0.1314 |
| g−r only | 0.0616 |
| g−r and r−i | 0.0359 |
| All colours and r magnitude | **0.0253** |

- **One colour is not enough.** Beyond a redshift of about 0.35, g−r stops changing much. A likely reason is that the 4000 Å break moves from the g filter into the r filter, where r−i becomes more informative.
- 5-fold cross-validation gives an error of 0.0237 ± 0.0010.
- Scatter (NMAD) is 0.0194, and 7.4% of test galaxies are outliers (|Δz| / (1 + z) > 0.05).
- Keeping only galaxies with the SDSS `clean = 1` photometry flag (7,038 galaxies) gave 0.0233 ± 0.0006. The difference is smaller than the variation between folds, so it is not a clear improvement.

## Limitations

- The model cannot predict beyond the highest redshift it was trained on, and it underestimates redshift between 0.4 and 0.5 (mean error −0.022).
- It overfits to some degree: the training error is 0.0086, against 0.0253 on the test set.
- The sample contains only galaxies with SDSS spectra, so performance on fainter galaxies may be worse.
- Magnitudes were not corrected for dust in the Milky Way.

## How to run

Open the notebook in Google Colab and choose **Run all**. It downloads the data through `astroquery`.

## Acknowledgements

Data: Sloan Digital Sky Survey (www.sdss.org).
I built this as a learning project with coding help from an AI assistant (Claude). I ran the analysis and interpreted the results.
