# EEG Mini Project: Kaggle Run Guide

## Notebooks

- `eeg-preprocessing.ipynb` — creates cleaned Oddball EEG epochs from the raw BrainVision recordings.
- `eeg-ml.ipynb` — runs the four classical feature strategies and six ML classifiers.
- `eeg-ml-oof.ipynb` — Experiment 7 uses five-fold stacking grouped by participant to combine out-of-fold (OOF) scores from Advanced-31, ERP-127-PCA, and xDAWN-Riemannian.
- `eeg-dl.ipynb` — runs the EEGNet weighted-loss experiments.
- `eeg-dl-31channels.ipynb` — EEGNet ablation with 31 predefined channels and the full −200 to +800 ms epoch.
- `eeg-dl-positive.ipynb` — EEGNet ablation with all 127 channels and a +200 to +700 ms window.
- `eeg-dl-positive-31channels.ipynb` — EEGNet ablation with 31 predefined channels and a +200 to +700 ms window.
- `eeg-visualize.ipynb` — creates report figures from the preprocessed EEG and saved ML/DL outputs.

## Kaggle datasets

Three public Kaggle datasets are used when the full pipeline is run.

| Purpose | Kaggle dataset | Kaggle CLI command |
|---|---|---|
| Raw recordings; needed only for preprocessing | [`nqt29072006/oddball`](https://www.kaggle.com/datasets/nqt29072006/oddball) | `kaggle datasets download -d nqt29072006/oddball --unzip` |
| Preprocessed EEG epochs; needed by ML, DL, and visualization | [`truongngq/eeg-preprocessing`](https://www.kaggle.com/datasets/truongngq/eeg-preprocessing) | `kaggle datasets download -d truongngq/eeg-preprocessing --unzip` |
| Saved EEGNet checkpoints and ML artifacts; needed by visualization | [`kaggleclone001/eeg-ai-models-ckpts`](https://www.kaggle.com/datasets/kaggleclone001/eeg-ai-models-ckpts) | `kaggle datasets download -d kaggleclone001/eeg-ai-models-ckpts --unzip` |

The first dataset is not needed when running only ML, DL, or visualization. The two datasets below are enough in that case:

- `truongngq/eeg-preprocessing`
- `kaggleclone001/eeg-ai-models-ckpts`

## Running on Kaggle

1. Create a Kaggle notebook and upload one notebook from this folder.
2. Use **Add Input** to attach the required public dataset(s).
3. Check the path variables at the top of the notebook. The notebooks use these paths:

```python
# eeg-preprocessing.ipynb
DATA_ROOT = Path("/kaggle/input/datasets/nqt29072006/oddball")

# eeg-ml.ipynb and eeg-dl.ipynb
DATA_ROOT = Path("/kaggle/input/datasets/truongngq/eeg-preprocessing/EEG")

# eeg-visualize.ipynb
PREPROCESSED_ROOT = Path("/kaggle/input/datasets/truongngq/eeg-preprocessing/EEG")
ARTIFACT_INPUT_ROOT = Path("/kaggle/input/datasets/kaggleclone001/eeg-ai-models-ckpts")
```

Kaggle may mount an input dataset under a shorter folder name such as `/kaggle/input/oddball`. If so, change only the corresponding path variable before running.

4. Run notebook cells from top to bottom. Do not run later cells before the data-loading/configuration cells.

## Recommended order

### 1. Preprocessing

Run `eeg-preprocessing.ipynb` only when raw BrainVision data need to be processed again. It creates one NPZ file per participant. The output must be published as a Kaggle dataset or attached to later notebooks as the preprocessed EEG input.

### 2. Classical ML

Attach `truongngq/eeg-preprocessing` and run `eeg-ml.ipynb`. It writes:

```text
/kaggle/working/ml_unified_artifacts/
    checkpoints/
    metadata/
    predictions/
    tables/
```

The final cell creates `ml_unified_artifacts.zip` for download or publication as a Kaggle dataset.

### 3. Deep learning

Attach `truongngq/eeg-preprocessing` and run `eeg-dl.ipynb` with GPU enabled. It saves EEGNet checkpoints under:

```text
/kaggle/working/checkpoints_braindecode/
```

The final cell creates `checkpoints_braindecode.zip`.

### 4. Visualization

Attach both `truongngq/eeg-preprocessing` and `kaggleclone001/eeg-ai-models-ckpts`, then run `eeg-visualize.ipynb`. Figures are saved to:

```text
/kaggle/working/eeg_report_figures/
```

The visualization notebook reads saved predictions/checkpoints. It does not retrain the ML or DL models.
