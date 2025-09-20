# ML Mini‑Projects: ANN & Image Processing

Curated from ANN and Image Processing coursework. Cleaned notebooks and reports; focuses on fundamentals and reproducibility.

## Contents
```
notebooks/
  ann_midterm.ipynb          # MLP on digits (sklearn)
  ann_final.ipynb            # Improved features + metrics
  image_processing.ipynb     # Basic CV pipeline (OpenCV + TF)
docs/
  reports/                    # Selected PDFs (midterm/final)
```

## Environment
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

`requirements.txt` (baseline):
```
numpy
pandas
matplotlib
scikit-learn
opencv-python
tensorflow>=2.10
```

## Reproducibility
- Fixed random seeds where applicable
- Clear train/val/test splits
- Metrics: accuracy, confusion matrix, learning curves

## Next
- [ ] Move data loading to utilities
- [ ] Export to ONNX / TF Lite (optional)
- [ ] Add experiments log (MLflow or CSV)
