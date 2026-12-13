# INT4 file sender

This adapter sends Gaussian additions followed by the [INT4 priority stages](../../priority/dynamic_299/) in application order. It uses the external Python receiver with `quic_transport.py` and `qntc_progressive_live.py`. The [Quinn implementation](../../../docs/QUIC.md) includes its own receiver.

Check the scene, stage files and cache space from the repository root.

```bash
source scripts/env.sh
bash research/quic/dynamic_priority_adapter/preflight.sh
```
