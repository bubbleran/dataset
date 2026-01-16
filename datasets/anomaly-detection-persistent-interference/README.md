# Persistent Interference Anomaly Detection Dataset (n41, Faraday cage)

## Summary
This dataset contains 1-second granularity 5G time-series measurements captured in a controlled indoor laboratory setup (Faraday cage). It includes identifiers, MAC/RLC/PDCP/KPM KPIs, and a binary label `persistent_anomaly` indicating persistent interference (anomaly) vs normal operation. It is intended for anomaly detection and monitoring use cases.

---

## Dataset Information

* **producer/Owner:** BubbleRAN  
* **consumer:** (not specified)  
* **author:** Mohamed Ali Msadek  
* **version:** 1.0  
* **grade:** dev  
* **license:** CC BY-SA 4.0  
* **License URL:** https://creativecommons.org/licenses/by-sa/4.0/  
* **copyright:** BubbleRAN 2026  
* **date produced:** 2026-01-16  
* **last updated:** 2026-01-16  
* **Data format:** csv  
* **duration:** ~2 hours  
* **granularity:** 1s  
* **location:** Sophia-Antipolis, France  
* **GPS:** 43.61450248594201, 7.071039166117449  
* **Contact:** info@bubbleran.com  

---

## 5G Configuration

**RAN Vendor:** hidden  
- **Radio Frontend:** SDR  
- **USRP:** B210  
- **Band:** n41  

**CN Vendor:** hidden  
**IMS Vendor:** hidden  

**UE:** Quectel RM520N-GL  

---

## Dataset Scenario

| Attribute | Specification |
|---|---|
| Environment | Laboratory, indoor |
| Interference | Single UE |
| User Equipment (UE) | Quectel RM520N-GL |
| Line-of-Sight (LoS) | Faraday cage, < 1 m distance |
| Mobility | UE is stationary |
| Traffic Model | Downlink and Uplink TCP traffic generated using iperf |

---

## Files

- `data/raw/` – full dataset CSV file(s)
- `schema/data_dictionary.md` – definitions, units, and notes for all columns
- `metadata.yaml` – machine-readable dataset metadata

---

## Identifiers & Time Reference

| Name | Description |
|---|---|
| timestamp | Unix timestamp (seconds) |
| timestamp_iso | ISO-8601 formatted timestamp |
| ran_ue_id | Internal RAN UE identifier |
| e2node_nb_id | E2 node identifier of the gNB |
| mac_frame | MAC frame number |
| mac_slot | MAC slot number |

---

## KPI (columns)

| Name | Description |
|---|---|
| mac_bsr | Buffer Status Report |
| mac_dl_aggr_tbs | Aggregated DL Transport Block size |
| mac_ul_aggr_tbs | Aggregated UL Transport Block size |
| mac_dl_aggr_bytes_sdus | Aggregated DL SDU bytes |
| mac_ul_aggr_bytes_sdus | Aggregated UL SDU bytes |
| mac_dl_aggr_prb | Aggregated DL PRBs |
| mac_ul_aggr_prb | Aggregated UL PRBs |
| mac_dl_aggr_retx_prb | DL PRBs used for retransmissions |
| mac_ul_aggr_retx_prb | UL PRBs used for retransmissions |
| mac_dl_aggr_sdus | Aggregated DL SDUs |
| mac_ul_aggr_sdus | Aggregated UL SDUs |
| mac_dl_curr_tbs | Current DL Transport Block size |
| mac_ul_curr_tbs | Current UL Transport Block size |
| mac_dl_sched_rb | Scheduled DL Resource Blocks |
| mac_ul_sched_rb | Scheduled UL Resource Blocks |
| mac_dl_bler | DL Block Error Rate |
| mac_ul_bler | UL Block Error Rate |
| mac_dl_harq0..3 | DL HARQ retransmission counters |
| mac_ul_harq0..3 | UL HARQ retransmission counters |
| mac_dl_num_harq | Number of DL HARQ processes |
| mac_ul_num_harq | Number of UL HARQ processes |
| mac_dl_mcs1 | DL Modulation and Coding Scheme (PT-RS) |
| mac_dl_mcs2 | Secondary DL MCS |
| mac_ul_mcs1 | UL Modulation and Coding Scheme |
| mac_ul_mcs2 | Secondary UL MCS |
| mac_pusch_snr | PUSCH Signal-to-Noise Ratio |
| mac_pucch_snr | PUCCH Signal-to-Noise Ratio |
| mac_phr | Power Headroom |
| mac_wb_cqi | Wideband Channel Quality Indicator |
| rlc_txpdu_pkts | Transmitted RLC PDUs |
| rlc_txpdu_bytes | Bytes transmitted at RLC |
| rlc_txpdu_retx_pkts | Retransmitted RLC PDUs |
| rlc_txpdu_retx_bytes | Bytes retransmitted |
| rlc_txbuf_occ_bytes | TX buffer occupancy (bytes) |
| rlc_rxpdu_pkts | Received RLC PDUs |
| rlc_rxpdu_bytes | Bytes received at RLC |
| rlc_rxpdu_dup_pkts | Duplicate RLC PDUs |
| rlc_rxpdu_dd_pkts | Dropped RLC PDUs |
| rlc_rxbuf_occ_bytes | RX buffer occupancy (bytes) |
| rlc_txsdu_pkts | Transmitted SDUs |
| rlc_txsdu_bytes | Transmitted SDU bytes |
| rlc_txsdu_avg_time_to_tx | Average SDU time to MAC (µs) |
| rlc_txsdu_wt_us | Head-of-line SDU delay |
| rlc_rxsdu_pkts | Received SDUs |
| rlc_rxsdu_bytes | Received SDU bytes |
| pdcp_txpdu_pkts | Transmitted PDCP PDUs |
| pdcp_txpdu_bytes | Transmitted PDCP bytes |
| pdcp_rxpdu_pkts | Received PDCP PDUs |
| pdcp_rxpdu_bytes | Received PDCP bytes |
| pdcp_rxpdu_oo_pkts | Out-of-order PDCP PDUs |
| pdcp_rxpdu_dd_pkts | Discarded PDCP PDUs |
| kpm_drb_ue_thp_dl | UE Downlink throughput |
| kpm_drb_ue_thp_ul | UE Uplink throughput |
| kpm_rru_prb_used_dl | Used DL PRBs |
| kpm_rru_prb_used_ul | Used UL PRBs |
| kpm_rru_prb_tot_dl | Total DL PRBs |
| kpm_rru_prb_tot_ul | Total UL PRBs |

---

## Persistent Anomaly Label

| Column | Description |
|---|---|
| persistent_anomaly | Binary label indicating persistent interference (1/True = anomaly, 0 = normal) |

### Persistent Anomaly Configuration (capture settings)

| Parameter | Value |
|---|---:|
| p0_nominal | -96 |
| max_rxgain | 114 |
| att_tx | 0 |
| att_rx | 0 |

---

## Known limitations
- Captured in a controlled indoor Faraday cage setup (< 1 m distance).
- Single UE scenario.
- Vendors are hidden.

---

## Changelog
- **v1.0 (2026-01-16):** Initial release.
