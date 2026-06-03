# Corporate Threat Hunting & Traffic Analysis with Splunk

## 📌 Project Overview
This project demonstrates advanced threat hunting and network security analytics utilizing **Splunk Enterprise (v10.2.2)** and the **CIDDS-001 Dataset**. By indexing and parsing network flow data, this repository showcases how to identify anomalous connections, isolate targeted infrastructure (`EXT_SERVER`), and map threat velocity over time.

## 🛠️ Tech Stack & Tools
* **SIEM:** Splunk Enterprise (Search & Reporting)
* **Query Language:** Splunk Search Processing Language (SPL)
* **Dataset:** CIDDS-001 (Coburg Intrusion Detection Data Set)

---

## 🔍 Investigation Walkthrough & Insights

### 1. Attack Profiling
By aggregating occurrences of `attackID`, we isolated the frequency of validated malicious traffic vs. background noise. The transforming `top` command shows the exact breakdown of threat signatures within our index.

<img src="documentation/splunk enterprise 1.0.png" alt="Attack ID Distribution Chart" width="900px">

---

### 2. Infrastructure Target Identification
Filtering by destination addresses revealed that a specific external server asset (`EXT_SERVER`) took the brunt of the anomalous traffic, trailing closely behind the main internal OpenStack network block.

<img src="documentation/splunk enterprise 2.0.png" alt="Destination IP Target Analysis" width="900px">

---

### 3. Connection Duration Anomalies
Analyzing the connection `Duration` metric allowed us to profile traffic types. While the vast majority of normal traffic wraps up in milliseconds, extreme outliers or rapid 0.000s connection attempts point directly to automated scripts.

<img src="documentation/splunk enterprise 3.0.png" alt="Connection Duration Distribution" width="900px">

---

### 4. Chronological Attack Velocity & Splunk Optimization
When analyzing long-term attack trends over a multi-month period, fine-tuning the `timechart` command was necessary to prevent performance degradation from high-cardinality row limits. Mapping the event counts dynamically reveals sharp tactical attack clusters across late 2025 and early 2026.

<img src="documentation/splunk enterprise 10.0.png" alt="Attack Velocity Over Time Timeline" width="900px">
