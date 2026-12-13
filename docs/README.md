# QS-3DGStream documentation

[Project overview](../README.md) · [Playback comparison](PLAYBACK.md) · [Source layout](PROJECT_STRUCTURE.md)

## Run the viewer

1. [Quickstart](QUICKSTART.md) — check the stage decoder and run the TCP example.
2. [Ubuntu setup](linux.md) — build the CUDA dependencies for rendering.
3. [Configuration](CONFIGURATION.md) — point the viewer at a scene, checkpoints and local caches.

## Follow an update from sender to receiver

1. [Architecture](ARCHITECTURE.md) — how a Neural Transformation Cache updates an evolving Gaussian scene.
2. [Data formats](FORMATS.md) — how a priority stage stores indexed INT4 weights and scales.
3. [QUIC transmission](QUIC.md) — how the sender orders stages and the receiver refines an update.

## Reproduce the experiments

- [GPU validation](GPU_VALIDATION.md) covers the additional receiver files and CUDA checks.
- [Experiments](EXPERIMENTS.md) describes stage generation, integrity checks and progressive reconstruction.
- [Results](RESULTS.md) explains the reference models and measurement protocols.
- [Playback details](PLAYBACK.md) documents the rendering and timing choices in the homepage demonstration.
