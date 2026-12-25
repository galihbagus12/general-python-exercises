# General Python Exercises

![Project banner](assets/banner.svg)

General exercises: Pandas, ObsPy, online seismology, and visualization.

**Project status:** RUNNABLE

## How to run

```bash
# from this repository root
jupyter notebook
```

## Special dependencies

Use `requirements.txt` in the repository root.

## Data

| File | Status |
|---|---|
| `data gempa pulau mindanao 2016.xlsx` | PRESENT |
| `vote_data.csv` | PRESENT |
| `eg_data_continuity.pdf` | PRESENT |
| `eg_station_list.csv` | PRESENT |
| `dataset_1001.csv` | PRESENT |
| `data-mikrotremor-kab-pacitan.csv` | PRESENT |

See `DATA_MANIFEST.md` for original paths and next actions.

## Notebooks

| Notebook | Status | Notes |
|---|---|---|
| `earthquake_mindanao_2016_analysis.ipynb` | RUNNABLE |  |
| `matplotlib_basics.ipynb` | RUNNABLE |  |
| `obspy_eg_data_continuity.ipynb` | RUNNABLE |  |
| `obspy_iris_seismic_query.ipynb` | RUNNABLE |  |
| `obspy_quarry_blast_bucksport.ipynb` | RUNNABLE | Live FDSN download — internet required |
| `obspy_raspberry_shake_florence.ipynb` | RUNNABLE | Live FDSN download — internet required |
| `pandas_dataset_1001_basics.ipynb` | RUNNABLE |  |
| `pandas_dataset_1001_exploration.ipynb` | RUNNABLE |  |
| `pandas_stacked_charts.ipynb` | RUNNABLE |  |
| `plotly_microtremor_interpolation.ipynb` | RUNNABLE |  |
| `seismic_acquisition_parameters.ipynb` | RUNNABLE |  |
| `seismic_receiver_acquisition_layout.ipynb` | RUNNABLE |  |
| `sklearn_gaussian_process.ipynb` | RUNNABLE |  |
| `turtle_flower_drawing.ipynb` | RUNNABLE |  |
| `turtle_line_drawing.ipynb` | RUNNABLE |  |
| `welllog_random_correlation.ipynb` | RUNNABLE |  |

## Generated figures

![Survival rate grouped by passenger class and sex.](assets/figures/dataset_1001_survival_rate.png)

*Survival rate grouped by passenger class and sex. Source: `dataset_1001.csv`.*

![SYNTHETIC earthquake catalog for the Mindanao notebook.](assets/figures/synthetic_mindanao_catalog.png)

*SYNTHETIC earthquake catalog for the Mindanao notebook. Source: `synthetic demo data (tools/make_synthetic_data.py)`.*


## Notes

- Notebook outputs were cleared to keep the repository small; rerun a notebook to regenerate plots.

- **SYNTHETIC demo data:** some datasets here are generated synthetically (fixed seed 2026) 
  for teaching and reproducibility; they are not real field measurements.

- `obspy_iris_seismic_query.ipynb`, `obspy_quarry_blast_bucksport.ipynb`, and 
  `obspy_raspberry_shake_florence.ipynb` fetch waveforms from FDSN web services (internet required). 
Turtle notebooks require an interactive display.
