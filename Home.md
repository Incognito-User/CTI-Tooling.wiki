# CTI‑Tooling Framework — Home
A modular, automation‑ready pipeline for transforming raw CVE identifiers into enriched intelligence, persona‑specific hunt guidance, and (soon) real‑time exploitation monitoring.

This framework is designed for CTI, SOC, Threat Hunting, Detection Engineering, and Vulnerability Management teams who need repeatable, defensible, and operationally useful vulnerability intelligence.

### 🔷 Pipeline Overview
```Code
Raw CVEs
    ↓
CTI‑CVE‑EnrichmentEngine (v2.4)
    ↓
Generate‑HuntGuidance (v3)
    ↓
Monitor‑Exploitation (In Development)
```
**Stage 1 — Enrichment (`CTI‑CVE‑EnrichmentEngine`)**: Live CVE intelligence, exploit‑intel correlation, tech‑stack relevance, asset context, and priority scoring.

**Stage 2 — Hunt Guidance (`Generate‑HuntGuidance`)**: ATT&CK‑driven detection pivots, telemetry hints, persona‑specific guidance, and SOC‑ready output.

**Stage 3 — Exploitation Monitoring (`Monitor‑Exploitation`)**: Real‑time exploitation tracking, PoC availability, actor usage, and escalation indicators (**_planned_**).

### 🔷 CTI‑CVE‑EnrichmentEngine (v2.4)
`CTI‑CVE‑EnrichmentEngine` enriches CVEs using multiple live intelligence sources and produces structured output for analysis and downstream tooling.

**Live Data Sources**

- NVD — CVSSv4/v3, CWE, description, CPE, vendor/product
- CISA KEV — exploited‑in‑the‑wild status, due dates, ransomware use
- EPSS — exploit probability + percentile
- Exploit‑Intel — Metasploit modules, Exploit‑DB PoCs, NVD exploit references
- Tech Stack Relevance — matches CVEs to your environment
- Asset Context — exposure, criticality, prereq complexity

**Outputs**

- Excel workbook (main sheet, error sheet, CTI summary)
- Optional per‑CVE JSON logs for `Generate‑HuntGuidance`
- Exploit‑intel presence indicators
- Priority tier (Zero Tolerance, P1–P5)

_`CTI‑CVE‑EnrichmentEngine` is the data foundation of the CTI‑Tooling pipeline._

### 🔷 Generate‑HuntGuidance (v3)
`Generate‑HuntGuidance` generates CTI/SOC‑ready hunt guidance for a single CVE using live enrichment and ATT&CK‑driven detection logic.

**Capabilities**
- CWE → ATT&CK → Hunt Profile
- CVSS vector → telemetry hints
- KEV + EPSS → hunt priority
- Detection pivots, log sources, indicators, query ideas

**Persona‑based output**:

- Analyst — full technical detail
- SOC — action‑first guidance
- Manager — executive summary
- Beginner — simplified explanations
- Insight — reflective commentary

**Output Formats**
- Text
- JSON
- Sentinel KQL
- Splunk SPL
- Elastic EQL/DSL

_`Generate‑HuntGuidance` is the hunt‑generation engine that transforms enriched CVE data into operational guidance._

### 🔷 Monitor‑Exploitation (_In Development_)
`Monitor‑Exploitation` will become the third stage of the CTI‑Tooling workflow.

**Planned Capabilities**
- Public PoC availability
- Metasploit module appearance
- Exploit‑DB updates
- Threat actor usage
- Campaign correlation
- Real‑time exploitation signals
- Escalation indicators for SOC / CTI

**Planned Outputs**
- JSON exploitation status
- Escalation flags
- Exploitation timeline
- Actor usage indicators
- Dashboard‑ready data
- Integration hooks for `Generate‑HuntGuidance` persona output

Documentation will expand as functionality is implemented.

# 📚 Documentation Index
- Workflow & Architecture
- Installation & Requirements
- `CTI‑CVE‑EnrichmentEngine`
- `Generate‑HuntGuidance`
- Schema Contract
- Example Case
- `Monitor‑Exploitation` (_In Development_)

# 🧩 Who This Framework Is For
Cyber Threat Intelligence (CTI)
- SOC Analysts
- Threat Hunters
- Detection Engineers
- Vulnerability Management
- Red/Blue Teams
- Security Leadership

If your team needs repeatable, defensible, automation‑ready CVE analysis, this framework is built for you.

# 🚀 Getting Started
1. Install PowerShell 7+
2. Clone the repository
3. Run `CTI‑CVE‑EnrichmentEngine` to enrich CVEs
4. Run `Generate‑HuntGuidance` to generate hunt guidance
5. (**_Future_**) Run `Monitor‑Exploitation` to monitor exploitation activity

Full installation instructions are available in the Installation & Requirements page.

# 🛠 Contributing
Contributions are welcome, whether it’s new ATT&CK mappings, improved exploit‑intel sources, or additional persona modes.