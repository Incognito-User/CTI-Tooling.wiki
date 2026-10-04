# Hunt Content Specification  
Version: 1.0  
Maintainer: Detection Engineering Team

## Overview
`hunt_content.json` is the Detection Engineering–owned dataset that provides
technique‑level hunting pivots, log source guidance, behavioral indicators, and
query ideas for MITRE ATT&CK techniques.

This file is consumed by **Generate‑HuntGuidance.ps1** and merged with the
ATT&CK techniques extracted by **CTI‑CVE‑EnrichmentEngine.ps1**.

This separation ensures:
- CTI owns enrichment  
- DE owns detection logic  
- Generate‑HuntGuidance merges both cleanly  
- No duplication of ATT&CK content  
- No hard‑coding detection logic inside CTI scripts  

---

# Purpose

`hunt_content.json` provides:
- Log sources relevant to each ATT&CK technique  
- Behavioral indicators  
- Query ideas for SIEM platforms  
- Technique‑specific detection pivots  
- Consistent guidance across SOC, Hunting, and CTI personas  

This allows Detection Engineering to update hunt content without modifying any
PowerShell scripts.

---

# File Location
```/src/content/hunt_content.json```

This location keeps DE‑owned content separate from CTI enrichment logic.

---

# File Structure

Each ATT&CK technique ID is a top‑level key:

```json
{
  "TXXXX": {
    "LogSources": [],
    "Indicators": [],
    "QueryIdeas": []
  }
}
```
## Field Definitions
```
| Field        | Type            | Description                                                                 |
|--------------|-----------------|-----------------------------------------------------------------------------|
| `LogSources` | array[string]   | Relevant log sources for detecting activity related to the ATT&CK technique |
| `Indicators` | array[string]   | Behavioral indicators, anomalies, or suspicious patterns                    |
| `QueryIdeas` | array[string]   | SIEM query fragments or conceptual search ideas                             |
```
# Example Entry (T1190 — Exploit Public‑Facing Application)
```json
{
  "T1190": {
    "LogSources": [
      "Web Server Logs",
      "Reverse Proxy Logs",
      "WAF Logs"
    ],
    "Indicators": [
      "Anomalous POST requests",
      "Suspicious query strings",
      "Repeated 400/500 errors with payloads"
    ],
    "QueryIdeas": [
      "http.status >= 400 AND url_length > 200",
      "request-path contains '/vulnerable-endpoint'"
    ]
  }
}
```

# How Generate-HuntGuidance Uses This File
When a CVE is enriched, CTI‑CVE‑EnrichmentEngine outputs: ```"AttackTechniques": ["T1190", "T1059"]```

Generate-HuntGuidance then:
1. Loads `hunt_content.json`
2. Matches each technique ID
3. Merges DE-owned pivots with CTI-owned enrichment
4. Produces persona-specific guidance

If a technique is missing from `hunt_content.json`, the script gracefully handles it and continues.

---

# Updating Hunt Content
Detection Engineering may update:
- Log Sources
- Indicators
- Query ideas
- Add new techniques
- Remove deprecated techniques

No changes to CTI scripts are requried.

**Recommended Workflow**
1. DE updates `hunt_guidance.json`
2. Commit to repo
3. Generate-HuntGuidance automatically uses the new content

---

# Versioning
```
## Versioning

| Version | Changes |
|--------|----------|
| **v1.0** | Initial release of hunt content specification |
```

# Notes
- CTI does **_not_** modify `hunt_content.json`
- DE owns technique-level detection logic
- `Generate-HuntGuidance` merges ATT&CK techniques with hunt content
- Missing techniques do not break the pipeline
- This file is required for persona-specific guidance.



