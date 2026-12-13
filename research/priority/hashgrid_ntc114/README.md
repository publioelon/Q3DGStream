# HashGrid block influence for NTC 114

The map links retained HashGrid blocks to the persistent Gaussians that access them at their initial positions. The script checks the indexing against gradients from tiny-cuda-nn.

## Run

```bash
source scripts/env.sh
cd research/priority/hashgrid_ntc114

bash run_mapping.sh --verify-only
bash run_mapping.sh
```

By default, the full map is written to `$Q3DGSTREAM_HASHGRID_DIR/`.

| Output | Contents |
| --- | --- |
| `ntc_114_hash_block_to_gaussian_ids.npz` | Block-to-Gaussian lookup in compressed sparse-row form |
| `ntc_114_block_counts.csv` | Number of potentially affected Gaussians per retained block |
| `ntc_114_report.json` | Block totals and verification summary |

For a block ID, the compressed lookup stores its Gaussian IDs in `gaussian_ids[offsets[i]:offsets[i+1]]`, where `i` is the corresponding position in `block_ids`.

Inspect one block with:

```bash
python query_block.py 128
```
