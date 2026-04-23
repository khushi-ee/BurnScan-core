# burnscan-core

Python pipeline for the AIIMS Paediatric Burns Analyser.

## Contents

| File | Purpose |
|---|---|
| `pipeline.py` | All analysis functions — exact Colab logic |
| `requirements.txt` | Python dependencies |

## Functions

```python
from pipeline import (
    block_average,          # identical to Colab version
    extract_features,       # BGR array in, (rgb, burn_mask, depth, texture) out
    run_full_pipeline,      # runs block_average on all 3 channels, returns grids
    overlay_grid_figure,    # identical rendering to Colab overlay_grid()
    classify_burn,          # heuristic degree + confidence + TBSA
    fig_to_png_bytes,       # matplotlib Figure → PNG bytes
    decode_image,           # raw uploaded bytes → BGR numpy array
)
```

## Pipeline (matches Colab exactly)

```
img_bgr (numpy array)
    │
    ▼  extract_features()
    ├── resize 256×256
    ├── BGR → RGB, HSV, LAB
    ├── burn_mask: A > mean_A + 0.8σ_A  AND  S > mean_S
    ├── morphological close (7×7)
    ├── depth   = L masked to burn region
    └── texture = LBP(P=8, R=1, uniform) masked, normalised 0–255
         │
         ▼  block_average(x, k)  [on all 3 channels]
    burn_r, depth_r, texture_r
         │
         ▼  overlay_grid_figure()
    3× matplotlib figures with yellow text labels (exact Colab look)
```

## Important notes on confidence & TBSA

**Confidence** is a rule-based heuristic score, not a statistical probability.
Once AIIMS provides labelled cases, replace `classify_burn()` with a trained model.

**TBSA** is a placeholder computed from image coverage fraction.
Accurate paediatric TBSA requires a Lund & Browder body diagram with age correction.

## Licence
Research prototype. Not validated for clinical use.
