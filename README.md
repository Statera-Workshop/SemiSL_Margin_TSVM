# SemiSL_Margin_TSVM

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke (fitted here) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | fitted on the normal training data (no gradient training) |
| Data | Crop36, 10 % labelled |
| Verdict | **pass** - above the supervised-only reference |
| Metric | test top-1 (36 classes, R18 features) = **0.71** (reference: chance / trivial baseline = 0.6916) |
| Compute | 0.004 GPU-h on one RTX 4090, seed 777 |


## Notes

TSVM (Joachims 1999) simplified: linear SVM on the labelled crops, unlabelled crops labelled by it, then C* raised in 5 steps with pseudo-label re-assignment each step (one-vs-rest); 2671 labelled / 24045 unlabelled crops; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/semisl_b.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/semisl_b.py --model tsvm
python - <<'EOF'
import json; print(json.load(open("runs/semib_tsvm/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
