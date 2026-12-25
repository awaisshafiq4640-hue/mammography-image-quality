
# Mammography Image Quality and X-ray Imaging Simulation

**Muhammad Awais Shafiq**

Master 2 PRIDI — University of Strasbourg, France

## Overview

This project presents a Python-based numerical investigation
of mammographic image formation, X-ray attenuation,
quantitative image quality, Monte Carlo photon transmission
and mathematical observer models.

The project explores the physical and computational principles
underlying X-ray imaging instrumentation and task-based
image quality assessment.

All experiments use synthetic data and controlled numerical
models.

## Objectives

- Model X-ray interactions with biological tissue.
- Simulate mammographic image formation.
- Evaluate the influence of photon statistics.
- Quantify image quality using SNR, CNR, MTF and NPS.
- Implement Monte Carlo photon transmission.
- Investigate synthetic lesion detectability using ROC analysis.
- Explore photon exposure and image quality optimization.

## Experimental Workflow

| Experiment | Description |
|---|---|
| 01 | X-ray attenuation simulation |
| 02 | Synthetic mammography phantom generation |
| 03 | Photon statistics and Poisson noise |
| 04 | SNR and CNR estimation |
| 05 | Modulation Transfer Function |
| 06 | Noise Power Spectrum |
| 07 | Monte Carlo photon transmission |
| 08 | Mathematical observer and ROC analysis |
| 09 | Exposure and image quality optimization |

## Selected Results

### 1. X-ray Attenuation

X-ray transmission through adipose and reference breast
tissue was simulated at photon energies of 15, 20 and 30 keV
using NIST mass attenuation coefficients.

The numerical model demonstrated the influence of photon
energy, tissue composition and thickness on transmission
and subject contrast.

![X-ray attenuation](results/01_Xray_Attenuation.png)

### 2. Synthetic Mammography Phantom

A heterogeneous numerical breast phantom was generated
with spatially varying tissue thickness and three spherical
higher-attenuation inserts of 2, 4 and 6 mm diameter.

![Mammography phantom](results/02_Mammography_Phantom.png)

### 3. Photon Statistics and Noise

Poisson photon statistics were used to simulate different
incident photon exposure levels.

| Incident photons/pixel | Projection RMSE |
|---:|---:|
| 1,000 | 0.1420 |
| 10,000 | 0.0442 |
| 100,000 | 0.0140 |

The measured noise reduction factor of approximately 10.14
agreed closely with the theoretical prediction of 10.

![Poisson noise](results/03_Poisson_Noise.png)

![Noise versus exposure](results/03_Noise_vs_Exposure.png)

### 4. Quantitative Image Quality

Signal-to-noise ratio and contrast-to-noise ratio were
evaluated using lesion and local background regions
of interest.

Approximate CNR values at an incident photon exposure
of 100,000 photons per pixel were:

| Lesion diameter | CNR |
|---|---:|
| 2 mm | 1.90 |
| 4 mm | 3.92 |
| 6 mm | 5.85 |

The analysis used the known synthetic lesion-free background
to isolate lesion contrast and estimate local quantum noise.

![SNR and CNR](results/04_SNR_CNR_Analysis.png)

### 5. Modulation Transfer Function

Spatial resolution was characterized using simulated
Edge Spread Functions, Line Spread Functions and
Fourier-based MTF analysis.

| Gaussian blur (mm) | Numerical MTF50 (lp/mm) |
|---:|---:|
| 0.075 | 2.497 |
| 0.150 | 1.249 |
| 0.300 | 0.625 |

The numerical results agreed closely with analytical
Gaussian MTF predictions.

![MTF analysis](results/05_MTF_Analysis.png)

### 6. Noise Power Spectrum

Two-dimensional and radially averaged NPS were calculated
using repeated uniform photon-counting simulations.

The implementation includes 64 independent realizations
per exposure condition and a Parseval consistency check
between spatial variance and integrated NPS.

