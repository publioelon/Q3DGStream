# QUIC transport

[Adaptive playback](../../../docs/QUIC.md) uses paired INT2 and INT4 checkpoints. The [sender](src/main.rs) schedules P0 through P3 on Quinn streams. The [CUDA client](live_client.py) reconstructs the weights and applies each NTC in sequence.

## Scheduling

Run the INT4 scheduling comparison from this directory with the [priority orders](../../priority/dynamic_299/) and matching wire checkpoints.

```bash
python3 run.py all --frames 299 --reps 3 \
  --wire-dir "$Q3DGSTREAM_WIRE_DIR" \
  --priority-dir "$Q3DGSTREAM_PRIORITIES_DIR/orders"
```

Use `--quinn equal` or `--quinn tiered` to select a stream priority policy. Network emulation requires `iproute2` and namespace privileges. Use `--no-netns` for ordinary loopback.

## Tests

```bash
python3 -m pip install pytest scikit-image
python3 -m pytest -q
cargo test --locked
```
