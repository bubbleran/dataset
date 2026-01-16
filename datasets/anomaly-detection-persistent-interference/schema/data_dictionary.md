# Data Dictionary — Persistent Interference Anomaly Detection Dataset

This file defines the columns, expected types, and descriptions for the dataset.

## Conventions
- Time granularity: **1 second**
- Recommended naming style: **snake_case**
- If the raw CSV uses a different naming style, keep raw as-is and document the mapping here.

---

## Identifiers & Time Reference

| Column | Type | Unit | Description |
|---|---:|---|---|
| timestamp | int | s | Unix timestamp (seconds) |
| timestamp_iso | string | - | ISO-8601 formatted timestamp |
| ran_ue_id | string/int | - | Internal RAN UE identifier |
| e2node_nb_id | string/int | - | E2 node identifier of the gNB |
| mac_frame | int | frame | MAC frame number |
| mac_slot | int | slot | MAC slot number |

---

## MAC KPIs

| Column | Type | Unit | Description |
|---|---:|---|---|
| mac_bsr | float/int | - | Buffer Status Report |
| mac_dl_aggr_tbs | float/int | bytes (or bits) | Aggregated DL Transport Block size |
| mac_ul_aggr_tbs | float/int | bytes (or bits) | Aggregated UL Transport Block size |
| mac_dl_aggr_bytes_sdus | float/int | bytes | Aggregated DL SDU bytes |
| mac_ul_aggr_bytes_sdus | float/int | bytes | Aggregated UL SDU bytes |
| mac_dl_aggr_prb | int | PRB | Aggregated DL PRBs |
| mac_ul_aggr_prb | int | PRB | Aggregated UL PRBs |
| mac_dl_aggr_retx_prb | int | PRB | DL PRBs used for retransmissions |
| mac_ul_aggr_retx_prb | int | PRB | UL PRBs used for retransmissions |
| mac_dl_aggr_sdus | int | count | Aggregated DL SDUs |
| mac_ul_aggr_sdus | int | count | Aggregated UL SDUs |
| mac_dl_curr_tbs | float/int | bytes (or bits) | Current DL Transport Block size |
| mac_ul_curr_tbs | float/int | bytes (or bits) | Current UL Transport Block size |
| mac_dl_sched_rb | int | RB | Scheduled DL Resource Blocks |
| mac_ul_sched_rb | int | RB | Scheduled UL Resource Blocks |
| mac_dl_bler | float | ratio | DL Block Error Rate |
| mac_ul_bler | float | ratio | UL Block Error Rate |
| mac_dl_harq0 | int | count | DL HARQ retransmission counter (process 0) |
| mac_dl_harq1 | int | count | DL HARQ retransmission counter (process 1) |
| mac_dl_harq2 | int | count | DL HARQ retransmission counter (process 2) |
| mac_dl_harq3 | int | count | DL HARQ retransmission counter (process 3) |
| mac_ul_harq0 | int | count | UL HARQ retransmission counter (process 0) |
| mac_ul_harq1 | int | count | UL HARQ retransmission counter (process 1) |
| mac_ul_harq2 | int | count | UL HARQ retransmission counter (process 2) |
| mac_ul_harq3 | int | count | UL HARQ retransmission counter (process 3) |
| mac_dl_num_harq | int | count | Number of DL HARQ processes |
| mac_ul_num_harq | int | count | Number of UL HARQ processes |
| mac_dl_mcs1 | int | index | DL Modulation and Coding Scheme (PT-RS) |
| mac_dl_mcs2 | int | index | Secondary DL MCS |
| mac_ul_mcs1 | int | index | UL Modulation and Coding Scheme |
| mac_ul_mcs2 | int | index | Secondary UL MCS |
| mac_pusch_snr | float | dB | PUSCH Signal-to-Noise Ratio |
| mac_pucch_snr | float | dB | PUCCH Signal-to-Noise Ratio |
| mac_phr | float | dB | Power Headroom |
| mac_wb_cqi | int | index | Wideband Channel Quality Indicator |

---

## RLC KPIs

| Column | Type | Unit | Description |
|---|---:|---|---|
| rlc_txpdu_pkts | int | packets | Transmitted RLC PDUs |
| rlc_txpdu_bytes | int | bytes | Bytes transmitted at RLC |
| rlc_txpdu_retx_pkts | int | packets | Retransmitted RLC PDUs |
| rlc_txpdu_retx_bytes | int | bytes | Bytes retransmitted |
| rlc_txbuf_occ_bytes | int | bytes | TX buffer occupancy |
| rlc_rxpdu_pkts | int | packets | Received RLC PDUs |
| rlc_rxpdu_bytes | int | bytes | Bytes received at RLC |
| rlc_rxpdu_dup_pkts | int | packets | Duplicate RLC PDUs |
| rlc_rxpdu_dd_pkts | int | packets | Dropped RLC PDUs |
| rlc_rxbuf_occ_bytes | int | bytes | RX buffer occupancy |
| rlc_txsdu_pkts | int | packets | Transmitted SDUs |
| rlc_txsdu_bytes | int | bytes | Transmitted SDU bytes |
| rlc_txsdu_avg_time_to_tx | float | µs | Average SDU time to MAC |
| rlc_txsdu_wt_us | float | µs | Head-of-line SDU delay |
| rlc_rxsdu_pkts | int | packets | Received SDUs |
| rlc_rxsdu_bytes | int | bytes | Received SDU bytes |

---

## PDCP KPIs

| Column | Type | Unit | Description |
|---|---:|---|---|
| pdcp_txpdu_pkts | int | packets | Transmitted PDCP PDUs |
| pdcp_txpdu_bytes | int | bytes | Transmitted PDCP bytes |
| pdcp_rxpdu_pkts | int | packets | Received PDCP PDUs |
| pdcp_rxpdu_bytes | int | bytes | Received PDCP bytes |
| pdcp_rxpdu_oo_pkts | int | packets | Out-of-order PDCP PDUs |
| pdcp_rxpdu_dd_pkts | int | packets | Discarded PDCP PDUs |

---

## KPM KPIs

| Column | Type | Unit | Description |
|---|---:|---|---|
| kpm_drb_ue_thp_dl | float | bps | UE Downlink throughput |
| kpm_drb_ue_thp_ul | float | bps | UE Uplink throughput |
| kpm_rru_prb_used_dl | int | PRB | Used DL PRBs |
| kpm_rru_prb_used_ul | int | PRB | Used UL PRBs |
| kpm_rru_prb_tot_dl | int | PRB | Total DL PRBs |
| kpm_rru_prb_tot_ul | int | PRB | Total UL PRBs |

---

## Label

| Column | Type | Values | Description |
|---|---|---|---|
| persistent_anomaly | int/bool | 0/1 | Persistent interference present (1) vs normal (0) |

---

## Notes
- Units for `*_tbs` may be bytes or bits depending on your exporter. If you know the exact unit, update the unit column.
- `mac_dl_harq0..3` and `mac_ul_harq0..3` are expanded here as separate columns (`mac_dl_harq0`, ..., `mac_ul_harq3`). If your CSV stores them differently, reflect the exact raw headers.
