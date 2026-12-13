# QS-3DGStream: Saliency-Driven Adaptive Streaming of Dynamic 3D Gaussian Splatting over QUIC

[Video](https://raw.githubusercontent.com/publioelon/Q3DGStream/main/visuals/Flame-Steak-all-v2.mp4) | [Method](docs/ARCHITECTURE.md) | [Quickstart](docs/QUICKSTART.md) | [Documentation](docs/README.md) | [Experiments](docs/EXPERIMENTS.md) | [Results](docs/RESULTS.md)

QS-3DGStream streams a dynamic 3D scene by sending small neural networks that update the motion of the Gaussians at the receiver. When a playback deadline is close, the sender prioritizes the weights that most affect visually salient regions.

<p align="center">
  <a href="https://raw.githubusercontent.com/publioelon/Q3DGStream/main/visuals/Flame-Steak-all-v2.mp4">
    <img src="visuals/Flame-Steak-all-v2.gif" width="100%" alt="Flame Steak from camera 00. The top row shows QS-3DGStream and V³ on a clean link. The bottom row adds 20 ms delay and 2% packet loss and includes fixed INT4 with FIFO scheduling.">
  </a>
</p>

*Flame Steak, camera 00.* The clips start at the first rendered frame. The V³ panels pair modified renders with the original V³ playback timing. QS caches the initial scene and refresh data, while V³ caches only the camera. [Playback details](docs/PLAYBACK.md)

## Contents

- [Installation](#installation)
- [Scene preparation](#scene-preparation)
- [Real-time viewer](#real-time-viewer)
- [Progressive streaming over QUIC](#progressive-streaming-over-quic)
- [Evaluation](#evaluation)
- [License and acknowledgments](#license-and-acknowledgments)

## Installation

Clone the repository and run the format demo with Python 3.10 or later. The demo decodes a sample INT4 weight block and runs without a GPU.

```bash
git clone https://github.com/publioelon/Q3DGStream.git
cd Q3DGStream
python3 q3dgstream.py demo
```

For rendering, follow the [Ubuntu setup guide](docs/linux.md) to check the NVIDIA driver, CUDA toolkit and build tools. From the repository root, install PyTorch, tiny-cuda-nn and the Gaussian rasterizer in a local environment.

```bash
./scripts/setup_linux_venv.sh
source .venv/bin/activate
source scripts/env.sh
python3 q3dgstream.py doctor
```

If you already have a compatible environment, activate it and run `source scripts/env.sh`. The [configuration guide](docs/CONFIGURATION.md) lists the paths used by the viewer and experiments.

## Scene preparation

Download the *Flame Steak* example with the environment active.

```bash
./scripts/download_flame_steak.sh
```

The default scene directory is `data/scenes/flame_steak/`. The viewer loads the initial Gaussians from `init_3dgs.ply` and applies 299 Neural Transformation Cache (NTC) updates from `NTCs/`. To use a local copy, set `Q3DGSTREAM_SCENE_DIR` before sourcing `scripts/env.sh`.

## Real-time viewer

To check the scene and renderer, run the TCP baseline in two terminals from the repository root. Activate the same Python environment in both.

**Terminal 1 — receiver**

The receiver clears its TCP cache on startup. Use a dedicated cache directory.

```bash
source scripts/env.sh
python main.py --tcp_listen 5001 --tcp_bind 127.0.0.1 \
  --tcp_cache "$Q3DGSTREAM_CACHE_DIR/tcp" --tcp_clear_cache \
  --frames 300 --video_fps 30 --autoplay
```

**Terminal 2 — sender**

```bash
source scripts/env.sh
python tcp_fvv_sender.py --host 127.0.0.1 --port 5001 \
  --root "$Q3DGSTREAM_SCENE_DIR" \
  --start 0 --end 298 --ntc_stride 1 --no_additions
```

This example sends the NTC sequence over TCP and omits per-frame Gaussian additions. The comparison above uses a separate experimental setup.

## Progressive streaming over QUIC

Each NTC predicts translations and rotations from the current Gaussian positions. The sender packs retained weights into blocks of 64 INT4 values. Multiview saliency predictions and gradient measurements determine which blocks enter each priority stage, from `P0` to `P3`.

The receiver can evaluate an update as soon as the required blocks arrive. If another stage arrives in time, the receiver recomputes the update from the same starting positions. This prevents it from applying the motion twice.

| Component | Implementation |
| --- | --- |
| Saliency and block ranking | [Per-frame priority generation](research/priority/dynamic_299/) · [HashGrid mapping](research/priority/hashgrid_ntc114/) |
| Weight representation | [Checkpoints and stage format](docs/FORMATS.md) |
| Sender and receiver | [QUIC experiments](research/quic/) · [Priority sender](research/quic/dynamic_priority_adapter/) |
| Receiver preparation | [Asynchronous NTC prefetch](research/quic/async_preparation/) |

The public QUIC pilot orders stages in application code. The live receiver requires additional CUDA viewer modules. See [GPU validation](docs/GPU_VALIDATION.md) for integration checks and [QUIC playback](docs/QUIC.md) for the sender and receiver commands.

## Evaluation

The source and format tests require NumPy and run without CUDA.

```bash
python3 q3dgstream.py test
```

The [experiment guide](docs/EXPERIMENTS.md) covers priority generation, verification and partial reconstruction. These experiments require external compressed checkpoints, saved scene states and saliency predictions.

- [Stage verification](research/results/wire_stage_verification.json) covers all 299 updates.
- [Sample reconstruction measurements](research/results/metrics_113_115.csv) cover updates 113–115.
- [Results](docs/RESULTS.md) report reconstruction error relative to the complete compressed NTC, local QUIC delivery and GPU preparation times.

See the [source layout](docs/PROJECT_STRUCTURE.md) and [contributing guide](CONTRIBUTING.md) for the code organization and test procedure.

## License and acknowledgments

This repository is distributed under the [MIT License](LICENSE).

QS-3DGStream builds on [3DGStream](https://github.com/SJoJoK/3DGStream), [3D Gaussian Splatting](https://github.com/graphdeco-inria/gaussian-splatting) and [tiny-cuda-nn](https://github.com/NVlabs/tiny-cuda-nn). The comparison includes [V³](https://github.com/AuthorityWang/VideoGS). Please refer to the original projects for their publications and licenses.
