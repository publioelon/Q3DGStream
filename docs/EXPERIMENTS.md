# INT4 priority evaluation

The [ranking scripts](../research/priority/dynamic_299/) use the [Flame Steak](https://drive.google.com/file/d/1AXDqSzSaT_uNu_DhKeSmZmrBAfuOhWYY/view?usp=drive_link) scene, INT4 keep05 checkpoints, saved Gaussian states and [SalFoM](https://github.com/mr17m/SalFoM---Video-Saliency-Prediction) predictions. Configure the [input paths](CONFIGURATION.md) before running the commands below.

## Generate priority stages

```bash
source scripts/env.sh
bash research/priority/dynamic_299/run_all.sh
```

## Verify the stage files

```bash
python3 research/evaluation/qntc_299_priority_eval.py \
  --verify-only --out "$Q3DGSTREAM_OUTPUT_DIR/wire_verification"
```

The verifier compares block indices, scales and packed weights with the compressed checkpoints.

## Evaluate reconstruction

```bash
python3 research/evaluation/qntc_299_priority_eval.py \
  --start 0 --end 298 --seeds 5 --batch 8192 \
  --out "$Q3DGSTREAM_OUTPUT_DIR/eval_299"
```

The evaluator compares saliency ordering with randomized block orders using the complete compressed NTC for each update as the reference.
