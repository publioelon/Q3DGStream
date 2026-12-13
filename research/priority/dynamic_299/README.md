# Saliency-aware NTC block ranking

The ranking code interpolates the multiview [SalFoM](https://github.com/mr17m/SalFoM---Video-Saliency-Prediction) scores and estimates each retained block’s influence on the motion of persistent Gaussians. Gradient probes use the initial Gaussian positions. The sender assigns blocks to four priority stages for each NTC.

From the repository root, configure the [data paths](../../../docs/CONFIGURATION.md) and run the following commands.

```bash
source scripts/env.sh
bash research/priority/dynamic_299/run_all.sh
```

The script writes block rankings to `$Q3DGSTREAM_PRIORITIES_DIR/orders/` and [INT4 stage files](../../../docs/FORMATS.md) to `$Q3DGSTREAM_STAGES_DIR/`. [Schedule verification](check_schedule.py) checks the records against the compressed checkpoints.
