# Workflow & Architecture  
Version: 3.0  
Maintainer: Sr. Vulnerability Threat Intelligence Analyst

## Overview
The CTI‑Tooling pipeline is designed as a modular, three‑stage architecture that transforms raw CVE identifiers into enriched intelligence, persona‑specific hunt guidance, and (eventually) exploitation monitoring.

Each stage is independent, reusable, and built for automation at scale.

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

Each stage consumes the output of the previous one, forming a complete CTI → Detection → Hunting workflow.

---

# Stage 1 — CTI‑CVE‑EnrichmentEngine

## Purpose
Enrich raw CVEs with:
- NVD metadata  
- CVSSv4 scoring  
- CWE classification  
- EPSS scores  
- KEV status  
- Exploit intelligence (Exploit‑DB, Metasploit, PoCs)  
- Asset context (optional)  
- Tech stack relevance (optional)  
- Priority scoring (ZeroTolerance, P1–P5)

## Inputs
- `cves.txt`  
- `TechStack.json` (optional)  
- `asset_context.csv` (optional)  
- NVD API key (optional)

## Outputs
- Per‑CVE JSON logs (Schema v3.0)  
- Bulk Excel workbook  
- Verbose logs

## Architecture Notes
- JSON‑first design  
- Modular enrichment functions  
- Cross‑platform PowerShell 7+  
- TechStackEvaluated flag added in Schema v3.0  
- ExploitIntel array expanded in Schema v3.0

---

# Stage 2 — Generate‑HuntGuidance

## Purpose
Convert enriched CVE JSON into actionable guidance for:
- SOC Analysts  
- Threat Hunters  
- CTI Analysts  

## Inputs
- Enrichment JSON from Stage 1  
- `hunt_content.json` (Detection Engineering)

## Outputs
- Persona‑specific JSON guidance  
- Text output  
- Optional SIEM stubs (Sentinel, Splunk, Elastic)

## Architecture Notes
- Persona‑driven rendering engine  
- ATT&CK technique merge with hunt_content.json  
- Hunt Priority model (KEV + EPSS + exploit intel)  
- Strict Schema v3.0 dependency  
- No enrichment logic — renderer only

---

# Stage 3 — Monitor‑Exploitation (In Development)

## Purpose
Track real‑time exploitation activity for enriched CVEs.

## Planned Capabilities
- Exploit‑DB ingestion  
- Metasploit module detection  
- KEV exploitation correlation  
- PoC discovery (GitHub, blogs, research)  
- Threat actor campaign mapping  
- Exploitation timeline generation  

## Architecture Notes (Planned)
- Event‑driven ingestion  
- Threat actor correlation engine  
- Exploit intelligence normalization  
- Dashboard‑ready JSON output  

---

# Data Flow Architecture
```
+------------------------------+
| Raw CVEs (cves.txt)          |
+-------------+----------------+
|
v
+------------------------------+
| CTI-CVE-EnrichmentEngine     |
| - NVD API                    |
| - EPSS                       |
| - KEV                        |
| - Exploit Intel              |
| - TechStack.json             |
| - asset_context.csv          |
+-------------+----------------+
|
v
+------------------------------+
| Generate-HuntGuidance        |
| - Persona: SOC/Hunter/CTI    |
| - ATT&CK Mapping             |
| - Log Source Guidance        |
| - Detection Pivots           |
| - Hunt Priority (KEV+EPSS)   |
+-------------+----------------+
|
v
+------------------------------+
| Monitor-Exploitation         |
| (In Development)             |
+------------------------------+
```

---

# Design Principles

### 1. **Modular**
Each script is standalone and reusable.

### 2. **JSON‑First**
All outputs are structured for automation, ingestion, and dashboards.

### 3. **Cross‑Platform**
PowerShell 7+ ensures compatibility across Windows, macOS, and Linux.

### 4. **Persona‑Driven**
Guidance adapts to SOC, Hunter, or CTI roles.

### 5. **Bulk‑Ready**
All scripts support large CVE sets without manual intervention.

### 6. **Separation of Responsibilities**
- CTI owns enrichment  
- DE owns hunt content  
- Generate‑HuntGuidance merges both  
- Monitor‑Exploitation tracks real‑world exploitation

---

# Recommended Folder Structure
```
CTI-Tooling/
│
├── src/
│   ├── CTI-CVE-EnrichmentEngine.ps1
│   ├── Generate-HuntGuidance.ps1
│   └── content/
│       └── hunt_content.json
│
├── input/
│   ├── cves.txt
│   ├── asset_context.csv
│   └── TechStack.json
│
├── output/
│   ├── bulk_output.xlsx
│   └── logs/
│       └── CVE-*.json
│
└── docs/
├── Schema-Contract.md
├── Hunt-Content-Specification.md
└── Workflow-&-Architecture.md
```

---

# Notes
- CTI‑CVE‑EnrichmentEngine is the authoritative source for enrichment.  
- Generate‑HuntGuidance is a renderer only.  
- Detection Engineering maintains hunt_content.json.  
- Schema v3.0 is required for compatibility.  
- Monitor‑Exploitation will complete the pipeline once released.




