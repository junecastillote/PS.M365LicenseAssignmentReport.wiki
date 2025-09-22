# Getting Started

## Installation

Install the module directly from the PowerShell Gallery:

```powershell
Install-Module PS.M365LicenseAssignmentReport -Scope CurrentUser
```

Or update to the latest version:

```powershell
Update-Module PS.M365LicenseAssignmentReport
```

---

## Importing the Module

```powershell
Import-Module PS.M365LicenseAssignmentReport
```

---

## Authentication

This module requires Microsoft Graph access. Connect with the necessary permissions:

```powershell
Connect-MgGraph -Scopes "LicenseAssignment.Read.All","User.Read.All"
```

To check the current Graph connection:

```powershell
Get-MgContext
```
