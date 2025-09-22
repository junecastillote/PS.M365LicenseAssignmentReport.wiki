# Internals

This module is structured with **public** and **private** functions:

- **Public**
  - `Get-M365LicenseAssignment.ps1`  
    Main command for exporting license assignments.

- **Private**
  - `GetM365ProductIdTable.ps1`  
    Provides a mapping of Microsoft 365 product IDs to friendly product names.  
  - `99_functions.ps1`  
    Utility and helper functions used internally by the module.

The module manifest (`PS.M365LicenseAssignmentReport.psd1`) defines exported functions and metadata.  
The module implementation (`PS.M365LicenseAssignmentReport.psm1`) wires everything together.
