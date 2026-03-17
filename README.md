# Sensitive Data Detection & Anonymization (Moroccan Names)

Python-only ML project for:
1. Detecting `PERSON` entities in Moroccan banking text.
2. Anonymizing detected entities with offset-safe masking.
3. Evaluating detection and anonymization quality with reproducible scripts.

## Project Structure

```text
stage/
  data/
    raw/                 # inventoried CSV/JSON/TXT artifacts
    processed/
      v1/                # canonical + cleaned datasets
      v2/                # augmented dataset
      CHANGELOG.md       # data versioning history
    splits/              # frozen train/dev/test splits
    eval/                # metrics and paired anonymization gold data
  models/
    ner_v1/
    ner_v2/
  src/
    data/
    detection/
    anonymization/
    evaluation/
    utils/
  scripts/
    run_data_pipeline.py
    run_train.py
    run_eval.py
    run_end2end.py
  reports/
    data_report.md
    eval_report.md
  tests/
```

## File Responsibilities (Detailed Tree)

```text
scripts/
  run_data_pipeline.py   -> inventory + normalize + validate + clean + split + augment + anonymization gold
  run_train.py           -> train spaCy NER on train split and save model/report
  run_eval.py            -> evaluate exact/fuzzy/spaCy + threshold sweep + anonymization metrics + error analysis
  run_end2end.py         -> run detector on text and export spans + anonymized output

src/data/
  inventory.py           -> move/copy raw artifacts into data/raw with manifest
  normalize.py           -> convert mixed raw inputs into one canonical schema (jsonl)
  validate.py            -> field/span/label checks, duplicate checks, leakage checks, cleaning
  split.py               -> deterministic train/dev/test split with anti-leakage grouping
  augment.py             -> synthetic positives + hard negatives (train-only)
  anonymization_dataset.py -> paired anonymization gold dataset builder
  versioning.py          -> append processed-data changelog entries

src/detection/
  dictionary_detector.py -> exact/fuzzy dictionary detector with confidence
  spacy_detector.py      -> wrapper around trained spaCy model

src/anonymization/
  mask.py                -> offset-safe span masking

src/evaluation/
  metrics.py             -> detection + anonymization metrics
  evaluate_detection.py  -> per-split detection evaluation
  evaluate_anonymization.py -> split/pairs anonymization evaluation

tests/
  test_data_validation.py
  test_dictionary_detector.py
  test_anonymization.py
  test_end2end_regression.py
```

## Install (venv)

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Quick Start (single-command flow)

```bash
python scripts/run_data_pipeline.py
python scripts/run_train.py --model-out models/ner_v2 --epochs 20
python scripts/run_eval.py --dataset data/processed/v2/dataset_augmented.jsonl --model models/ner_v2
python scripts/run_end2end.py --input input.txt --detector dict
```

## CLI Contracts

1. `python scripts/run_data_pipeline.py`  
Input: artifacts under project root (synced into `data/raw/`)  
Output: canonical/clean/augmented datasets, split file, validation reports, data report

2. `python scripts/run_train.py --dataset ... --model-out ...`  
Input: split dataset (`train` rows used)  
Output: trained spaCy model under `models/ner_vX/` + `data/eval/train_report.json`

3. `python scripts/run_eval.py --dataset ... --model ...`  
Input: dataset + trained model + dictionary resources  
Output: `data/eval/metrics.json` + `reports/eval_report.md`

4. `python scripts/run_end2end.py --input ... --detector dict|spacy`  
Input: raw text file  
Output: detected entities JSON + anonymized text file

## Data Contract

Canonical sample format:

```json
{
  "id": "sample_0001",
  "text": "Virement de Ahmed Benali vers le compte 1234.",
  "entities": [{"start": 12, "end": 24, "label": "PERSON"}],
  "source": "ner_train_data",
  "language": "fr",
  "difficulty": "medium",
  "split": "train"
}
```

Prediction span format:

```json
{
  "start": 12,
  "end": 24,
  "label": "PERSON",
  "confidence": 0.93
}
```

## Baselines and Final Model

- Baseline A: Dictionary exact
- Baseline B: Dictionary fuzzy (dev threshold sweep)
- Model C: spaCy NER trained on cleaned + augmented data

Comparison table is generated in `reports/eval_report.md`:
`Model | Precision | Recall | F1 | False Positive Rate`

## Tests

```bash
pytest -q
```

Covered scenarios:
- Data: invalid offsets, duplicates, leakage checks
- Detection: tokenization, exact/fuzzy matching, stopword handling
- Anonymization: full masking, offset safety, non-PERSON preservation
- Regression: fixed benchmark phrases remain stable

## Notes

- Legacy scripts in `src/` and `ner/` are kept.
- Main evaluation pipeline uses the new `scripts/` and `src/*` modules.
- New/rewritten pipeline files include inline comments + module docstrings.
- Your original core logic/direction is preserved; this repo version mainly adds structure, tests, evaluation rigor, and reproducibility.
