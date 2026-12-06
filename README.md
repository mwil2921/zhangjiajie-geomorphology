# Zhangjiajie sandstone towers: vertical cross-section morphometry

Code for measuring vertical cross-sections of sandstone towers in Zhangjiajie UNESCO Global Geopark, China, from UAV-based photogrammetric point clouds. The code supports the chapter "3D Geospatial Approaches for Geoheritage Documentation and Analysis: A Case Study from Zhangjiajie UNESCO Global Geopark, China" (Chen, Williams and Li).

- Code: this repository, at https://github.com/mwil2921/zhangjiajie-geomorphology. A Zenodo archive with a DOI will be added once it is issued.
- Supplementary Metashape processing reports: Zenodo, https://doi.org/[reports DOI].
- Point clouds (including the segmented tower models): available from the corresponding author on reasonable request.

This repository does not include the point clouds. Rerunning the analysis requires them, which are available on request (see *Data*).

## 1. Requirements

| Item | Requirement |
|---|---|
| Python | 3.12 (the results were produced with 3.12) |
| Packages | See `requirements.txt`: laspy, lazrs, numpy, pandas, scipy, matplotlib, PyYAML, pytest |
| Operating system | Windows (commands below use Windows paths). Not tested on Linux or macOS |

Create an environment and install the packages:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## 2. Data

The point clouds are not included in this repository, and the LAS files are not provided. Request them from the corresponding author, as described in the data availability statement. The analysis expects four segmented tower clouds (J_T01, J_T02, Q_T01 and Y_T01) at the paths set in `sensitivity_analysis/sensitivity_config.yaml`.

## 3. Running the analysis

Run every command from the repository root. The steps run in order.

```bash
python sensitivity_analysis\sensitivity_analysis.py baseline
python sensitivity_analysis\run_sensitivity.py all
python sensitivity_analysis\make_figures.py
```

To run one phase at a time, replace `all` with `thickness`, `pointcount`, `coverage`, `azimuth`, `rockbase` or `crosstower`.

Run the geometry tests first, as a check on the installation:

```bash
python -m pytest sensitivity_analysis\tests
```

Each command writes its outputs to `sensitivity_analysis/results/` and `sensitivity_analysis/figures/`, and logs to `sensitivity_analysis/logs/run_log.jsonl`. Cached point-cloud arrays go to `sensitivity_analysis/cache/`; these can be deleted and regenerated.

## 4. Method summary

- **Bands.** Each cloud is sliced into horizontal bands by actual Z elevation. The default band thickness is 2 m, with sensitivity runs at 1 m and 5 m.
- **Envelope area.** The convex hull of the sampled points in each band. This is a sampled-surface envelope, not solid rock area, and must not be used for volume or mass.
- **Elongation and azimuth.** Taken from the polygon second moments of the hull, with the origin moved to the vertex mean. Azimuth is the axial direction of the major axis, from 0 to 180 degrees clockwise from north.
- **Angular coverage.** The number of occupied 10-degree sectors around the centroid.
- **Representative sections.** At least 1,000 points, at least 180 degrees of angular coverage, and a single object component. For J_T02, the lower edge must sit at or above the visual base of 888 m.

The full methods, criteria and results are in `sensitivity_analysis/sensitivity_analysis_report.md`. 
The random seed is fixed at 42. Subsampling uses 100 seeded replicates per setting.

## 5. Repository layout

| Folder or file | Contents |
|---|---|
| `sensitivity_analysis/` | Sensitivity analysis: morphometry functions, phases, figures, tests, configuration and report |
| `sensitivity_analysis/results/` | CSV outputs |
| `sensitivity_analysis/figures/` | Figures as PNG (300 dpi) and PDF |
| `config/` | Tower configuration (`default.yaml`) and tower list (`towers.csv`) |

## 6. Checking the results

The results in `sensitivity_analysis/results/` were produced by this code from the original point clouds. To check them, run the analysis in a copy of the repository with the point clouds in place, then compare each CSV in the new `results/` folder with the committed copy. The baseline outputs (`baseline_measurements.csv` and `dataset_inventory.csv`) match exactly. The PNG figures are byte-identical to the committed versions.

## 7. Known issues

- The leave-one-tower-out check (median rule) fails in two of four folds (Q_T01 and Y_T01 held out, value selected 200). See section 6 of the report.
- `sensitivity_analysis/results/rock_base_sensitivity.csv` uses the visual references. The original cloud-minimum values are in the column `reference_cloud_min_m`.
- The lowest representative band for J_T02 (882 m) lies below the visual base (888 m). It is retained in the analysis; section 8 of the report discusses it.
- The cross-tower and leave-one-tower-out checks cover the point-count parameter only.
- The vegetation filter is a manual clipping step. The excess-green rule is used only for rock-base detection. No all-points versus rock-only comparison has been done for the morphometry.
- Accuracy has been checked against one visual reference only (J_T01). Stability of the measurements is not the same as accuracy.

## 8. Licence

Code: MIT License, see `LICENSE`. The point clouds are not included in this repository.
