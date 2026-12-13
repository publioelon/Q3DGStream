# QS-3DGStream

## Scene updates

A Neural Transformation Cache (NTC) maps Gaussian positions to translations and rotations through a multiresolution HashGrid and a multilayer perceptron. The receiver applies each update to the state produced by the preceding NTC.

## Saliency and priority

The sender combines multiview saliency predictions with the sensitivity of Gaussian motion to each retained block of weights. A HashGrid block can affect several regions of the scene. The [ranking algorithm](../research/priority/dynamic_299/) groups the blocks into four stages, P0 through P3, in decreasing order of priority.

## Deadline-aware selection

The [selector](../research/quic/priority_transport/src/main.rs) estimates the delivery time for each combination of precision and stage count using outstanding bytes, payload size, estimated throughput, round-trip time, jitter and receiver processing time. If no candidate fits the deadline, the sender transmits INT2 P0.

## Playback

The receiver needs P0 to advance. It incorporates consecutive enhancement stages available at the playback deadline. Each refinement uses the same pre-update positions so the receiver applies each displacement once.

See [QUIC playback](QUIC.md) for the sender and receiver settings.