![NPS analysis](results/06_NPS_Analysis.png)

### 7. Monte Carlo Photon Transmission

Photon first-interaction distances were sampled using
exponential probability distributions.

A total of 200,000 photon histories were simulated
for each material-energy combination.

The simulated uncollided photon transmission agreed
closely with the analytical Beer-Lambert law.

Statistical convergence followed the expected inverse
square-root dependence on photon sample size.

![Monte Carlo simulation](results/07_Monte_Carlo_Transport.png)

### 8. Mathematical Observer Models

A Poisson log-likelihood ratio observer was implemented
for a signal-known-exactly and background-known-exactly
binary lesion detection task.

Each condition included 1,000 lesion-present and
1,000 lesion-absent realizations.

Example AUC results for the 2 mm synthetic lesion:

| Incident photons/pixel | AUC |
|---:|---:|
| 100 | 0.664 |
| 300 | 0.760 |
| 1,000 | 0.918 |
| 10,000 | Approximately 1.000 |

These results characterize an idealized numerical observer,
not clinical diagnostic performance.

![Observer and ROC analysis](results/08_Observer_ROC.png)

### 9. Exposure Optimization

Theoretical quantum noise, CNR and observer performance
were combined to estimate the minimum simulated photon
exposure satisfying selected numerical image quality targets.

The analysis demonstrated that smaller lesions generally
required higher photon exposure to meet the same targets.

![Exposure optimization](results/09_Exposure_Optimization.png)

## Software Requirements

- Python
- NumPy
- SciPy
- Matplotlib
- pandas
- scikit-learn
- Jupyter Notebook

## How to Run

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Install the required Python packages:

   `pip install -r requirements.txt`

4. Start Jupyter Notebook:

   `jupyter notebook`

5. Open `Mammography_Image_Quality.ipynb`.
6. Execute Experiments 01 through 09 in order.

Figures and numerical data are generated in the
`results/` directory.

## Scientific Limitations

This project is a numerical proof of concept rather than
a clinical validation study.

The simulations assume simplified tissue models,
monoenergetic photons and idealized detector responses.

Scattered photon transport, realistic X-ray spectra,
electronic noise, absorbed dose and clinical anatomical
variability are not explicitly modelled.

The mathematical observer assumes known lesion location,
shape and background.

The exposure optimization uses illustrative numerical
targets and must not be interpreted as a recommendation
for clinical mammography exposure settings.

## Future Work

- Realistic polychromatic X-ray spectra.
- Detailed Geant4 photon transport simulations.
- Detector response and pixel aperture modelling.
- Experimental MTF, NPS and DQE measurements.
- Digital breast tomosynthesis reconstruction.
- Deep learning-based medical image reconstruction.
- Task-based image quality assessment with realistic backgrounds.

## References

1. NIST X-ray Mass Attenuation Coefficients:
   https://physics.nist.gov/PhysRefData/XrayMassCoef/

2. NIST Adipose Tissue (ICRU-44):
   https://physics.nist.gov/PhysRefData/XrayMassCoef/ComTab/adipose.html

3. NIST Breast Tissue (ICRU-44):
   https://physics.nist.gov/PhysRefData/XrayMassCoef/ComTab/breast.html

4. NIST Material Constants and Compositions:
   https://physics.nist.gov/PhysRefData/XrayMassCoef/tab2.html

## Related Projects

- [C-arm Geometric Calibration](https://github.com/awaisshafiq4640-hue/carm-geometric-calibration)

- [Ultrasound Shear-Wave Elastography](https://github.com/awaisshafiq4640-hue/ultrasound-shear-wave-elastography)

## Author

**Muhammad Awais Shafiq**

Master 2 PRIDI — Radiation Physics, Detector,
Instrumentation and Imaging

University of Strasbourg, France

Research interests: medical imaging, radiation physics,
scientific computing, image processing, artificial
intelligence and quantitative image quality assessment.

## License

MIT License.
