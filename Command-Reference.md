# Command Reference

## Public Commands

### Get-M365LicenseAssignment

Exports Microsoft 365 license assignments for users.

#### Syntax

```powershell
# Get licenses for a single user
Get-M365LicenseAssignment -UserId <string> [-LicenseDelimiterChar <string>] [<CommonParameters>]

# Get licenses for all users
Get-M365LicenseAssignment -All [-LicenseDelimiterChar <string>] [-IncludeGuest] [-UsageLocation <string>] [<CommonParameters>]

# Get licenses for top N users
Get-M365LicenseAssignment -Top <int> [-LicenseDelimiterChar <string>] [-IncludeGuest] [-UsageLocation <string>] [<CommonParameters>]
```

#### Parameters

- **`-UserId <string>`**
  The user's object ID or UPN.

- **`-All`**
  Retrieve license assignments for all users.

- **`-Top <int>`**
  Retrieve license assignments for the first *N* users.

- **`-IncludeGuest`**
  Include guest accounts in the report. By default, guest users are excluded.

- **`-UsageLocation <string>`**
  Filter results by usage location (e.g., `PH`, `US`).

- **`-LicenseDelimiterChar <string>`**
  Character used to separate multiple license names in the `Licenses` field. Default: `;`

---

#### Output

The command outputs objects with fields like:

| Field               | Description                                 |
|----------------------|---------------------------------------------|
| Object Id            | User's Object ID in Azure AD               |
| Last name            | User's surname                             |
| First name           | User's given name                          |
| Display name         | Full display name                          |
| User principal name  | UPN (email-style login)                     |
| Job title            | Job title                                  |
| Is guest user        | True/False                                 |
| Dir sync enabled     | True/False                                 |
| Account enabled      | True/False                                 |
| Usage location       | Country code (e.g., PH, US)                |
| Has license          | True/False                                 |
| Licenses             | Delimited list of product names            |
| AssignedProductSkus  | Delimited list of product SKU IDs          |
