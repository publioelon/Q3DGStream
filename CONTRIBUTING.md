# Contributing to QS-3DGStream

Run the source and format tests with Python 3.10 or later and NumPy.

```bash
python3 q3dgstream.py test
python3 q3dgstream.py demo
python3 -m compileall -q q3dgstream.py research scripts tests
```

For transport changes, run the [Quinn tests](research/quic/priority_transport/). Include the command and environment for any GPU or playback checks.

Keep datasets, checkpoints, generated files and TLS keys outside version control. Preserve third-party licenses and attribution.
