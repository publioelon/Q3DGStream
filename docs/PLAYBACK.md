# Flame Steak playback comparison

[Watch the MP4](https://raw.githubusercontent.com/publioelon/Q3DGStream/main/visuals/Flame-Steak-all-v2.mp4) · [Open the GIF](../visuals/Flame-Steak-all-v2.gif) · [Project overview](../README.md)

The 12-second clip shows the same camera view (`cam00`) in five playback runs. Watch the motion of the cook's hand and the flame to see when a receiver holds a frame. The top row shows the clean link. The bottom row adds 20 ms of delay and 2% random packet loss in each direction. Both conditions use a 1 Gbit/s emulated link.

| Panels | Method | Playback behavior |
| --- | --- | --- |
| (a), (c) | QS-3DGStream | The deadline-aware selector chooses the update precision and number of stages. The sender gives required blocks strict priority. |
| (b), (d) | V³ | The illustration pairs modified V³ renders with presentation times recorded in the original V³ runs. |
| (e) | Fixed INT4 + FIFO | The sender uses fixed precision and first-in, first-out scheduling. The receiver waits for all four stages. |

## Reading the comparison

Each panel begins with its first rendered frame, so startup time is excluded. A frame stays visible during a playback stall. Once a sequence finishes, its last frame stays on screen until the clip ends. The animation is exported at 24 frames per second from a 30-frame-per-second source.

The QS runs use a local copy of the initial scene and periodic refresh data. The V³ runs cache only the camera parameters and fetch the attribute videos and metadata over HTTP. These different starting conditions matter when interpreting playback speed.

## V³ rendering

The original V³ runs used the QP 43 preset. For this illustration, we encoded the three Gaussian scale channels in logarithmic space at QP 16 to reduce visible streaks. The other channels retain the original encoding. This increased the attribute video payload by approximately 16% across 299 updates.

The modified stream was rendered offline. We mapped the available frames to the original presentation timestamps to illustrate the observed pauses. The clip therefore cannot measure how the modified encoding would perform over the network. The [original V³ recording](https://github.com/publioelon/Q3DGStream/blob/0503bea141a80a6570e3d80091a6ecb90dfa2266/visuals/V3-playback-comparison.mp4) shows the unmodified footage.

The demonstration used an experimental viewer build. For the experiments available in this checkout, see [Reproducing the experiments](EXPERIMENTS.md) and [Results](RESULTS.md).
