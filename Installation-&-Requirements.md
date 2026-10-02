# Installation & Requirements

## Overview
This page explains how to install, configure, and run the CTI‑Tooling scripts.  
All tools are written in PowerShell and support Windows, macOS, and Linux via PowerShell 7+.

---

## Requirements

### Core Requirements
- **PowerShell 7+**  
- **Internet access** for enrichment modules  
- **Windows, macOS, or Linux** (PowerShell Core compatible)

### Optional (Recommended)
- **NVD API Key**  
  Helps reduce rate‑limit issues when enriching large CVE sets.

---

## Installation

### 1. Clone the Repository
```powershell
git clone https://github.com/<your-username>/CTI-Tooling.git
```
### 2. Navigate to the Script
```powershell
  cd CTI-Tooling/src
```

### 3. Run Any Script Using PowerShell 7+
_Examples:_
```
pwsh
.\CTI-CVE-EnrichmentEngine.ps1
```

## Optional Setup
**NVD API Key (Recommended)**
Set your API key as an environmental variable.
```powershell
$env:NVD_API_KEY = "<your-key>"
```
This helps avoid rate-limit issues when processing large CVE lists.

### Execution Policy (If Needed)

Some systems require a relaxed execution policy for running local scripts:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```
> **⚠️ Security Note ⚠️**  
> PowerShell’s execution policy is *not* a security boundary, it is a safety feature designed to prevent accidental script execution.  
> Microsoft states that execution policy “isn't a security boundary” and can be bypassed easily. Using `-Scope Process` only affects the current session
> and is stored only in memory. Avoid setting `Unrestricted` or modifying machine‑level execution policies unless absolutely necessary, as these changes
> apply system‑wide.
>
> *(**Source:** Microsoft Learn *about_Execution_Policies* 
> https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies)*  



## Recommended Folder Structure
```
CTI-Tooling/
│
├── src/
│   ├── CTI-CVE-EnrichmentEngine.ps1
│   ├── Generate-HuntGuidance.ps1
│   └── Monitor-Exploitation.ps1
│
├── input/
│   ├── cves.txt
│   ├── asset_context.csv
│   └── TechStack.json
│
└── output/
    ├── bulk_output.xlsx
    ├── logs/
    │   └── CVE-*.json
    └── hunt/
        └── CVE-*.json
```

## Notes
* PowerShell 7+ is required for cross-platform compatibility.
* Internet access is required for enrichment modules.
* NVD API key optional but highly recommended for bulk processing.
* Monitor-Exploitation is still under development and may not be fully functional yet.

