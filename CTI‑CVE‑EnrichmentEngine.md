# Generate‑HuntGuidance.ps1  
Version: 5.2  
Maintainer: Sr. Vulnerability Threat Intelligence Analyst

## Overview
Generate‑HuntGuidance.ps1 is the second stage of the CTI‑Tooling pipeline.  
It consumes enriched CVE JSON produced by **CTI‑CVE‑EnrichmentEngine.ps1** and merges it with **hunt_content.json** (maintained by Detection Engineering) to produce persona‑specific hunt guidance.

This script performs **no enrichment**.  
It is a **renderer**, transforming structured CTI context into actionable guidance for SOC, Threat Hunting, and CTI teams.

---

# Purpose
Generate‑HuntGuidance.ps1 provides:

- SOC triage guidance  
- Threat hunter hypotheses and investigative pivots  
- CTI analyst summaries and risk framing  
- ATT&CK‑aligned detection pivots  
- Log source recommendations  
- Behavioral indicators  
- Query ideas for SIEM platforms  
- Combined KEV + EPSS hunt priority  
- Persona‑specific output formats (Text / JSON)

This ensures consistent, defensible, and role‑appropriate guidance across the entire detection lifecycle.

---

# Inputs

## 1. Enrichment JSON (Required)
Produced by **CTI‑CVE‑EnrichmentEngine.ps1**  
Must conform to **Schema v3.0**.

Contains:
- CVSSv4  
- EPSS  
- KEV  
- Exploit intel  
- ATT&CK techniques  
- Tech stack relevance  
- Asset context  
- Priority scoring  
- Telemetry hints  
- HuntProfile (optional)

## 2. hunt_content.json (Required)
Maintained by Detection Engineering.

Contains:
- LogSources  
- Indicators  
- QueryIdeas  
mapped to ATT&CK technique IDs.

This file allows DE to update hunt content without modifying CTI scripts.

---

# Personas

Generate‑HuntGuidance.ps1 supports three personas:

## SOC Persona
Focused on:
- Triage  
- Detection pivots  
- Log source pivots  
- Telemetry hints  
- High‑signal indicators  

Designed for rapid operational response.

---

## Hunter Persona
Focused on:
- Hypothesis‑driven hunting  
- Behavioral indicators  
- Investigative questions  
- Technique chaining  
- Exploit behavior analysis  

Designed for proactive threat hunting.

---

## CTI Persona
Focused on:
- Threat context  
- Exploit availability  
- Risk framing  
- Business impact  
- ATT&CK technique justification  
- CVSSv4 + EPSS + KEV interpretation  

Designed for intelligence reporting and leadership communication.

---

# Hunt Priority Model

Generate‑HuntGuidance.ps1 computes **Hunt Priority** using:

- KEV status  
- EPSS percentile  
- Exploit intel  
- Exposure  
- Business criticality  

Thresholds:
- ≥ 0.90 EPSS percentile → High  
- ≥ 0.50 EPSS percentile → Medium  
- Otherwise → Low  
- KEV → Always High  

This complements the **Engine Priority (P1–P5)** produced by CTI‑CVE‑EnrichmentEngine.

---

# Output Formats

## Text Output
Human‑readable persona‑specific guidance.

## JSON Output
Structured output for:
- SIEM ingestion  
- Automation  
- Ticketing systems  
- Reporting pipelines  

---

# Usage Examples

## SOC Persona (Text)
```
.\Generate-HuntGuidance.ps1 -Cve CVE-2021-44221 -EnrichmentJson .\output\logs\CVE-2021-44221.json -HuntContentJson .\content\hunt_content.json -Persona SOC -Format Text
```
## Hunter Persona (JSON)
```
.\Generate-HuntGuidance.ps1 -Cve CVE-2021-44221 -EnrichmentJson .\output\logs\CVE-2021-44221.json -HuntContentJson .\content\hunt_content.json
-Persona Hunter -Format Json
```

## CTI Persona (Text)
```
.\Generate-HuntGuidance.ps1 -Cve CVE-2021-44221 -EnrichmentJson .\output\logs\CVE-2021-44221.json -HuntContentJson .\content\hunt_content.json
-Persona CTI -Format Text
```

---

# Hunt Content Integration

Generate‑HuntGuidance merges:
- ATT&CK techniques from enrichment JSON  
with  
- Technique‑level pivots from hunt_content.json

This allows:
- CTI to maintain enrichment logic  
- DE to maintain detection logic  
- Both teams to collaborate without code changes

---

# Required Schema Version

Generate‑HuntGuidance.ps1 requires:

**CTI‑CVE‑EnrichmentEngine Schema v3.0**

Required fields include:
- AttackTechniques  
- ExploitIntel  
- TechStackEvaluated  
- Priority  
- TelemetryHints  
- EPSS  
- KEV  

See **Schema Contract** page for full details.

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

- This script does **not** perform enrichment.  
- All enrichment must come from CTI‑CVE‑EnrichmentEngine.  
- hunt_content.json is owned by Detection Engineering.  
- Persona output ensures consistent communication across SOC, Hunting, and CTI.  
- Hunt Priority complements Engine Priority for operational decision‑making.

For schema details, see **Schema Contract**.  
For hunt content structure, see **Hunt Content Specification**.  
For full pipeline overview, see **Workflow & Architecture**.



