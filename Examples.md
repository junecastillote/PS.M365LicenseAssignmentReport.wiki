# Examples

## Export all license assignments

```powershell
Get-M365LicenseAssignment -All
```

---

## Export licenses for a single user

```powershell
Get-M365LicenseAssignment -UserId princess@poshlab.xyz
```

---

## Export top 10 users

```powershell
Get-M365LicenseAssignment -Top 10
```

---

## Export all users in PH (including guests)

```powershell
Get-M365LicenseAssignment -All -UsageLocation PH -IncludeGuest
```

---

## Customize license delimiter

```powershell
Get-M365LicenseAssignment -UserId user1@contoso.com -LicenseDelimiterChar "|"
```

---

## Export results to CSV

You can export the results into a CSV file for further analysis:

```powershell
Get-M365LicenseAssignment -All | Export-Csv -Path .\LicenseReport.csv -NoTypeInformation -Encoding UTF8
```

### Sample CSV Output

| ObjectId                               | DisplayName     | UserPrincipalName                  | UsageLocation | HasLicense | Licenses                                                                                                    | AssignedProductSkus                    |
|----------------------------------------|-----------------|------------------------------------|---------------|------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------|
| 0867bfc5-c9a3-4e4d-9009-ad1a940fa8fe   | Princess Zelda  | <princess@poshlab.xyz>  | PH            | True       | Microsoft Power Automate Free;Microsoft 365 E5 Developer;Microsoft Fabric (Free)                           | FLOW_FREE;DEVELOPERPACK_E5;POWER_BI_STANDARD |
