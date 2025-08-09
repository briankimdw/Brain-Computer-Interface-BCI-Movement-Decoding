## Brain-Computer Interface (BCI) Movement Decoding

This project explores decoding human movement and motor imagery from BCI data using classical machine learning methods in Python. The main analysis is contained in the notebook `Project2.ipynb`.

### Repository Contents

- `Project2.ipynb`: Main notebook for data loading, exploration, modeling, and evaluation.
- `Project2.pdf`: Exported report/notebook for quick viewing.
- `Brain-Computer Interface Movement Decoding (1).pdf`: Background/reference reading.
- `BCIsensor_xy.csv`: 2D coordinates (x, y) of electrodes/sensors for spatial plots.
- `feaSubEImg_1.csv`, `feaSubEImg_2.csv`: Precomputed feature matrices for motor imagery (two sessions/blocks).
- `feaSubEOvert_1.csv`, `feaSubEOvert_2.csv`: Precomputed feature matrices for overt movement (two sessions/blocks).

Note: Exact feature definitions (e.g., bandpower, time–frequency statistics, CSP) are handled within `Project2.ipynb`.

### Setup

- Recommended Python: 3.9–3.11
- Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate  # macOS/Linux
# Windows (PowerShell): .venv\Scripts\Activate.ps1
```

- Install core dependencies:

```bash
pip install --upgrade pip
pip install jupyter numpy pandas scikit-learn matplotlib seaborn scipy
```

(Optional) For EEG/MEG utilities:

```bash
pip install mne
```

### How to Run

1. Launch Jupyter:

```bash
jupyter notebook
```

2. Open `Project2.ipynb`.
3. Run cells in order. Adjust any file paths if needed so they point to the CSVs in this folder.

### Data Notes

- `feaSubE*` CSVs are feature matrices where rows are trials/samples and columns are features. Labels (e.g., class) may be included as one or more columns and are parsed in the notebook.
- `BCIsensor_xy.csv` provides sensor coordinates useful for topographic or spatial visualizations.
- If file loading fails, confirm that your working directory is this project folder and filenames match exactly (macOS/Linux are case-sensitive).

### Reproducing Results

- Execute the notebook end-to-end to reproduce data exploration, model training (e.g., LDA, SVM, Logistic Regression, Random Forest), cross-validation, and visualizations (accuracy, confusion matrices, etc.).
- You can tune hyperparameters, change feature subsets, or adjust cross-validation folds to compare performance.

### Possible Extensions

- Try pipelines such as PCA → LDA or CSP → LDA/SVM.
- Compare performance between overt vs. imagery datasets.
- Visualize feature or channel importance using `BCIsensor_xy.csv`.
- Save trained models and metrics for later reuse.

### Troubleshooting

- Missing imports: `pip install <package>` and re-run the affected cell.
- No plots: ensure you are running in a notebook and using a supported backend (matplotlib inline).
- Path issues: check your working directory and ensure relative paths point to files in this folder.

### References

- Background reading: `Brain-Computer Interface Movement Decoding (1).pdf` (included).
- scikit-learn user guide: [https://scikit-learn.org/stable/user_guide.html](https://scikit-learn.org/stable/user_guide.html)
- (Optional) MNE-Python docs: [https://mne.tools/stable/index.html](https://mne.tools/stable/index.html)

### License and Usage

This project is intended for educational use. If reusing code or data, ensure proper attribution and permission as needed.
