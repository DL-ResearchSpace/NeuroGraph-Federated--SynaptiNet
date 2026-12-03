# SynaptiNet

Code for the paper:

> R. Kingsly Stephen and J. Faritha Banu. **SynaptiNet: Federated graph attention learning for privacy-preserving dementia classification from brain magnetic resonance imaging.** *Pattern Recognition Letters* (submitted).

SynaptiNet classifies dementia (CN vs. dementia) from structural brain MRI. A CNN encoder embeds 2-D slices, a graph attention network (GATv2) shares information across participants, and training runs federated (FedAvg / FedProx) with each dataset acting as one client. All splits are participant-level, grouped and stratified, so no participant appears in both training and test data.

## Repository contents

| File | What it is |
|---|---|
| `SynaptiNet.ipynb` | The full pipeline: data loading, splits, model, federated training, baselines, ablations, external ADNI test, tables and figures |
| `requirements.txt` | Python packages |
| `results/` | Outputs of the reported run (291 participants, 5 folds x 3 repeats): `run_manifest.json` (config, package versions, data hashes), `split_manifest.csv` (participant IDs of every split), per-split and summary results, figures |
| `LICENSE` | MIT |

## Data

The imaging data cannot be redistributed. Request access from the providers and place the files on your Google Drive:

- **OASIS-1, OASIS-2, OASIS-3**: https://sites.wustl.edu/oasisbrains/ (accept the data use agreement). OASIS-3 is downloaded inside the notebook through NITRC-IR (https://www.nitrc.org/ir/) with your own NITRC-IR account.
- **ADNI**: https://adni.loni.usc.edu (application required). Download the T1 MPRAGE DICOM series and the `All_Subjects_DXSUM.csv` diagnosis table.
- **Kaggle** (tabular mode only; screened and excluded from the image experiments): https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset, fetched automatically with `kagglehub`.

Expected Drive layout (edit the `PATHS` cell if yours differs):

```
MyDrive/OASIS_DATA/            OASIS-1 discs + oasis_cross-sectional.csv
MyDrive/OASIS2_DATA/           OAS2_RAW_PART1/2 + oasis_longitudinal_demographics.xlsx
MyDrive/OASIS3_DATA/           filled by the notebook
MyDrive/ADNI_DATA/             DICOM folders + All_Subjects_DXSUM.csv
```

## How to run

1. Open `SynaptiNet.ipynb` in Google Colab and choose a GPU runtime.
2. Run the first cell. It asks for your NITRC-IR username and password (for OASIS-3; press Enter to skip). Credentials are kept in memory only and never saved.
3. Use **Runtime > Run all**. Settings are in the `CFG` and `PATHS` cells. For a quick smoke test set `CFG["MODE"] = "synthetic_demo"`.
4. Results are written to `/content` and copied to `MyDrive/SynaptiNet_results/`.

To run locally instead of Colab: `pip install -r requirements.txt` and change the `/content/drive/MyDrive/...` paths in the `PATHS` cell.

## Reproducibility

Seed 42, deterministic training (`determinism_max_diff = 0.0` in `results/run_manifest.json`). `split_manifest.csv` lists the exact participants in every train, validation and test split.

## License

MIT, see `LICENSE`. The license covers the code only, not the OASIS, ADNI or Kaggle data, which remain under their providers' terms.
