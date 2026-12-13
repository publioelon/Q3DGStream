# QUIC playback

[Source](../research/quic/priority_transport/) · [Model and trace archive](https://drive.google.com/file/d/1kEgg-dlO702v1pIdvsoiXs4TcehoujDD/view)

Install the [CUDA environment](linux.md), Rust with Cargo, and `iproute2`. Network emulation uses Linux user, mount and network namespaces. Run the following commands from the repository root with the Python environment active.

## Prepare the scene

Extract the archive and point `RESOURCES` to the directory containing `SHA256.json`, `inputs/`, `experiments/` and `results/`.

```bash
RESOURCES=/path/to/QS_3DGStream_Reproducibility
python3 research/quic/priority_transport/adaptive.py prepare \
  --resources "$RESOURCES" --out data/paired
```

## Stream the sequence

```bash
python3 research/quic/priority_transport/adaptive.py run \
  --assets data/paired --out data/outputs/adaptive \
  --selector deadline --precision adaptive --priority tiered \
  --scheduler strict_priority
```

Use a new output directory for each run. The default network profile is `campus`. Select `--profile loss` for 20 ms delay and 2% random packet loss.

| Option | Values |
| --- | --- |
| `--selector` | `deadline`, `buffer`, `fixed` |
| `--precision` | `adaptive`, `int2`, `int4` |
| `--priority` | `tiered`, `equal` |
| `--scheduler` | `strict_priority`, `fifo`, `weighted_priority`, `p0_first`, `concurrent` |

[Adaptive playback](../research/quic/priority_transport/adaptive.py) prepares the session. [Quinn](../research/quic/priority_transport/src/main.rs) transmits the selected stages. The [receiver](../research/quic/priority_transport/live_client.py) applies the updates in order and records playback events.
