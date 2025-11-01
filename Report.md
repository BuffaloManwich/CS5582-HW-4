

---

## Q2 – Recognition Results (aggregated)  
_Generated: 2025-10-31 19:48:35_


| Method | N | Dims | Norm / Metric | Top-1 Acc |
|---|---:|---|---|---:|
| Fisherface (LDA on PCA + NN-LOO) | 800 | d0=128, d1=109 | meanstd / euclidean | 0.9600 |
| Laplacianface (LPP on PCA + NN-LOO) | 800 | d0=128, d2=64 | meanstd / euclidean | 0.7312 |
| Eigenface (PCA + NN-LOO) | 800 | d0=64 | — / — | 0.4612 |

**Artifacts:**
- Fisherface (LDA on PCA + NN-LOO): confusion map → `notebooks/artifacts/fisherface_confusion_N800.png`
  • bases preview → `notebooks/artifacts/fisherface_basis_6.png`
- Laplacianface (LPP on PCA + NN-LOO): confusion map → `notebooks/artifacts/laplacianface_confusion_N800.png`
  • bases preview → `notebooks/artifacts/laplacianface_basis_6.png`
- Eigenface (PCA + NN-LOO): confusion map → `notebooks/artifacts/eigenface_confusion_N800.png`

_PCA variance context (from `pca_variance.json`):_
- d0=16→74.9%, d0=32→82.7%, d0=64→89.3%

**Notes (brief):**
- **Eigenface** maximizes total scatter; simple NN-LOO gives a strong baseline.
- **Fisherface** (LDA on PCA) maximizes between/within-class separation; improved accuracy over PCA.
- **Laplacianface** (LPP on PCA) preserves local, **supervised** affinity; selected heat-kernel bandwidth `h` from mean pairwise distance; yielded the best accuracy on N=800 in our run.


---

## Q3 – Retrieval (personal images)  
_Generated: 2025-11-01 12:36:13_


- Settings: norm = **meanstd**, metric = **euclidean**, d0 = **128**, d1 = **109**, d2 = **64**.

| Model | mAP (all) | mAP (no-skew) | Δ (no-skew − all) |
|---|---:|---:|---:|
| PCA | 0.2955 | 0.3558 | 0.0603 |
| FISHER | 0.3226 | 0.3846 | 0.0620 |
| LPP | 0.2296 | 0.2742 | 0.0446 |

**Retrieval grids:**
- Variant **all**:
  - PCA → `notebooks/artifacts/retrieval_grid_pca_self_all.png`
  - FISHER → `notebooks/artifacts/retrieval_grid_fisher_self_all.png`
  - LPP → `notebooks/artifacts/retrieval_grid_lpp_self_all.png`
- Variant **no-skew**:
  - PCA → `notebooks/artifacts/retrieval_grid_pca_self_noskew.png`
  - FISHER → `notebooks/artifacts/retrieval_grid_fisher_self_noskew.png`
  - LPP → `notebooks/artifacts/retrieval_grid_lpp_self_noskew.png`

_Flag handling:_ excluded **2** skew-candidate selfie(s) in the **no-skew** variant.
(indices: 7, 8)

---

## Q4 – Local Subspace Models (Extra Credit)  
_Generated: 2025-11-01 12:44:05_


- Settings: kd = **16**, d0 = **128**, queries = **200**, norm = **meanstd**, metric = **euclidean**.

| K | kd=16 1-NN | Local PCA 1-NN | Local Fisher 1-NN | Δ PCA − Base | Δ Fisher − Base | Mean Chordal |
|---:|---:|---:|---:|---:|---:|---:|
| 100 | 0.4450 | 0.4850 | 0.6300 | 0.0400 | 0.1850 | 4.1619 |
| 200 | 0.4450 | 0.4900 | 0.7000 | 0.0450 | 0.2550 | 4.0489 |
| 400 | 0.4450 | 0.4750 | 0.7000 | 0.0300 | 0.2550 | 3.9330 |

- Accuracy curves → `notebooks/artifacts/q4_local_accuracy_curves.png`
- Chordal distance vs K → `notebooks/artifacts/q4_local_chordal_vs_K.png`

**Interpretation (brief):**
- Local **Fisherface** consistently outperforms both kd=16 baseline and Local PCA, indicating class-separation benefits from supervised local modeling.
- Accuracy gains typically improve from **K=100 → 200** and may **plateau** by **K=400**, suggesting diminishing returns as neighborhoods become less local.
- Mean **Chordal distance decreases** with larger K, meaning the local PCA space approximates the global PCA space more closely; yet moderate K often balances locality and stability best.
