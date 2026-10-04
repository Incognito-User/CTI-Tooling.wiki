# CTI‑CVE‑EnrichmentEngine.ps1  
Version: 4.0  
Maintainer: Sr. Vulnerability Threat Intelligence Analyst

## Overview
CTI‑CVE‑EnrichmentEngine.ps1 is the primary CVE enrichment pipeline in the CTI‑Tooling framework.  
It aggregates multiple intelligence sources, evaluates organizational relevance, and produces structured,
defensible CTI output for triage, prioritization, reporting, and downstream hunt‑guidance generation.

This script is the **single source of truth** for all CVE enrichment.  
Generate‑HuntGuidance.ps1 consumes this output and transforms it into persona‑specific hunt guidance.

---

# Capabilities

### Threat & Vulnerability Intelligence
- CVSSv4 scoring and vector extraction  
- EPSS ingestion (score + percentile)  
- CISA KEV integration (including ransomware‑use flag)  
- Exploit intelligence (Metasploit, Exploit‑DB, PoCs)  
- CWE extraction and normalization  
- MITRE ATT&CK technique mapping  

### Environment Context Evaluation
- Asset context ingestion (Exposure, PrereqComplexity, BusinessCriticality)  
- Technology stack relevance scoring  
- `TechStackEvaluated` flag to distinguish “not relevant” vs “not evaluated”  

### CTI Prioritization
- Zero Tolerance escalation  
- Priority scoring (P1–P5)  
- Combined risk framing (KEV, EPSS, exploit intel, exposure, criticality)

### Output & Reporting
- Per‑CVE JSON logs (Schema v3.0)  
- Excel workbook output (bulk mode)  
- Verbose logging for analyst transparency  
- Optional overwrite mode for repeated runs  

---

# Output Schema (v3.0)

CTI‑CVE‑EnrichmentEngine produces JSON consumed by Generate‑HuntGuidance.ps1.  
This schema is defined in the **Schema Contract** page.

### New fields in Schema v3.0:
- `TechStackEvaluated` — distinguishes “not relevant” from “not evaluated”  
- Expanded `ExploitIntel` array  
- Normalized `AttackTechniques` array  
- Improved KEV/EPSS structure  

### JSON Output Directory
Default: `./output/logs/`
Configurable: `-JsonOutputDir <path>`

---

# Usage Examples

## Single CVE Enrichment
```.\CTI-CVE-EnrichmentEngine.ps1 -SingleCve CVE-2024-12345 -OutputXlsxFile .\output\single_output.xlsx```


## Bulk CVE Enrichment
Create `cves.txt` with one CVE per line.

```.\CTI-CVE-EnrichmentEngine.ps1 -InputCveFile .\input\cves.txt -OutputXlsxFile .\output\bulk_output.xlsx```


## Bulk + Asset Context
Example asset_context.csv: 
```
CveId,Exposure,PrereqComplexity,BusinessCriticality
CVE-2024-3094,External,Low,High
CVE-2023-34362,Internal,Medium,High
```
Run: ```.\CTI-CVE-EnrichmentEngine.ps1 -InputCveFile .\input\cves.txt -AssetContextCsv .\input\asset_context.csv -OutputXlsxFile .\output\bulk_output.xlsx```

## Bulk + Tech Stack Relevance
Example TechStack.json:
```json
{
  "OperatingSystems": ["Windows Server 2019", "Ubuntu 22.04"],
  "Applications": ["Apache HTTP Server", "MOVEit Transfer"],
  "Cloud": ["Azure"],
  "Databases": ["PostgreSQL"]
}
```


## Bulk + Tech Stack Relevance
Example TechStack.json:
```json
{
  "OperatingSystems": ["Windows Server 2019", "Ubuntu 22.04"],
  "Applications": ["Apache HTTP Server", "MOVEit Transfer"],
  "Cloud": ["Azure"],
  "Databases": ["PostgreSQL"]
}
```
Run: ```.\CTI-CVE-EnrichmentEngine.ps1 -InputCveFile .\input\cves.txt -TechStackFile .\input\TechStack.json -OutputXlsxFile .\output\bulk_output.xlsx  -WritePerCveJson```

# Output Files
**Excel Workbook**
Includes:
* CTI summary sheet
* Error sheet
* Priority scoring
* Exploit intel indicators
* ATT&CK mapping
* EPSS/KEV fields

**Per-CVE JSON Logs**
Written to:```./output/logs/CVE-*.json```

These JSON files are consumed by Generate‑HuntGuidance.ps1.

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

# Notes
* CTI-CVE-EnrichmentEngine is responsible for **_all enrichment logic_**.
* Generate-HuntGuidance.ps1 is a **_renderer only_** and does not perform enrichment.
* Detection Engineering maintains hunt_content.json.
* Schema v3.0 is required for Generate-HuntGuidance.

For details on the JSON schema, see the **Schema Contract** page.
For hunt content structure, see **Hunt Content Specification**.
For full pipeline overview, see **Workflow & Architecture**.
