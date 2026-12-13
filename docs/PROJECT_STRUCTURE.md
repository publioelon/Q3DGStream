# Source layout

| Location | Purpose |
| --- | --- |
| [`main.py`](../main.py), [`renderer_cuda.py`](../renderer_cuda.py), [`renderer_ogl.py`](../renderer_ogl.py) | Dynamic Gaussian viewer and renderers |
| [`NTC.py`](../NTC.py), [`quantize_ntcs.py`](../quantize_ntcs.py) | Neural Transformation Cache and quantization utilities |
| [`live_tcp.py`](../live_tcp.py), [`tcp_fvv_sender.py`](../tcp_fvv_sender.py) | Reference TCP streaming path |
| [`q3dgstream.py`](../q3dgstream.py) | Small command-line interface for stage inspection and tests |
| [`research/priority/`](../research/priority/) | Saliency, HashGrid influence, and block ranking experiments |
| [`research/quic/`](../research/quic/) | QUIC transport and progressive receiver experiments |
| [`research/evaluation/`](../research/evaluation/) | Compression and reconstruction measurements |
| [`scripts/`](../scripts/) | Setup, synchronization, and GPU validation tools |
| [`tests/`](../tests/) | Python source and binary format tests |
| [`docs/`](README.md) | Installation notes, method, formats, and results |
| [`visuals/`](../visuals/) | [Flame Steak comparison](PLAYBACK.md) in GIF and MP4 formats |

Scene files, NTC weights, Gaussian state snapshots, and generated prediction data are external inputs. They are not included in the repository because of their size.

The standalone format tests work without CUDA. NTC inference and QUIC rendering must be tested with a compatible GPU and the saved experimental assets. For commands, see [Quickstart](QUICKSTART.md) and [GPU validation](GPU_VALIDATION.md).
