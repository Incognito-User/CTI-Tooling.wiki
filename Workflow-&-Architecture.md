# Workflow & Architecture

## Overview
CTI‑Tooling is designed as a modular, three‑stage pipeline that transforms raw CVE data into enriched intelligence, persona‑specific hunt guidance, and (eventually) exploitation monitoring.  
Each stage is independent, reusable, and can be automated in bulk workflows.

---

## High‑Level Workflow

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

## Stage 1 — CTI‑CVE‑EnrichmentEngine

### Purpose
Enrich raw CVEs with:
- NVD metadata  
- CWE classification  
- EPSS scores  
- KEV status  
- Vendor advisories  
- Known exploitation indicators  
- Asset context (optional)  
- Tech stack relevance (optional)

### Inputs
- `cves.txt`  
- `TechStack.json` (optional)  
- `asset_context.csv` (optional)  
- NVD API key (optional but recommended)

### Outputs
- JSON files per CVE  
- Bulk Excel workbook  
- Logs

### Architecture Notes
- Modular enrichment functions  
- API‑aware rate‑limit handling  
- Cross‑platform PowerShell 7+  
- JSON‑first design for automation

---

## Stage 2 — Generate‑HuntGuidance

### Purpose
Convert enriched CVE data into actionable guidance for:
- SOC Analysts  
- Threat Hunters  
- CTI Analysts  

### Inputs
- Enrichment JSON from Stage 1  
- Persona selection (`SOC`, `Hunter`, `CTI`)

### Outputs
- Persona‑specific JSON guidance  
- Optional Excel workbook  
- Optional bulk output

### Architecture Notes
- Persona‑driven rendering engine  
- Modular guidance blocks  
- ATT&CK technique mapping  
- Log source recommendations  
- Detection logic scaffolding  
- Investigation pivot suggestions

---

## Stage 3 — Monitor‑Exploitation (In Development)

### Purpose
Track real‑time exploitation activity for enriched CVEs.

### Planned Capabilities
- Exploit‑DB ingestion  
- Metasploit module detection  
- KEV exploitation correlation  
- PoC discovery (GitHub, blogs, research)  
- Threat actor campaign mapping  
- Exploitation timeline generation  

### Architecture Notes (Planned)
- Event‑driven ingestion  
- Threat actor correlation engine  
- Exploit intelligence normalization  
- Dashboard‑ready JSON output  

---

## Data Flow Architecture
```
+---------------------------+
| Raw CVEs (cves.txt)       |
+-------------+-------------+
|
v
+---------------------------+
| CTI-CVE-EnrichmentEngine  |
| - NVD API                 |
| - EPSS                    |
| - KEV                     |
| - Vendor Advisories       |
| - TechStack.json          |
| - asset_context.csv       |
+-------------+-------------+
|
v
+---------------------------+
| Generate-HuntGuidance     |
| - Persona: SOC/Hunter/CTI |
| - ATT&CK Mapping          |
| - Log Source Guidance     |
| - Detection Scaffolding   |
+-------------+-------------+
|
v
+---------------------------+
| Monitor-Exploitation      |
| (In Development)          |
+---------------------------+
```
---

## Design Principles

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

---

## Automation Example

A simple end‑to‑end automation pipeline:

```powershell
pwsh ./CTI-CVE-EnrichmentEngine.ps1 -InputFile ./input/cves.txt -OutputFolder ./output/logs
pwsh ./Generate-HuntGuidance.ps1 -EnrichmentJson ./output/logs -Persona SOC -OutputFile ./output/hunt/soc.json
```
**_ ⚠️ Monitor-Exploitation will be added here once released ⚠️ _**

## Notes
* Monitor-Exploitation is still under development.
* All scripts require PowerShell 7+.
* NVD API key is recommended for bulk enrichment.
* JSON outputs are designed for SIEM/SOAR ingestion. 

