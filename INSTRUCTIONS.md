# Data Processing Procedure

End-to-end procedure for turning raw zone data into a Minari dataset. The 9:00 AM
sampling anchor (`daily` and `4hourly` subsampling) now applies uniformly across all
experiments, not just E18.

## 1. Sync raw data from the lab computer

Example:
```bash
rsync -azP plant@142.244.192.193:/data/plant-rl/online/A1/ /data/plant-rl/online/A1
```

(set up via `~/.ssh/config`.)

## 2. Process each zone (after docker compose up -d in plant-cv)

Example:
```bash
uv run python process_zone.py --data-path /data/plant-rl/online/A1/SequenceEIG9_z6/alliance-zone06 --subsampling daily
```

Run once per zone (see `generate.sh` for the full historical list of zone paths per
experiment). Choose `--subsampling`:

- `4hourly` (default) — full-resolution dataset, 3 samples/day at 9:00/13:00/17:00
- `daily` — only the 9:00 AM row per day (cheapest — skips embedding the 13:00/17:00
  images entirely)
- `hourly` — every hour at :30

This writes `<data-path>/processed/v27/<EXP>_Z<N>.parquet` (e.g. `A0_Z6.parquet`,
`E18_Z11.parquet`).

## 3. Join zones into one dataset

```bash
uv run python join_zones.py \
    --root-dir /data/plant-rl/online \
    --experiments <exp_id> \
    --zones <comma-separated-zone-ids> \
    --subsample none|daily \
    --output-name <name>
```

- Omit `--experiments`/`--zones` to include everything found under `--root-dir`.
- `--subsample daily` re-filters to the 9:00 AM row (works regardless of whether step 2
  already used `--subsampling daily`) and recomputes energy/reward/action-traces/outlier
  flags for the daily cadence.
- Writes `/data/plant-rl/offline/v27/<name>.parquet` + `normalization-stats-<name>.json`
  + PCA/UMAP models.

Example (A0 daily dataset):

```bash
uv run python join_zones.py \
    --root-dir /data/plant-rl/online \
    --experiments 0 \
    --zones 6,7,8,9,10 \
    --subsample daily \
    --output-name mixed-a0-daily-v27
```

## 4. Build the Minari dataset (Optional)

```bash
uv run python create_minari_dataset.py \
    --input /data/plant-rl/offline/v27/<name>.parquet \
    --name <short-name> \
    --action coef|intensity
```

Emits `plant-data/<short-name>-v27` and `plant-data/<short-name>-all-v27` Minari
datasets.

## Notes

- Steps 2-4 mirror `generate.sh` / `generate_mixed_e18_daily.sh`, which are saved
  recipes for the standard/E18-daily runs respectively — worth adding an equivalent
  `generate_mixed_a0_daily.sh` if you'll rerun this for A0 again.
- `process_zone.py`'s image-embedding step calls a local pipeline service on
  `localhost:8800`; expect ~80-90s/image on this machine (request timeout bumped from
  120s to 300s since it was timing out at 120s).
