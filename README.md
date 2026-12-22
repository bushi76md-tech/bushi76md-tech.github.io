# IVF Oocyte Retrieval Predictor

Anonymous client-side research calculator estimating:
- **Retrieved oocytes**
- **Mature MII oocytes** (with maturity rate %)
- **2PN fertilized oocytes** (with fertilization rate %, excluding oocyte-freeze cycles)
- **80% prediction intervals (P10–P90)** calibrated via out-of-fold 2022–2025 residuals

Supports **RU / EN / HE (RTL)**, mobile-friendly layout, instant client-side inference, and zero server communication.

## Privacy & Safety
- **Zero patient data.** Only anonymous LightGBM tree weights (`model.json` / embedded in `index.html`) and aggregate validation metrics are published.
- No patient identifiers, records, dates, CSV, or SQLite files exist anywhere in this repository.
- *For research and educational use only — not a medical device.*

## Blind 2026 Validation
Trained on 2022–2025 fresh cycles (n=3771; 2PN excl. oocyte-freeze n=2751) and tested blindly on 2026:

| Outcome | N (2026) | MAE | R² | ±2 | ±3 | CI80 |
|---|---:|---:|---:|---:|---:|---:|
| Oocytes retrieved | 1574 | 3.63 | 0.694 | 45.0% | 59.7% | 79.5% |
| Mature MII | 1574 | 3.01 | 0.664 | 52.2% | 65.3% | 79.7% |
| 2PN fertilized | 1152 | 2.65 | 0.559 | 56.7% | 69.3% | 81.1% |

Pure-JS tree evaluation verified against Python LightGBM (`max diff < 5e-5`).