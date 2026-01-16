# RAN KPI & Configuration Dataset (n78, multi-cell interference)

## Summary
This dataset contains 1-second granularity time-series measurements from a 5G laboratory setup on band n78. It includes RAN configuration parameters (e.g., PRBs, gains, center frequency, TDD pattern) alongside key MAC-layer KPIs (ACK/NACK, bitrate, MCS, SNR, LDPC iterations). It is intended for tasks such as configuration-to-KPI modeling, tuning/optimization, and control.

---

## Dataset Information

* **producer/Owner:** BubbleRAN  
* **consumer:** Nvidia  
* **author:** Ali Yaghoubian  
* **version:** 1.0  
* **grade:** dev  
* **license:** CC BY-SA 4.0  
* **License URL:** https://creativecommons.org/licenses/by-sa/4.0/  
* **copyright:** BubbleRAN 2025  
* **date produced:** 2025-02  
* **last updated:** 2025-05  
* **Data format:** csv  
* **duration:** minutes to hours  
* **granularity:** 1s  
* **location:** Sophia-Antipolis, France  
* **GPS:** 43.61450248594201, 7.071039166117449  
* **Contact:** info@bubbleran.com  

---

## 5G Configuration

**RAN Vendor:** hidden  
- **Radio Frontend:** SDR  
- **Band:** n78  

**CN Vendor:** hidden  
**IMS Vendor:** hidden  
**UE:** Google Pixel 5 and Quectel RM5xxG  

---

## Dataset Scenario

| Attribute | Specification |
|---|---|
| Environment | Laboratory, indoor |
| Interference | Multi-cell interference present |
| User Equipment (UE) | Single UE - Google Pixel 5 and Quectel RM5xxG |
| Line-of-Sight (LoS) | 1-3 m between UE and gNB |
| Mobility | UE is stationary (no mobility) |
| Traffic Model | Downlink TCP traffic is generated using iperf, with the Cubic congestion-control algorithm. |

---

## Files

- `data/raw/` – full dataset CSV file(s)
- `schema/data_dictionary.md` – definitions, units, and notes for all columns
- `metadata.yaml` – machine-readable dataset metadata

---

## KPI (columns)

| Name | Description |
|---|---|
| DL_NACK | Number of DL retransmissions (retx) requested by the UE (due to failed DL reception; i.e., DL NACK count). |
| DL_ACK | Number of successful DL transmissions (i.e., DL transport blocks acknowledged by the UE). |
| DL_Bitrate | Average downlink bitrate measured at the MAC layer (bits per second). |
| DL_MCS | Modulation and coding scheme used for downlink transmissions. |
| UL_SNR | Measured UL signal-to-noise ratio. |
| UL_MCS | Modulation and coding scheme used for uplink transmissions. |
| UL_NACK | Number of retransmissions requested by the gNB (due to failed UL reception; i.e., UL NACK count). |
| UL_ACK | Number of UL transport blocks received without error (i.e., UL ACK count). |
| UL_Bitrate | Uplink bitrate measured at the MAC layer (bits per second). |
| LDPC_iter | Number of iterations used in the LDPC decoder for each decoding attempt. |

> Column naming note: in the CSV, prefer snake_case (e.g., `dl_bitrate`) for consistency. The schema defines the exact names.

---

## Configuration / Dataset parameters (columns)

| Name | Description |
|---|---|
| P0_Nominal | Nominal power offset |
| DL_PRB | Number of Physical Resource Blocks (PRBs) in downlink |
| UL_PRB | Number of Physical Resource Blocks (PRBs) in uplink |
| TX_gain | Transmit gain |
| RX_gain | Receive gain |
| Power_Ramping_Step | Power increase step in random access procedure |
| LDPC_Iterations | Number of iterations in the LDPC decoder |
| Center_Frequency | Center frequency of the NR carrier (Hz) |
| PMAX | Maximum UE transmit power (dBm) |
| TDD_Pattern | TDD UL/DL configuration |

---

## Known limitations
- Captured in a laboratory environment; results may not generalize to outdoor / mobility scenarios.
- Vendors are hidden.
- Duration varies from minutes to hours depending on capture.

---

## Changelog
- **v1.0 (2025-05):** Initial release.
