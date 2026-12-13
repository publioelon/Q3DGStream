# Dataset and environment configuration

[Python](../q3dg_paths.py) and [Bash](../scripts/env.sh) resolve paths relative to `Q3DGSTREAM_DATA_DIR`, which defaults to `data/` in the repository root.

## Default layout

```text
Q3DGStream/
  data/
    scenes/flame_steak/         # Initial scene, NTCs and additions
    experiments/int4_keep05/   # Compressed checkpoint experiment
    priorities/                # Priority schedules and stages
    states/                    # Saved Gaussian states
    saliency/                  # Raw saliency and timeline
    hashgrid/                  # Gaussian-to-block mapping
    cache/                     # Receiver caches
    logs/                      # Test and playback logs
    local/                     # Local QUIC TLS keys
```

## Point to existing datasets

For datasets stored elsewhere, export the corresponding variables before running the scripts:

```bash
export Q3DGSTREAM_SCENE_DIR=/path/to/flame_steak
export Q3DGSTREAM_EXPERIMENT_DIR=/path/to/int4_keep05
export Q3DGSTREAM_PRIORITIES_DIR=/path/to/priorities
export Q3DGSTREAM_STATES_DIR=/path/to/gaussian_states
export Q3DGSTREAM_SALIENCY_DIR=/path/to/salfom_predictions
```

Alternatively, set only `Q3DGSTREAM_DATA_DIR=/path/to/datasets` if your files follow the default layout above.

More specific overrides are available: `Q3DGSTREAM_COMPRESSED_SCENE_DIR`, `Q3DGSTREAM_WIRE_DIR`, `Q3DGSTREAM_STAGES_DIR`, `Q3DGSTREAM_TIMELINE_FILE`, `Q3DGSTREAM_HASHGRID_MAP`, `Q3DGSTREAM_TILE_SUPPORT_FILE`, `Q3DGSTREAM_CACHE_DIR`, and `Q3DGSTREAM_LOG_DIR`.

Use absolute paths for external datasets.

## Python reference receiver certificate

The external Python receiver reads `Q3DGSTREAM_TLS_CERT` and `Q3DGSTREAM_TLS_KEY` (by default under `data/local/`). You can generate a local test certificate:

```bash
source scripts/env.sh
mkdir -p "$(dirname "$Q3DGSTREAM_TLS_CERT")" "$(dirname "$Q3DGSTREAM_TLS_KEY")"
openssl req -x509 -newkey rsa:2048 -nodes -days 7 \
  -subj '/CN=localhost' \
  -keyout "$Q3DGSTREAM_TLS_KEY" \
  -out "$Q3DGSTREAM_TLS_CERT"
```

Keep the local private key outside version control.
