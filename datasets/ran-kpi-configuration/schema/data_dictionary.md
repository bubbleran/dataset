# Data Dictionary — RAN KPI & Configuration Dataset

This file defines the columns, expected types, units, and descriptions.

## Conventions
- Recommended column style: **snake_case** (e.g., `dl_bitrate`).
- Time granularity: **1 second**.
- Units are stated per column where applicable.

---

## KPIs

| Column (recommended) | Type | Unit | Description |
|---|---:|---|---|
| dl_nack | int | count | Number of DL retransmissions requested by UE (DL NACK count). |
| dl_ack | int | count | Number of successful DL transmissions (ACKed transport blocks). |
| dl_bitrate | float | bps | Average downlink bitrate measured at MAC layer. |
| dl_mcs | int | index | Downlink modulation and coding scheme index. |
| ul_snr | float | dB | Uplink signal-to-noise ratio. |
| ul_mcs | int | index | Uplink modulation and coding scheme index. |
| ul_nack | int | count | Number of UL retransmissions requested by gNB (UL NACK count). |
| ul_ack | int | count | Number of UL transport blocks received without error (UL ACK count). |
| ul_bitrate | float | bps | Uplink bitrate measured at MAC layer. |
| ldpc_iter | int | iterations | LDPC decoder iterations used per decoding attempt. |

---

## Configuration / Parameters

| Column (recommended) | Type | Unit | Description |
|---|---:|---|---|
| p0_nominal | float | dB | Nominal power offset. |
| dl_prb | int | PRB | Number of downlink PRBs. |
| ul_prb | int | PRB | Number of uplink PRBs. |
| tx_gain | float | dB | Transmit gain. |
| rx_gain | float | dB | Receive gain. |
| power_ramping_step | float | dB | Power ramping step in random access procedure. |
| ldpc_iterations | int | iterations | Configured / reported LDPC iterations (if present as a parameter). |
| center_frequency | float | Hz | NR carrier center frequency. |
| pmax | float | dBm | Maximum UE transmit power. |
| tdd_pattern | string | - | TDD UL/DL configuration / pattern identifier. |

---

## Notes
- If your CSV uses different names (e.g., `DL Bitrate`), keep them in `raw/` as-is, and provide a cleaned/normalized copy or mapping file later.
- If both `ldpc_iter` (KPI) and `ldpc_iterations` (parameter) exist, keep both and document clearly.
