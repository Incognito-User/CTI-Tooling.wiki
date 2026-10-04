# CTI‑Tooling Documentation  
Version: 3.0  
Maintainer: Sr. Vulnerability Threat Intelligence Analyst

## Overview
CTI‑Tooling is a modular, automation‑ready pipeline for transforming raw CVE identifiers into enriched intelligence, persona‑specific hunt guidance, and (eventually) exploitation monitoring.

This project is designed for:
- Cyber Threat Intelligence (CTI) teams  
- Detection Engineering (DE) teams  
- SOC Analysts  
- Threat Hunters  
- Security leadership seeking structured vulnerability intelligence  

The tooling is built around a **JSON‑first architecture**, strict schema contracts, and a clean separation of responsibilities between CTI and DE.

---

# Pipeline Summary
```
Raw CVEs
↓
CTI‑CVE‑EnrichmentEngine
↓
Generate‑HuntGuidance
↓
Monitor‑Exploitation (In Development)
```


Each stage is independent, reusable, and designed for bulk processing.

---

# Included Tools

### **1. CTI‑CVE‑EnrichmentEngine**
Enriches raw CVEs with:
- NVD metadata  
- CVSSv4 scoring  
- CWE classification  
- EPSS  
- KEV  
- Exploit intelligence  
- Tech stack relevance  
- Priority scoring  

Outputs Schema v3.0 JSON + Excel.

### **2. Generate‑HuntGuidance**
Consumes enriched JSON and produces persona‑specific guidance for:
- SOC  
- Threat Hunters  
- CTI  

Merges ATT&CK techniques with DE‑owned hunt_content.json.

### **3. Monitor‑Exploitation (In Development)**
Tracks real‑time exploitation activity:
- Exploit‑DB  
- Metasploit  
- PoCs  
- KEV exploitation  
- Threat actor campaigns  

---

# Documentation Pages

### **Architecture & Setup**
- [Workflow & Architecture](Workflow-&-Architecture)  
- [Installation & Requirements](Installation-&-Requirements)

### **Core Pipeline**
- [CTI‑CVE‑EnrichmentEngine](CTI-CVE-EnrichmentEngine)  
- [Schema Contract](Schema-Contract)  
- [Generate‑HuntGuidance](Generate-HuntGuidance)  
- [Hunt Content Specification](Hunt-Content-Specification)

### **Examples & Advanced**
- [Example Case: CVE‑2021‑44221](Example-Case-CVE-2021-44221)  
- [Monitor‑Exploitation](Monitor-Exploitation)

---

# Purpose
This project provides a standardized, repeatable workflow for CTI teams to:

- Enrich vulnerabilities at scale  
- Produce consistent persona‑specific guidance  
- Integrate ATT&CK techniques with DE‑owned content  
- Track exploitation activity  
- Support SOC, Hunting, and CTI operations  
- Enable automation and dashboarding  

The goal is to create a **single source of truth** for vulnerability intelligence across the organization.

---

# Quick Start

1. Add CVEs to `input/cves.txt`  
2. Run `CTI-CVE-EnrichmentEngine.ps1`  
3. Review JSON logs in `output/logs/`  
4. Run `Generate-HuntGuidance.ps1`  
5. Review persona outputs  
6. (Optional) Monitor exploitation activity  

---

# Notes
- All tooling requires PowerShell 7+  
- Schema v3.0 is mandatory  
- hunt_content.json is maintained by Detection Engineering  
- CTI owns enrichment; DE owns detection logic  
- Persona outputs adapt automatically based on ATT&CK techniques
