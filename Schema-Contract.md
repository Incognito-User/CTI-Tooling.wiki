# CTI‑CVE‑EnrichmentEngine → Generate‑HuntGuidance Schema Contract  
Version: 3.0  
Maintainer: Sr. Vulnerability Threat Intelligence Analyst

## Purpose
This document defines the JSON schema produced by **CTI‑CVE‑EnrichmentEngine.ps1** and consumed by **Generate‑HuntGuidance.ps1**.

It is the formal interface contract between the two scripts.  
All enrichment logic must conform to this schema for downstream hunt‑guidance generation to function correctly.

---

# Schema Overview

The schema is divided into the following logical groups:

1. Core CVE Context  
2. CWE Classification  
3. MITRE ATT&CK Mapping  
4. Exploit Intelligence  
5. Environment Context  
6. Priority Scoring  
7. KEV Metadata  
8. EPSS Metadata  
9. Telemetry Hints  
10. Hunt Profile (optional)

Each field is required unless explicitly marked optional.

---

# 1. Core CVE Context

| Field | Type | Description |
|-------|------|-------------|
| `CveId` | string | CVE identifier (e.g., CVE‑2021‑44221) |
| `Description` | string | Summary of the vulnerability |
| `CvssScore` | float | CVSSv4 base score |
| `CvssVector` | string | CVSSv4 vector string |

---

# 2. CWE Classification

| Field | Type | Description |
|-------|------|-------------|
| `CweList` | array[string] | All CWE IDs associated with the CVE |
| `PrimaryCwe` | string | Most relevant CWE for exploit behavior |

---

# 3. MITRE ATT&CK Mapping

| Field | Type | Description |
|-------|------|-------------|
| `AttackTechniques` | array[string] | ATT&CK technique IDs (e.g., T1190) |
| `AttackTechniqueConfidence` | string | High / Medium / Low |

---

# 4. Exploit Intelligence

| Field | Type | Description |
|-------|------|-------------|
| `ExploitIntel` | array[string] | Exploit‑DB, Metasploit, PoCs, public exploit notes |

Examples:
- “Exploit‑DB PoC available”  
- “Metasploit module exists”  
- “Public PoC circulating on GitHub”

---

# 5. Environment Context

| Field | Type | Description |
|-------|------|-------------|
| `Exposure` | string | External / Internal |
| `PrereqComplexity` | string | Low / Medium / High |
| `BusinessCriticality` | string | Low / Medium / High / Critical |
| `TechStackRelevance` | string | Low / Medium / High |
| `TechStackEvaluated` | boolean | True if TechStack.json was evaluated |

**TechStackEvaluated** distinguishes:  
- “Not relevant to our environment”  
from  
- “We didn’t evaluate the tech stack.”

---

# 6. Priority Scoring

| Field | Type | Description |
|-------|------|-------------|
| `Priority` | string | ZeroTolerance, P1, P2, P3, P4, P5 |

This is the **Engine Priority** produced by CTI‑CVE‑EnrichmentEngine.

---

# 7. KEV Metadata

| Field | Type | Description |
|-------|------|-------------|
| `Kev.IsKev` | boolean | True if listed in CISA KEV |
| `Kev.DateAdded` | string/null | Date added to KEV |
| `Kev.DueDate` | string/null | CISA remediation due date |
| `Kev.RansomwareUse` | boolean | True if associated with ransomware campaigns |

---

# 8. EPSS Metadata

| Field | Type | Description |
|-------|------|-------------|
| `Epss.Score` | float | EPSS probability score |
| `Epss.Percentile` | float | EPSS percentile |

---

# 9. Telemetry Hints

| Field | Type | Description |
|-------|------|-------------|
| `TelemetryHints` | array[string] | Hints derived from CVSS vector components |

Examples:
- “AV:N → review perimeter logs for anomalous proxy traffic”  
- “PR:N → review unauthenticated request patterns”

---

# 10. Hunt Profile (Optional)

| Field | Type | Description |
|-------|------|-------------|
| `HuntProfile.LogSources` | array[string] | Log sources relevant to the CVE |
| `HuntProfile.Indicators` | array[string] | Behavioral indicators |
| `HuntProfile.QueryIdeas` | array[string] | SIEM query ideas |

This section is optional because **Generate‑HuntGuidance** merges ATT&CK techniques with **hunt_content.json**.

---

# Example JSON (CVE‑2021‑44221)

```json
{
  "CveId": "CVE-2021-44221",
  "Description": "Apache HTTP Server mod_proxy request smuggling vulnerability.",
  "CvssScore": 7.5,
  "CvssVector": "CVSS:4.0/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:L",

  "CweList": ["CWE-444"],
  "PrimaryCwe": "CWE-444",

  "AttackTechniques": ["T1190", "T1557"],
  "AttackTechniqueConfidence": "High",

  "ExploitIntel": [
    "Exploit-DB PoC available",
    "Public proof-of-concept scripts circulating"
  ],

  "Exposure": "External",
  "PrereqComplexity": "Low",
  "BusinessCriticality": "High",
  "TechStackRelevance": "High",
  "TechStackEvaluated": true,

  "Priority": "P1",

  "Kev": {
    "IsKev": false,
    "DateAdded": null,
    "DueDate": null,
    "RansomwareUse": false
  },

  "Epss": {
    "Score": 0.41,
    "Percentile": 0.62
  },

  "TelemetryHints": [
    "AV:N → review perimeter logs for anomalous proxy traffic",
    "PR:N → review unauthenticated request patterns"
  ],

  "HuntProfile": {
    "LogSources": [],
    "Indicators": [],
    "QueryIdeas": []
  }
}
```

# Versioning
```
## Versioning

| Version | Changes |
|--------|----------|
| **v1.0** | Initial schema |
| **v2.0** | Added `ExploitIntel` array |
| **v3.0** | Added `TechStackEvaluated`, normalized `AttackTechniques`, improved KEV/EPSS structure |
```
# Compatability
* **CTI-CVE-EnrichmentEngine** -> produces Schema v3.0
* **Generate-HuntGuidance** -> requires Schema v3.0

# Notes
* This schema is mandatory for downstream hunt-guidance generation.
* Any changes to the schema must be versioned and documented here.
* Detection Engineering relies on this schema for automation and SIEM integration.
