# BioSignal Studio

**Physiological signal analysis and visualization | Python research workspace**

BioSignal Studio is a local application for transforming patient-monitoring measurements into interactive charts, descriptive statistics and reusable data exports. It combines a graphical interface with a standalone Python command-line workflow for voltage CSV files.

## Dashboard

![BioSignal Studio dashboard](dashboard.png)

## Features

- CSV and Excel input with configurable patient, time and measurement column mapping.
- Pandas-based cleaning, invalid-row removal, duplicate removal and data quality reporting.
- Elapsed-time and UTC timestamp support.
- Signal presets for ECG, EEG, EMG, EOG, EDA/GSR, PPG, blood pressure, heart rate, oxygen saturation, temperature and custom measurements.
- Compatible physical-unit conversions; uncalibrated optical or ADC measurements require external calibration.
- Interactive patient time series, histograms, box plots, overlaid and stacked comparisons.
- User-supplied upper and lower limits, highlighted out-of-range readings and per-patient counts and percentages.
- Patient-level descriptive statistics and cleaned-data exports.
- High-resolution patient time-series PNG (3600 × 1650 pixels, 300 DPI), vector SVG and batch ZIP export options.
- Local processing without external APIs.

## Threshold visualization

![Illustrative ECG threshold analysis](threshold-analysis.png)

In the demonstrated synthetic ECG example, 3,600 readings across three simulated patients were analyzed using illustrative limits of −0.3 and +0.3 mV. The dashboard reports 138 readings above the upper limit (3.83%), with 46 per patient and none below the lower limit. These counts describe individual samples, not clinical events or diagnoses.

## Statistics and exports

![Patient statistics and export options](export-options.png)

![Chart selection](chart-options.png)

![Cleaned CSV opened in Numbers](cleaned-data.png)

## Technology stack

Python 3.12 · pandas · NumPy · Streamlit · Plotly · Matplotlib · openpyxl

## Implementation and verification

The project includes reusable analysis functions, a standalone command-line script, synthetic samples and automated tests. The screenshots show the V4 application running locally in Firefox on an Intel Mac with macOS Big Sur. The demonstrated workflow includes synthetic ECG analysis, threshold highlighting, patient statistics and cleaned CSV export. Additional input formats, chart modes and batch exports require further end-to-end verification on the target environment.

## Scope and limitations

This is an independent research and visualization prototype, not a medical diagnostic device. All displayed patient data are synthetic. Signal presets are illustrative and are not validated physiological simulations. Clinical limits must be supplied and validated by qualified users for the actual measurement context. No clinical interpretation or universal clinical thresholds are provided.

## Repository scope

This public repository showcases the application and its interface. Implementation source code is maintained separately and is not included in this showcase.
