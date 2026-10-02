# Generate‑HuntGuidance.ps1

## Overview
Generate‑HuntGuidance.ps1 produces ATT&CK‑aligned hunt guidance, detection recommendations, and investigative notes for SOC teams and CTI analysts. It transforms vulnerability context into actionable detection logic that can be used for threat hunting, detection engineering, and incident response.

This script is designed to operate either:
- **Standalone**, using only a CVE ID, or  
- **Enhanced**, using JSON output from the CTI‑CVE‑EnrichmentEngine for deeper context.

---

## Capabilities
- CWE → MITRE ATT&CK technique mapping  
- Technique confidence scoring  
- Detection pivots and log source recommendations  
- KEV + EPSS risk evaluation  
- Persona‑specific guidance (SOC Analyst, Threat Hunter, CTI Analyst)  
- Optional JSON output for automation pipelines  
- Integration with enrichment engine output  

---

# Usage Examples

## Basic Usage (Single CVE)
```powershell
.\Generate-HuntGuidance.ps1 -Cve CVE-2024-12345
```
_Produces:_
* ATT&CK techniques
* Detection pivots
* Investigative questions
* Threat context summary

**With Output File (JSON)**
```powershell
.\Generate-HuntGuidance.ps1 -Cve CVE-2024-12345 -OutputFile .\hunt_guidance.json
```
_Useful For:_
* SIEM ingestion
* dashboards
* automation pipelines

## With Enrichment Engine Output (Recommended)
If you previously ran CTI-CVE-EnrichmentEngine with ```-WritePerCveJson```, you can feed that JSON directly into HuntGuidance.
```powershell
.\Generate-HuntGuidance.ps1 `
    -Cve CVE-2024-12345 `
    -EnrichmentJson .\output\CVE-2024-12345.json `
    -OutputFile .\hunt_guidance.json
```
_Provides:_
* richer ATT&CK mapping
* more accurate pivots
* improved persona guidance
* enhanced risk scoring

## Input Options
**Parameters**
| Parameter         | Description                                      |
|-------------------|--------------------------------------------------|
| `-Cve`            | CVE ID to generate hunt guidance for             |
| `-EnrichmentJson` | JSON file produced by CTI‑CVE‑EnrichmentEngine   |
| `-OutputFile`     | Write hunt guidance to JSON                      |
| `-Verbose`        | Print detailed processing logs                   |
| `-Persona`        | Target role for guidance (e.g., `SOC`, `Hunter`, `CTI`) |

**Valid ```-Persona``` Options**
| Persona Value | Description |
|---------------|-------------|
| SOC           | SOC Analyst persona — triage‑focused, detection‑focused, log‑pivot guidance |
| Hunter        | Threat Hunter persona — hypothesis‑driven hunts, deeper investigative pivots |
| CTI           | CTI Analyst persona — threat context, exploit intel, actor usage, risk framing |

## Output Format
**ATT&CK Techniques**
_Mapped From:_
* CWE
* exploit behavior
* vulnerability class
* enrichment context (if provided)

Example:
```
T1190 – Exploit Public-Facing Application
T1059 – Command Execution
T1046 – Network Service Scanning
```

## Detection Recommendations
_Includes:_
* log source pivots
* telemetry hints
* SIEM query ideas
* relevant fields to filter on

Example:
```
Log Source: Web Server Logs
Pivot: anomalous POST requests to vulnerable endpoint
Fields: user-agent, request-path, source-ip
```

## Investigative Questions
Designed for SOC analysts and threat hunters.

Example:
```
- Are there signs of exploitation attempts targeting the vulnerable component?
- Are there anomalous authentication events following exploitation?
- Did any systems execute unexpected binaries or scripts?
```

## Threat Context Summary
Includes:
* KEV status
* EPSS percentile
* exploit availability
* risk classification

## Persona-Specific Output
**SOC Analyst**
* immediate tirage steps
* detection logic
* log source pivots

**Threat Hunter**
* hypothesis-driven hunt guidance
* deeper investigative questions
* behavioral indicators

**CTI Analyst**
* threat context
* exploit availability
* actor usage (_if known_)

## Example Output (Abbreviated)
```
{
  "Cve": "CVE-2024-12345",
  "AttckTechniques": ["T1190", "T1059"],
  "DetectionPivots": [
    "Monitor anomalous POST requests",
    "Inspect command execution logs"
  ],
  "InvestigativeQuestions": [
    "Did the vulnerable endpoint receive unexpected traffic?",
    "Were new processes spawned after exploitation?"
  ],
  "RiskSummary": {
    "KEV": "Yes",
    "EPSS": "0.92",
    "ExploitAvailable": "Metasploit"
  }
}
```

## Workflow Integration
**Enrichment -> Hunt Guidance Flow**
```
CTI-CVE-EnrichmentEngine
        ↓ (JSON)
Generate-HuntGuidance
```

_Benefits:_
* deeper ATT&CK mapping
* more accurate pivots
* better persona guidance
* improved risk scoring

## Recommended Folder Structure
```
CTI-Tooling/
│
├── src/
│   ├── Generate-HuntGuidance.ps1
│   └── CTI-CVE-EnrichmentEngine.ps1
│
├── input/
│   └── cves.txt
│
└── output/
    ├── bulk_output.xlsx
    ├── logs/
    │   └── CVE-*.json
    └── hunt/
        └── CVE-*.json
```

## Notes
Generate-HuntGuidance is most effective when paired with the enrichment engine, but it can operate independently for quick ATT&CK mapping or lightweight triage.