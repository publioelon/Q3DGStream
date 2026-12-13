# FP32 reference

The reference sender transfers the initial Gaussian scene, dense NTC checkpoints and Gaussian additions. Its live mode requires the external Python QUIC receiver and `quic_transport.py`.

Check the file order and scene inputs from the repository root.

```bash
source scripts/env.sh
cd research/quic/fp32_reference
python3 test_package.py
bash run_sender.sh --preflight-only
```

Use `python3 verify_reference_cache.py` to compare the receiver cache against the original scene.
