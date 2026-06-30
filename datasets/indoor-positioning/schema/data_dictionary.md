# Data Dictionary — 5G ISAC Indoor Positioning Dataset

This file defines the fields, expected types, and descriptions for each sub-dataset.

## Conventions
- Coordinates are in meters, relative to the Radio Unit (RU) placed at the origin (0, 0).
- Power values are in decibels (dB).
- Timestamps are Unix epoch (float seconds) unless noted.
- Arrays are JSON lists. Lengths are fixed unless stated otherwise.

---

## `detection_dataset.jsonl` — Disturbance Detection

| Field | Type | Unit | Description |
|---|---|---|---|
| timestamp | float | s | Hardware epoch time for frame synchronization |
| db | list[float] (4) | dB | Total received power per antenna; sudden drops indicate LoS blockage |
| amp_db | list[float] | dB | Frequency-domain amplitude across subcarriers (rounded for storage) |
| phase | list[float] | rad | Subcarrier phase angles; shifts indicate spatial variance and reflections |

---

## `dataset_single_ue.jsonl` — Single-UE Localization

### Identifiers & Time

| Field | Type | Unit | Description |
|---|---|---|---|
| experiment | string | - | Experiment identifier |
| frame_kind | string | - | Frame type label |
| timestamp | float | s | Unix epoch timestamp |
| datetime | string | - | ISO-8601 formatted datetime |
| batch_ts | float | s | Batch processing timestamp |
| source_files | list[string] | - | Source IQ filenames used to produce this sample |
| data_dir | string | - | Directory from which IQ files were read |

### Localization Output

| Field | Type | Unit | Description |
|---|---|---|---|
| x | float | m | Estimated 2D X-coordinate of UE relative to RU at (0,0) |
| y | float | m | Estimated 2D Y-coordinate of UE relative to RU at (0,0) |
| target_angle_deg | float | degrees | Estimated Angle of Arrival (AoA), computed as atan2(y, x) |
| quadrant | string | - | System status: "Regressor Active" when AI model is running, "Init" otherwise |

### ML Features (32-D Input Vector)

| Field | Type | Shape | Description |
|---|---|---|---|
| cir_feat | list[float] | 24 | Spatial fingerprint: indices 0–15 are normalized PDP taps; indices 16–23 are inter-antenna relative phase as cos/sin pairs |
| db_raw | list[float] | 4 | Median-smoothed total received power per antenna (dB) |
| dx | float | - | Left-right power differential across the antenna array |
| dy | float | - | Top-bottom power differential across the antenna array |
| cir_taps | int | - | Number of CIR taps used (typically 16) |

### Signal Quality & Filtering

| Field | Type | Unit | Description |
|---|---|---|---|
| energies | list[float] | - | Raw un-converted sum of squared I/Q samples (I²+Q²) per antenna |
| db_raw_instant | list[float] | dB | Instantaneous dB power of the current frame, before median smoothing |
| db_smooth_n | int | frames | Number of historical frames in the rolling dB median buffer |
| cir_feat_smooth_n | int | frames | Number of historical frames used for cir_feat median |
| db_jump_max | float | dB | Maximum sudden dB change across any antenna between instant and smoothed values |
| pred_reject | string | - | Frame rejection reason: "" = accepted; "noisy_srs" = high db_jump_max; "nan_pred" = NaN prediction |
| pred_has | bool | - | Whether a valid prediction exists |
| pred_has_reg | bool | - | Whether the regressor specifically produced a prediction |
| hardware_db_offset | float | dB | Hardware calibration dB offset applied |
| calib_agg_n | int | - | Number of samples aggregated during calibration |
| model_mode | string | - | Active model mode identifier |

---

## `dataset_multiues.jsonl` — Multi-UE Spatial Tracking

Contains all fields from `dataset_single_ue.jsonl` plus:

| Field | Type | Unit | Description |
|---|---|---|---|
| ueid | int/string | - | UE identifier for isolating multiplexed targets |
| error | float | m | Localization error for this frame (if ground truth available) |
| vx | float | m/s | Estimated UE velocity in X direction |
| vy | float | m/s | Estimated UE velocity in Y direction |
| heatmap | list[{x, y, prob}] | - | Spatial probability distribution: list of objects with x (float, m), y (float, m), prob (float, 0–1) indicating prediction confidence |

> `pred_has_reg` is not present in the multi-UE dataset.

---

## `labphy_env.json` — Calibration Environment

Large newline-delimited JSON capture (NDJSON / JSONL format) used for model training. Contains the same per-sample fields as `dataset_single_ue.jsonl`. Each record represents one calibration sample with a `label` field (string, position ID or note) in addition to standard fields.

---

## `model_meta_v26.json` — Model Metadata

| Field | Type | Description |
|---|---|---|
| model_version | string | Model version identifier |
| created_unix | float | Unix timestamp of model creation |
| feature_spec | string | Human-readable feature spec ("cir24+db4+dxdy2+meanmax2") |
| regressor_params | object | RandomForestRegressor hyperparameters (n_estimators, max_depth, min_samples_split) |
| cir_taps | int | Number of CIR taps (16) |
| cir_feat_dim | int | Dimension of cir_feat (24) |
| live_feat_dim | int | Total feature vector dimension (32) |
| regressor_file | string | Filename of saved regressor weights |
| scaler_file | string | Filename of saved StandardScaler |
| num_samples_total | int | Total samples available for training |
| num_samples_used | int | Samples used after filtering |
| num_samples_skipped | int | Samples skipped (missing/NaN features) |
| test_mae | float | Test Mean Absolute Error (meters) |
| test_rmse | float | Test Root Mean Square Error (meters) |
