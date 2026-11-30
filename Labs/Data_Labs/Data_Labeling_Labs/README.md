# Data Labeling with Snorkel

Labeling training data by hand is slow and expensive. [Snorkel](https://www.snorkel.org/) replaces much of that work with **weak supervision**: you write simple heuristic rules (labeling functions), and Snorkel combines their noisy, conflicting votes into training labels.

This lab uses a YouTube comment spam-classification task. Notebooks 01–03 are the official Snorkel tutorials. Notebook 04 is an extension that tests *when and why* weak supervision works, rather than only running the tutorial pipeline.

## Notebooks

| Notebook | What it does |
|---|---|
| `01_spam_tutorial.ipynb` | Writes labeling functions (LFs), combines them with a LabelModel, and trains a spam classifier on the resulting labels. |
| `02_spam_data_augmentation_tutorial.ipynb` | Writes transformation functions to create augmented training examples and compares an LSTM trained with and without them. |
| `03_spam_data_slicing_tutorial.ipynb` | Defines slicing functions to measure performance on important data subsets and trains a slice-aware model. |
| `04_lf_ablation_and_label_efficiency.ipynb` | **Extension:** LF ablation study, new LFs (including author metadata), and a measurement of how many hand labels Snorkel is worth. |

## Setup (Windows, PowerShell)

Requires **Python 3.10 or 3.11**. TensorFlow 2.15, which the notebooks need, does not support 3.12+.

```powershell
cd Data_Labeling_Labs
py -3.10 -m venv .venv
.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install "tensorflow==2.15.*"        # install first: newer TensorFlow (Keras 3) breaks notebook 02 and utils.py
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

On macOS/Linux, use `python3.10 -m venv .venv` and `source .venv/bin/activate` instead.

If PowerShell blocks the activation script, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` first.

Verify the install:

```powershell
python -c "import tensorflow as tf, snorkel, spacy; print(tf.__version__, snorkel.__version__); spacy.load('en_core_web_sm')"
```

This should print `2.15.1 0.9.9` with no errors.

### Jupyter kernel

Register the virtual environment as a kernel so VS Code or Jupyter can find it:

```powershell
python -m ipykernel install --user --name data-labeling --display-name "Python (data-labeling)"
```

In VS Code: open the `Data_Labeling_Labs` folder, open a notebook, and choose **Select Kernel → Jupyter Kernel → Python (data-labeling)**.

> The notebooks load data with the relative path `data/Youtube*.csv`, so always open or launch them from the `Data_Labeling_Labs` folder.

## Running notebook 04

1. Open `04_lf_ablation_and_label_efficiency.ipynb` with the `Python (data-labeling)` kernel.
2. Run **Restart → Run All**. The full run takes about 1–2 minutes on CPU, most of it spent applying the LFs with spaCy.
3. Read the two **Findings** cells, one after Part A and one at the end of Part B.

Notebook 04 is standalone and doesn't need notebooks 01–03 to be run first.

## What notebook 04 does

**Data split.** Training data has its labels hidden, as in tutorial 01. A 100-row dev set is used for writing LFs, a 120-row validation set for comparing configurations, and a 250-row test set from a held-out video for final results.

**New LFs.** Six LFs were added to the tutorial's 10:

- `author_repeat` uses author metadata, which the tutorials never use.
- `url_without_http`, `money_words`, and `long_comment` are additional text-based SPAM signals.
- `mentions_views` is a HAM signal.
- `date_missing` is a deliberate trap: an LF that looks perfect in development and is useless in deployment.

**Part A: ablation.** Each LF, and each family of LFs, is removed in turn, and the LabelModel and majority vote are refit and scored on validation.

**Part B: label efficiency.** The same classifier is trained on Snorkel labels and on 25 to 1,586 real hand labels (5 seeds each), plus a comparison of LF set × label source.

### Key results (test accuracy)

| LF set | LabelModel labels | Majority-vote labels |
|---|---|---|
| Tutorial LFs (10) | **0.932** | 0.832 |
| Final set (14) | 0.868 | 0.904 |
| All LFs (16) | 0.860 | 0.864 |
| *Hand-labeled, all 1,586 labels* | *0.884* | |

- **The tutorial's 10 LFs beat every hand-labeled baseline**, including the model trained on all 1,586 real labels.
- **Adding more high-precision LFs made the LabelModel worse.** The new LFs mostly vote SPAM and fire on the same comments. The likely cause is that this violates the LabelModel's assumption that LFs are conditionally independent. Majority vote, which makes no such assumption, recovered part of the loss.
- **`short_comment` is the most important LF.** Removing it drops validation accuracy by 15.8 points. **`textblob_subjectivity` is harmful**, and removing it improves the LabelModel by 4.2 points.
- **`date_missing` shows how data artifacts mislead.** It has 100% dev accuracy, but missing dates exist only in one video's file, so it never fires on the test video.

**Caveats:** All six configurations were compared on the same 250-row test set, where the top two differ by about 7 comments. The ranking is suggestive, not conclusive. Full reasoning is in the notebook's Findings cells.

![Label efficiency: hand-labeled accuracy vs number of labels, with the Snorkel result as a reference line](images/label_efficiency.png)

*Test accuracy of the classifier trained on n hand labels (mean ± std over 5 seeds), compared with the Snorkel-labeled classifier using the final 14-LF set (dashed line, 0.868). That set matches roughly 200–400 hand labels; the tutorial's 10-LF set (0.932, table above) beats all of them.*

## Project structure

```
Data_Labeling_Labs/
├── 01_spam_tutorial.ipynb
├── 02_spam_data_augmentation_tutorial.ipynb
├── 03_spam_data_slicing_tutorial.ipynb
├── 04_lf_ablation_and_label_efficiency.ipynb   # extension
├── data/                                       # YouTube spam comments, one CSV per video
├── utils.py                                    # data loading and model helpers
├── requirements.txt
└── README.md
```
