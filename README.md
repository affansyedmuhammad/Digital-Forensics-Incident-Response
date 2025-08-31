# Digital Forensics & Incident Response (DFIR) – Portfolio & Final Project

## 📘 Course Overview

This repository documents my work throughout the **Digital Forensics and Incident Response (DFIR)** course, focusing on investigating real-world attack scenarios, analyzing disk and memory images, recovering deleted data, and understanding adversarial tradecraft. Each assignment emphasized forensic soundness, tool proficiency, and structured reporting.

---

## 🧰 Tools & Technologies Used

- **Forensic Suites:** Autopsy, FTK Imager  
- **Network Analysis:** Wireshark, tcpdump 
- **VeraCrypt**
- **ExifTool**
- **Python (2.7 & 3.x)**
- **Registry & Metadata:** Windows Registry Explorer, `$MFT`, `$LogFile`  
- **Validation:** Hashing (MD5/SHA1), integrity checks  
- **Memory Forensics:** Volatility 3 

---

## 📂 Course Work Highlights

### 1. 📱 Mobile Forensics & Data Acquisition
- Practiced logical and physical evidence extraction from mobile devices.  
- Recovered SMS, call logs, geolocation data, and app artifacts.  
- Ensured forensic integrity through hashing and chain-of-custody validation.  

### 2. 📥 Data Collection & Evidence Preservation
- Collected volatile (memory, network traffic) and non-volatile (disk images, logs) evidence.  
- Applied industry tools to capture system snapshots with integrity validation.  
- Documented forensic acquisition workflows for reproducibility.  

### 3. 📊 Mobile Application & Cloud Artifacts Analysis
- Investigated mobile/cloud app artifacts, cached credentials, and deleted chat data.  
- Correlated application activity with OS-level logs to build activity timelines.  
- Identified risks of insecure app storage and weak authentication practices.  

### 4. 🧑‍💻 Network Forensics: Beacon Analysis of Staged Malware
- Extracted executables from network captures using Wireshark object reconstruction.  
- Conducted controlled execution to observe runtime behavior.  
- Identified beacon traffic designed to simulate adversary communication.  

### 5. 🖥️ System Forensics: Execution Trace Reconstruction
- Analyzed Prefetch files, Registry hives, and run history to detect program execution.  
- Identified traces of deleted binaries and anti-forensic behavior.  
- Reconstructed execution timelines by correlating registry and file system artifacts.  

### 6. 🗃️ Deleted File Analysis & Reconstruction
- Located fragments of deleted executables in `$MFT` and unallocated space.  
- Recovered build artifacts (`.pkg`, `.pyz`, `.manifest`) from packaged executables.  
- Reconstructed malware source code and validated recovered artifacts with hashing. 

---

## Final Project: Windows XP Malware Analysis

### 🎯 Objective

Investigate a Windows XP disk image to:

- Identify the final malware variant
- Analyze its behavior in a sandbox
- Recover deleted artifacts
- Mount and decrypt hidden VeraCrypt volumes
- Correlate Prefetch, registry, and MFT data
- Maintain forensic soundness throughout the investigation

---

## 🛠️ Tools & Techniques

- **Autopsy**: Disk image analysis, Prefetch, registry, $MFT
- **Wireshark**: Network traffic monitoring, PCAP inspection
- **VeraCrypt**: Encrypted volume mounting
- **ExifTool**: Metadata analysis (JPEG/GPS)
- **pyinstxtractor.py**: Extracted malware from PyInstaller packages
- **Hex editors**: File signature validation and header inspection
- **Python (2.7/3.x)**: Static code analysis, decoding utilities

---

## 📈 Key Artifacts Analyzed

- Staged Malware files
- Disguised VeraCrypt container
- Process Explorer detection logic within the malware
- Encrypted beacon URLs and staged network behavior

---

## ✅ Deliverables

- 🧾 **Structured Investigation Notes**  
  Detailed documentation of investigative methodology, tool usage, and findings.

- 📌 **Timeline Reconstruction Summary**  
  Chronological mapping of adversary actions using $MFT, Prefetch, and Registry data.

- 🧪 **Sandbox Analysis Results**  
  Observed outbound C2 beacons from malware samples and recorded anti-analysis behaviors.

- 🧠 **Skill Matrix Mapping**  
  Internal tracker mapping course activities to DFIR tools and techniques.

- 🔒 **Confidential Academic Report (Private)**  
  A complete final report (retained privately for academic use) with embedded screenshots, analysis, and conclusions — **not shared publicly to comply with course integrity policies**.

---

## 🧠 Skills Demonstrated

- Disk image triage & recovery  
- Encrypted container detection & decryption  
- Malware reverse engineering (static + dynamic)  
- Registry and Prefetch forensic analysis  
- File carving & anti-forensics recognition  
- Network forensics and C2 beacon tracing  
- Timeline construction and case documentation


## 🧾 License

This content is part of academic coursework and is shared for portfolio and educational purposes only.
