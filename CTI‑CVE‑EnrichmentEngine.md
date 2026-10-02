# CTI‑CVE‑EnrichmentEngine.ps1

## Overview
The CTI‑CVE‑EnrichmentEngine is a full‑featured CVE enrichment pipeline designed for CTI analysts, SOC teams, and automated workflows. It aggregates multiple intelligence sources and produces structured, defensible output for triage, prioritization, and detection engineering.

## Capabilities
- CVSSv4 scoring
- EPSS ingestion
- CISA KEV integration
- Exploit‑intel (Metasploit + Exploit‑DB)
- Tech‑stack relevance scoring
- Asset context evaluation
- MITRE ATT&CK mapping
- Priority scoring (Zero Tolerance, P1–P5)
- Excel workbook output
- Per‑CVE JSON logs (optional)

---

## Usage Examples

### Single CVE
```powershell
.\CTI-CVE-EnrichmentEngine.ps1 -SingleCve CVE-2024-12345 -OutputXlsxFile .\output.xlsx
```

### Step 1 - Bulk CVE Enrichment (Txt File)
Create a file named ```cves.txt``` with ***one CVE per line.***

### Step 2 - Run Bulk Mode
```powershell
.\CTI-CVE-EnrichmentEngine.ps1 -InputCveFile .\cves.txt -OutputXlsxFile .\bulk_output.xlsx
```
This produces:
* A full Excel workbook
* A CTI summary sheet
* An error sheet
* Optional per-CVE JSON logs

## Bulk CVE Enrichment + Asset Context
If you want business-criticality, exposure, or prereq complexity included:

_Example:_ ```asset_context.csv```

```
CveId,Exposure,PrereqComplexity,BusinessCriticality
CVE-2024-3094,External,Low,High
CVE-2023-34362,Internal,Medium,High
CVE-2021-44228,External,Low,Critical
CVE-2020-1472,Internal,Low,Medium
```

**Run with asset context:**
```powershell
.\CTI-CVE-EnrichmentEngine.ps1 `
    -InputCveFile .\cves.txt `
    -AssetContextCsv .\asset_context.csv `
    -OutputXlsxFile .\bulk_output.xlsx
```
## Bulk CVE Enrichment + Tech Stack Relevance
If you want to score CVEs based on your environment's technology stack:

_Example:_ ```TechStack.json```

```
{
  "OperatingSystems": ["Windows Server 2019", "Ubuntu 22.04"],
  "Applications": ["Apache Log4j", "MOVEit Transfer"],
  "Cloud": ["Azure", "AWS"],
  "Databases": ["SQL Server", "PostgreSQL"]
}
```
## Bulk CVE Enrichment + Full Example With All Options
```
.\CTI-CVE-EnrichmentEngine.ps1 `
    -InputCveFile .\cves.txt `
    -AssetContextCsv .\asset_context.csv `
    -TechStackFile .\TechStack.json `
    -OutputXlsxFile .\bulk_output.xlsx `
    -OverwriteOutput `
    -WritePerCveJson
```

## Optional Flags: ##
* ```-OverwriteOutput``` -> Replaces existing XLSX.
* ```-WritePerCveJson``` -> Writes individual JSON files per CVE.
* ```-Verbose``` -> Prints detailed processing logs.

## Recommended Folder Structure for Bulk Mode
```
CTI-Tooling/
│
├── src/
│   └── CTI-CVE-EnrichmentEngine.ps1
│
├── input/
│   ├── cves.txt
│   ├── asset_context.csv
│   └── TechStack.json
│
└── output/
    ├── bulk_output.xlsx
    └── logs/
        └── CVE-*.json
```

## Input File Formats
**cves.txt** 
* One per line.

**asset_context.csv**
```
CveId,Exposure,PrereqComplexity,BusinessCriticality
```
**TechStack.json**
* Supports flat lists or categorized objects.

## Output Files
* Excel workbook
* Error sheet
* CTI summary sheet
* Per-CVE JSON logs (_optional_)

## Troubleshooting
* NVD rate limits -> use API key
* EPSS failures -> retry or check API
* CVS formatting errors -> verify headers
* Missing exploit intel -> source unreachable

