# IT Security Dashboard (Excel)

An interactive Excel Macro-Enabled Dashboard (`IT_Security_Dashboard.xlsm`) built to analyze enterprise IT network telemetry, system performance, firewall actions, and security threat indicators across departments, operating systems, protocols, and device types.

## Overview

- **Dataset Size:** 50,000 event records (`IT_Dataset`, `A1:AI50001`)
- **Date Range:** `2025-11-20` to `2026-02-18`
- **Unique Users:** 50,000
- **Unique Devices:** 49,849
- **Unique IPs:** 1,778
- **Protocols Covered:** 10
- **Applications Covered:** 12
- **Malicious Events Detected:** 1,481
- **Average CPU Usage:** 45.07%
- **Average Memory Usage:** 59.53%
- **Average Threat Score:** 8.03

## Workbook Structure

| Sheet Name | Purpose |
| :--- | :--- |
| `dashboard` | Interactive visual dashboard with charts and slicers |
| `pivot tables` | PivotTables backing the dashboard visualizations |
| `IT_Dataset` | Full 50,000-row IT & security telemetry dataset |
| `Summary` | High-level KPI and dataset summary metrics |
| `By_Department` | Department-level breakdown (device count, avg CPU/Memory, avg threat score, malicious events) |
| `Malicious_Events` | Filtered subset of the 1,481 flagged malicious events |
| `Hourly_Activity` | 24-hour activity count, average CPU usage, and average threat score |

## Dashboard Visualizations

- **Network Bandwidth by Protocol**
- **OS Vulnerability Analysis**
- **Threat Score by Device Type**
- **Department Firewall Analysis**
- **Malicious Event By Department**

## Department Breakdown

| Department | Device Count | Avg CPU (%) | Avg Memory (%) | Avg Threat Score | Malicious Events |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Engineering | 7,077 | 45.34 | 59.52 | 7.99 | 198 |
| Finance | 7,007 | 44.93 | 59.56 | 8.04 | 208 |
| HR | 7,133 | 44.67 | 59.44 | 8.21 | 229 |
| IT | 7,200 | 44.83 | 59.60 | 7.98 | 203 |
| Marketing | 7,185 | 45.49 | 59.86 | 8.07 | 216 |
| Operations | 7,353 | 44.98 | 59.46 | 7.94 | 211 |
| Sales | 7,045 | 45.22 | 59.28 | 8.00 | 216 |

## Dataset Fields (`IT_Dataset`)

`USER_ID`, `DEVICE_ID`, `DEVICE_NAME`, `DEVICE_TYPE`, `DEPARTMENT`, `DATE`, `TIME`, `SOURCE_IP`, `DESTINATION_IP`, `SOURCE_PORT`, `DESTINATION_PORT`, `PROTOCOL`, `OPERATING_SYSTEM`, `OS_VERSION`, `BROWSER`, `APPLICATION`, `CPU_USAGE_PERCENT`, `MEMORY_USAGE_PERCENT`, `DISK_USAGE_PERCENT`, `NETWORK_BANDWIDTH_MBPS`, `RESPONSE_TIME_MS`, `PACKET_LOSS_PERCENT`, `JITTER_MS`, `LATENCY_MS`, `THREAT_SCORE`, `VULNERABILITY_SCORE`, `IS_MALICIOUS`, `IS_ENCRYPTED`, `FIREWALL_ACTION`, `GEO_LOCATION`, `TIMEZONE`, `CONNECTION_TYPE`, `SESSION_DURATION_SEC`, `HOUR_OF_DAY`, `IS_BUSINESS_HOURS`

## How to Use

1. Download or clone this repository.
2. Open `IT_Security_Dashboard.xlsm` in **Microsoft Excel** (desktop version recommended for full PivotTable, slicer, and macro support).
3. Click **Enable Content** if prompted to allow macros and interactive controls.
4. Use the slicers on the `dashboard` sheet to filter metrics across departments, protocols, and device categories.
