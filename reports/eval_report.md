# Evaluation Report

## Model comparison
| Model | Precision | Recall | F1 | False Positive Rate |
|---|---:|---:|---:|---:|
| Dictionary exact | 0.0650 | 1.0000 | 0.1221 | 0.9350 |
| Dictionary fuzzy (t=90) | 0.0650 | 1.0000 | 0.1221 | 0.9350 |
| spaCy NER | 1.0000 | 0.1250 | 0.2222 | 0.0000 |

## Dev threshold sweep (dictionary fuzzy)
- t=75: P=0.0136, R=1.0000, F1=0.0268, FPR=0.9864
- t=80: P=0.0160, R=1.0000, F1=0.0315, FPR=0.9840
- t=85: P=0.0182, R=1.0000, F1=0.0357, FPR=0.9818
- t=90: P=0.0185, R=1.0000, F1=0.0364, FPR=0.9815

## Anonymization metrics
- Split based (dictionary fuzzy): masking_recall=1.0000, overmask_rate=0.9350
- Split based (spaCy): masking_recall=0.0000, overmask_rate=0.0000
- Paired gold (dictionary fuzzy): masking_recall=1.0000, overmask_rate=0.9350
- Paired gold (spaCy): masking_recall=0.0000, overmask_rate=0.0000

## Error analysis
### Frequent false positives by category
- raw_json:ner__test_corpus__synthetic_text_with_names|hard|na: 60
- raw_json:ner__test_corpus__synthetic_text_with_names|easy|na: 45
- raw_json:ner__test_corpus__synthetic_text_with_names|medium|na: 6
- ner_train_data|hard|na: 4
- raw_txt:ner__input|hard|na: 2

### Frequent false negatives by category
- ner_train_data|hard|na: 3
- ner_train_data|medium|na: 1

### Example false positives
- [ner_train_data_00000] fp=2 :: Virement de Ahmed El Mansouri vers le compte 1234.
- [ner_train_data_00001] fp=1 :: Mr. Yassine Kharrouchi a reçu un virement.
- [ner_train_data_00004] fp=1 :: Paiement destiné à Jamila Oumhani.
- [ner_train_data_00019] fp=1 :: Transacation de 5dh effectuée par Abdelmoumen Roubal
- [raw_txt:ner__input_00052] fp=2 :: Débit carte de Salma El Kadiri au magasin Carrefour.

### Example false negatives
- [ner_train_data_00000] fn=1 :: Virement de Ahmed El Mansouri vers le compte 1234.
- [ner_train_data_00001] fn=1 :: Mr. Yassine Kharrouchi a reçu un virement.
- [ner_train_data_00004] fn=1 :: Paiement destiné à Jamila Oumhani.
- [ner_train_data_00019] fn=1 :: Transacation de 5dh effectuée par Abdelmoumen Roubal