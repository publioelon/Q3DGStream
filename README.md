# QS-3DGStream: QUIC-Based Saliency-Aware Prioritization for Dynamic 3DGS Streaming under Playback Deadlines

[Video](https://raw.githubusercontent.com/publioelon/Q3DGStream/main/visuals/demo.mp4) | [Method](docs/ARCHITECTURE.md) | [Installation](#installation) | [QUIC playback](docs/QUIC.md) | [Documentation](docs/README.md)

QS-3DGStream streams dynamic 3D Gaussians by transmitting a Neural Transformation Cache (NTC) for each update. The sender selects the precision and number of priority stages that fit the playback deadline. It sends the weights with the greatest influence on visually salient regions first.

<p align="center">
  <a href="https://raw.githubusercontent.com/publioelon/Q3DGStream/main/visuals/demo.mp4">
    <img src="visuals/teaser.gif" width="100%" alt="Flame Steak playback comparison of QS-3DGStream, V³ and fixed INT4 with FIFO scheduling">
  </a>
</p>

## Installation

The renderer requires an NVIDIA GPU, CUDA, PyTorch and tiny-cuda-nn. See [Ubuntu setup](docs/linux.md) for system dependencies.

```bash
git clone https://github.com/publioelon/Q3DGStream.git
cd Q3DGStream
./scripts/setup_linux_venv.sh
source .venv/bin/activate
source scripts/env.sh
python3 q3dgstream.py doctor
```

## Streaming over QUIC

The [Quinn implementation](research/quic/priority_transport/) includes the deadline-aware selector, priority scheduler and CUDA viewer. Follow the [QUIC setup guide](docs/QUIC.md) to prepare the paired INT2 and INT4 checkpoints.

```bash
python3 research/quic/priority_transport/adaptive.py run \
  --assets data/paired --out data/outputs/adaptive \
  --selector deadline --precision adaptive --priority tiered \
  --scheduler strict_priority
```

## Local viewer

Download the [Flame Steak](https://drive.google.com/file/d/1AXDqSzSaT_uNu_DhKeSmZmrBAfuOhWYY/view?usp=drive_link) scene or set `Q3DGSTREAM_SCENE_DIR` to an existing copy. The TCP example uses a dedicated cache that the receiver clears on startup.

```bash
./scripts/download_flame_steak.sh
python main.py --tcp_listen 5001 --tcp_bind 127.0.0.1 \
  --tcp_cache "$Q3DGSTREAM_CACHE_DIR/tcp" --tcp_clear_cache \
  --frames 300 --video_fps 30 --autoplay
```

Start the sender in a second terminal.

```bash
source scripts/env.sh
python tcp_fvv_sender.py --host 127.0.0.1 --port 5001 \
  --root "$Q3DGSTREAM_SCENE_DIR" \
  --start 0 --end 298 --ntc_stride 1 --no_additions
```

## License and acknowledgments

QS-3DGStream is released under the [MIT License](LICENSE).

This work builds on [3DGStream](https://github.com/SJoJoK/3DGStream), [3D Gaussian Splatting](https://github.com/graphdeco-inria/gaussian-splatting) and [tiny-cuda-nn](https://github.com/NVlabs/tiny-cuda-nn). We use [SalFoM](https://github.com/mr17m/SalFoM---Video-Saliency-Prediction) for video saliency prediction. The playback comparison includes [V³](https://github.com/AuthorityWang/VideoGS).
