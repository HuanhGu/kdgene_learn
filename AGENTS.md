# KDGene — Agent Guide

## Entrypoints
| What | File | How to run |
|---|---|---|
| Train/KDGene model | `codes/learn.py` | `python learn.py` (must run from `codes/`) |
| Evaluation | `eval/Evaluation.py` | `python Evaluation.py` (must run from `eval/`) |

## Key commands
```bash
cd codes
python learn.py --fold 1 --edim 1000 --rdim 1000 --batch_size 512 --lr 0.1 --reg 0.1 --device 'cuda:0'
```
Demo: set `--fold demo` AND edit `datasets.py` line 66 to `base_kg = ['demo']`.

## Required dependencies
Python 3.7, torch 1.7, numpy, tqdm, sklearn. No requirements.txt or pyproject.toml.

## Architecture
- **`codes/learn.py`** — argparse CLI, instantiates model + optimizer, trains with early stopping.
- **`codes/datasets.py`** — loads 10-fold CV splits from `DisGeNet_cv/`, merges KG triples from `src_data/`, builds filter dicts for ranking.
- **`codes/models.py`** — `CP`, `KDGene` (default), `ComplEx` KBC models. `KDGene` adds a gating cell (RNNCell/LSTMCell/GRUCell) for entity-relation interaction.
- **`codes/optimizers.py`** — `KBCOptimizer` wraps Adagrad/Adam/SGD with N3 regularizer.
- **`eval/Evaluation.py`** — computes HR@k, MAP@k, AUC from prediction files.

## Important quirks
1. **Working directory**: `learn.py` uses `../` relative paths — always run from `codes/`. Same for `eval/`.
2. **KG config**: `datasets.py:66` — `base_kg = ['disease-symptom']` — add more from `src_data/` (protein-protein, GO, pathway, disease-drug, chemical-protein) to include more biological knowledge.
3. **Candidate genes**: 8947 hardcoded in `datasets.py:13`.
4. **Sparse embeddings**: All `Embedding` layers use `sparse=True`.
5. **Reciprocal triples**: `get_train()` duplicates training data with head/tail swapped + relation offset (n_predicates//2).
6. **Prediction output**: Saved as `{exp_name}_fold{fold}.txt` (top-100 genes per disease).
7. **Evaluation**: Edit `cv_list` in `Evaluation.py:21` and `path` in `Evaluation.py:24` before running. Inputs: `eval_fold*.txt` (predictions), `DisGeNet_cv.txt` (ground truth).
8. **No CI/lint/test infra**. No GitHub workflows.

## Data layout
```
KDGene/
├── codes/              # source code
│   ├── learn.py        # training entrypoint
│   ├── datasets.py     # data loading + KG merge
│   ├── models.py       # CP, KDGene, ComplEx, N3
│   └── optimizers.py   # KBCOptimizer
├── DisGeNet_cv/        # 10-fold CV splits + entity/relation IDs
│   ├── fold_{1-10}_{train,test}.txt
│   ├── fold_demo_{train,test}.txt
│   ├── ent_id
│   └── rel_id
├── src_data/           # KG triple sources
│   ├── disease-symptom.txt, disease-drug.txt
│   ├── protein-protein*.txt, GO-protein.txt
│   ├── pathway-protein.txt, chemical-protein.txt
│   └── demo.txt        # demo KG subset
└── eval/               # evaluation scripts + fold outputs
    ├── Evaluation.py
    ├── eval_fold{1,2}.txt
    └── DisGeNet_cv.txt
```

## Relations (from `rel_id`)
| ID | Relation |
|---|---|
| 0 | symptom_disease_associations |
| 1 | interacts_with |
| 2 | gene_is_element_in_pathway |
| 3 | contain |
| 4 | disease_gene |
| 5 | chemical_protein |
| 6 | disease_drug_associations |


创新点：
![alt text](image.png)