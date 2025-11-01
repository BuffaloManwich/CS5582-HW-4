# CS5582 HW4 — Subspace Methods (Eigenface / Fisherface / Laplacianface), Retrieval, and Local Models

**Repo:** `CS5582-HW-4`  ·  **Student Remote:** `git@github.com-student:BuffaloManwich/CS5582-HW-4.git` (branch: `main`)

## System & Paths
- Activate venv: `source ~/venvs/core-rag/bin/activate`
- Project root: `~/projects/cv-hw4/`
- Notebooks: `~/projects/cv-hw4/notebooks/`
- Artifacts: `~/projects/cv-hw4/notebooks/artifacts/`
- Dataset (MAT): `~/projects/cv-hw4/data/faces-ids-n6680-m417-20x20.mat`
- Personal photos (raw → processed): `~/projects/cv-hw4/data/imgs/big/` → `~/projects/cv-hw4/data/imgs/small/`

> **Note:** Folder is `data/imgs/…` (not `data/images/…`). Commands below use `imgs`.

## Deliverables
- **Notebook:** `notebooks/CS5582_HW4.ipynb` (rename if needed from your working file).
- **Report:** `Report.md` (auto-appended sections for Q2, Q3, Q4).
- **Repo files:** `README.md`, `.gitignore`, `requirements.txt`.
- **Artifacts:** under `notebooks/artifacts/` (plots, CSV/JSON, overlays, grids).

## How to Reproduce
1. Open `notebooks/CS5582_HW4.ipynb` and run cells in order:
   - Step 1: Env & Dataset Probe
   - Step 3A/B/C: Subspaces (PCA / Fisher / LPP) + recognition
   - Step 4: Aggregate results → `Report.md`
   - Step 5A: Retrieval scaffold (dataset placeholders)
   - Step 5B (Cell 9 & 9.5): Personal images → 20×20, quality flags, mAP (all vs no-skew)
   - Step 5C: Append Q3 to `Report.md`
   - Step 6 / 6.5 (Q4): Local models (kd=16 KNN, Local PCA/Fisher) + report section
2. Artifacts are saved to `notebooks/artifacts/` and referenced from `Report.md`.

## Results (summary)

### Q2 — Recognition (NN-LOO on first N=800)
| Method | N | Dims | Norm / Metric | Top-1 Acc |
|---|---:|---|---|---:|
| Fisherface (LDA on PCA + NN-LOO) | 800 | d0=128, d1=109 | meanstd / euclidean | 0.9600 |
| Laplacianface (LPP on PCA + NN-LOO) | 800 | d0=128, d2=64 | meanstd / euclidean | 0.7312 |
| Eigenface (PCA + NN-LOO) | 800 | d0=64 | None / None | 0.4612 |

### Q3 — Retrieval with Personal Images (mAP)
| Model | mAP (all) | mAP (no-skew) | Δ (no-skew − all) |
|---|---:|---:|---:|
| PCA | 0.2955 | 0.3558 | 0.0603 |
| FISHER | 0.3226 | 0.3846 | 0.0620 |
| LPP | 0.2296 | 0.2742 | 0.0446 |

### Q4 — Local Subspace Models (Accuracy vs K, kd=16 baseline)
| K | kd=16 1-NN | Local PCA 1-NN | Local Fisher 1-NN | Δ PCA − Base | Δ Fisher − Base | Mean Chordal |
|---:|---:|---:|---:|---:|---:|---:|
| 100 | 0.4450 | 0.4850 | 0.6300 | 0.0400 | 0.1850 | 4.1619 |
| 200 | 0.4450 | 0.4900 | 0.7000 | 0.0450 | 0.2550 | 4.0489 |
| 400 | 0.4450 | 0.4750 | 0.7000 | 0.0300 | 0.2550 | 3.9330 |

Full details, plots, and tables are in **`Report.md`**; all source CSV/JSON are in `notebooks/artifacts/`.

## Repo Layout
```
cv-hw4/
├─ README.md
├─ Report.md
├─ requirements.txt
├─ .gitignore
├─ data/
│  ├─ faces-ids-n6680-m417-20x20.mat
│  └─ imgs/
│     ├─ big/        # raw personal photos (ignored)
│     └─ small/      # processed 20×20 grayscale (tracked)
└─ notebooks/
   ├─ CS5582_HW4.ipynb
   └─ artifacts/     # plots, csv/json, npz, grids, confusion maps
```

## Notes
- Keep **raw** photos in `data/imgs/big/` out of Git; the processed 20×20 images in `data/imgs/small/` are tracked.
- If `.mat` is large for your quota, optionally use **Git LFS**: `git lfs track "*.mat"`.

---

© 2025 — CS5582 Homework 4 (Subspace Methods). This project includes academic materials for grading purposes.
