# Data Report

## Inventory
- Raw artifacts synchronized: 5
- Mode: copy

## Canonical Schema
- Fields: id, text, entities, source, language, difficulty, split
- Canonical dataset path: /mnt/c/Users/yassi/Desktop/Armory/stage/data/processed/v1/dataset.jsonl
- Total rows v1: 1266

## Validation + Cleaning
- Validation errors: 1371
- Clean rows: 584
- Dropped invalid: 0
- Dropped exact duplicates: 682
- Validation output: /mnt/c/Users/yassi/Desktop/Armory/stage/data/processed/validation_errors.json

## Split
- Deterministic seed: 42
- Stratification: entity presence + sentence pattern category
- Leakage detected: False
- Split sizes: train=405, dev=83, test=96
- Frozen split file: /mnt/c/Users/yassi/Desktop/Armory/stage/data/splits/split_v1.json

## Versioning
- Changelog: /mnt/c/Users/yassi/Desktop/Armory/stage/data/processed/CHANGELOG.md

## Enrichment + Anonymization Gold
- Augmented dataset (v2): /mnt/c/Users/yassi/Desktop/Armory/stage/data/processed/v2/dataset_augmented.jsonl
- Augmentation report: /mnt/c/Users/yassi/Desktop/Armory/stage/data/processed/v2/augmentation_report.json
- Anonymization gold: /mnt/c/Users/yassi/Desktop/Armory/stage/data/eval/anonymization_gold_test.jsonl