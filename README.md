# ⚙️ Active Directory Automation Scripts

> PowerShell scripts for automating Active Directory tasks — user provisioning, group management, account auditing, and offboarding.

![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=flat-square&logo=powershell)
![Platform](https://img.shields.io/badge/Platform-Windows_Server-0078D6?style=flat-square&logo=windows)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)

## 📌 Overview
Automates the most common, repetitive AD tasks that IT Support teams handle daily. Each script includes error handling and generates logs for audit purposes.

## 📂 Script Library

### 👤 User Management
| Script | Description |
|---|---|
| `New-ADUser-Bulk.ps1` | Creates users from CSV — ideal for onboarding batches |
| `Disable-ADUser.ps1` | Disables account, removes groups, moves to Disabled OU |
| `Reset-UserPassword.ps1` | Resets password and forces change at next login |

### 📊 Reporting & Auditing
| Script | Description |
|---|---|
| `Get-LockedAccounts.ps1` | Lists all locked-out accounts with lockout time |
| `Get-InactiveUsers.ps1` | Finds accounts inactive for 30/60/90 days |
| `Export-ADReport.ps1` | Full AD export with department, last logon, status |

## 🚀 Quick Start
```powershell
# Run as Administrator
.\reporting\Get-LockedAccounts.ps1
.\user-management\New-ADUser-Bulk.ps1 -CsvPath ".\templates\users_import_template.csv"
.\user-management\Disable-ADUser.ps1 -Username "jdoe"
```

## 📋 CSV Template
```csv
FirstName,LastName,Username,Department,Title,Password
John,Smith,jsmith,IT,Help Desk Analyst,Welcome@123!
```

## 💼 Resume Impact
- Demonstrates real Active Directory administration skills
- Shows user lifecycle management (onboarding/offboarding)
- Highlights PowerShell automation — top skill for IT Support roles

*Built by [Aniket Hadiyol](https://github.com/aniket-hadiyol) · Toronto, ON*
