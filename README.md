# Corporate Threat Hunting & Traffic Analysis with Splunk

## 📌 Project Overview
This project demonstrates advanced threat hunting and network security analytics utilizing **Splunk Enterprise (v10.2.2)** and the **CIDDS-001 Dataset**. By indexing and parsing network flow data, this repository showcases how to identify anomalous connections, isolate targeted infrastructure (`EXT_SERVER`), and map threat velocity over time.

## 🛠️ Tech Stack & Tools
* **SIEM:** Splunk Enterprise (Search & Reporting)
* **Query Language:** Splunk Search Processing Language (SPL)
* **Dataset:** CIDDS-001 (Coburg Intrusion Detection Data Set)

---

## 🔍 Step-by-Step Investigation Walkthrough

### Phase 1: Data Ingestion & Field Profiling
Our first step was validating the integrity of the ingested data within the index. We inspected the CSV sourcetype structure, timeline distributions, and identified key interesting fields like `attackDescription`, `attackID`, and `attackType`.

<img src="splunk enterprise 1.0.png" alt="Data Ingestion Timeline" width="900px">
<img src="splunk enterprise 2.0.png" alt="Field Discovery" width="900px">
<img src="splunk enterprise 3.0.png" alt="Sourcetype Mapping" width="900px">

---

### Phase 2: Threat Profiling & Baseline Analysis
By aggregating occurrences of `attackID`, we isolated the frequency of validated malicious traffic vs. background noise. The transforming `top` command shows the exact breakdown of threat signatures within our index.

<img src="splunk enterprise 4.0.png" alt="Attack ID Bar Chart View" width="900px">
<img src="splunk enterprise 5.0.png" alt="Attack ID Statistics Data Table" width="900px">

---

### Phase 3: Infrastructure Target Identification
Filtering by destination addresses revealed that a specific external server asset (`EXT_SERVER`) took the brunt of the anomalous traffic, trailing closely behind the main internal OpenStack network block.

<img src="splunk enterprise 6.0.png" alt="Destination IP Analysis Chart" width="900px">
<img src="splunk enterprise 7.0.png" alt="Target Infrastructure Heatmap" width="900px">
<img src="splunk enterprise 8.0.png" alt="Target Statistics" width="900px">

---

### Phase 4: Connection Duration Anomalies
Analyzing the connection `Duration` metric allowed us to profile traffic types. While the vast majority of normal traffic wraps up in milliseconds, extreme outliers or rapid 0.000s connection attempts point directly to automated scripts.

<img src="splunk enterprise 9.0.png" alt="Connection Duration Column Chart" width="900px">
<img src="splunk enterprise 10.0.png" alt="Duration Outlier Isolation" width="900px">

---

### Phase 5: Chronological Attack Velocity & Splunk Optimization
When analyzing long-term attack trends over a multi-month period, fine-tuning the `timechart` command was necessary to prevent performance degradation from high-cardinality row limits. Mapping the event counts dynamically reveals sharp tactical attack clusters across late 2025 and early 2026.

<img src="splunk enterprise 11.0.png" alt="Row Limit Error and Resolution" width="900px">
<img src="splunk enterprise 12.0.png" alt="Timechart Optimization" width="900px">
<img src="splunk enterprise 13.0.png" alt="Attack Clusters Timeline" width="900px">

---

### Phase 6: Deep Dive Inspection of Malicious Traffic
Finally, we isolated specific malicious traffic spikes to look at raw log strings. This allowed us to view raw payload sizes, flag combinations (`.A.P.S.`), and confirm the correlation between high connection velocity and `suspicious` classifications.

<img src="splunk enterprise 14.0.png" alt="Raw Event Filter" width="900px">
<img src="splunk enterprise 15.0.png" alt="TCP Flag Analysis" width="900px">
<img src="splunk enterprise 16.0.png" alt="Final Investigative Dashboard Panel" width="900px">
<img src="splunk enterprise 17.0.png" alt="Data Summary Conclusion" width="900px">
