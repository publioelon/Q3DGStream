# NTC prefetch

`NTCPreparation` assembles the received stages on a CPU worker. `AsyncCUDAJobs` dequantizes upcoming weights on a second CUDA stream. The playback thread waits for the corresponding event before applying the update.

The [Quinn receiver](../priority_transport/live_client.py) uses its [runtime implementation](../priority_transport/ntc_preparation.py).

```bash
python3 -m unittest discover -s tests -p test_async_preparation.py -v
```
