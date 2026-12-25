# CALIB_Camera_Zhang

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `state_spatial.sensor_alignment_fusion` |
| Learning paradigm (method) | non_learning |
| Role | non-learning baseline (counted apart from the models, decision 41) |
| weights_origin | not_applicable (non-learning) |
| evidence_level | not_applicable |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | rendered checkerboard images |
| Verdict | **pass** - below the start value, held-out reprojection error below 1 px |
| Metric | focal length error % (lower is better) = **0.0145** (reference: chance / trivial baseline = 27.0032) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

Zhang 2000 calibration, OpenCV calibrateCamera, 5 distortion coefficients, corners from findChessboardCornersSB; rendered images, no real camera; opencv 4.14.0, 10 cameras, reprojection RMS 0.028 px (held-out views 0.024 px), principal point error 0.19 px, 0 of 200 boards missed; 113 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/cb_calib.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/cb_calib.py --model zhang
python - <<'EOF'
import json; print(json.load(open("runs/cbc_zhang/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
