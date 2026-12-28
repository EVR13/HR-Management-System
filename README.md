<div align="center">

# Omnihub HR System

**Employee management made simple.**

A lightweight Windows desktop application designed to help HR teams manage employee records, documentation, attendance, and workforce information across multiple computers.

![Version](https://img.shields.io/github/v/release/EVR13/HR-Management-System?style=flat-square&color=2563EB&label=Version)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D4?style=flat-square)
![Tauri](https://img.shields.io/badge/Tauri-1.x-24C8DB?style=flat-square)
![Rust](https://img.shields.io/badge/Rust-Backend-CE412B?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square)

[Download Latest Release](https://github.com/EVR13/HR-Management-System/releases/latest) ·
[Release History](https://github.com/EVR13/HR-Management-System/releases)

</div>

---

## Overview

Omnihub HR System is a local-first human resource management application built for organizations that need a straightforward, efficient, and centralized way to manage employee information.

It supports independent operation on a single computer and shared access across multiple computers through a local network.

The application uses a lightweight desktop architecture with a bundled SQLite database, requiring no separate database server installation.

## Features

### 📊 Dashboard

- Employee workforce overview
- Employment status summaries
- Recent hires
- Employee birthdays and work anniversaries
- Interactive event calendar
- Incomplete employee profile reminders
- 201-file completion monitoring
- HR follow-ups

### 👥 Employee Management

- Comprehensive employee masterlist
- Individual employee profiles
- Company, department, and position management
- Employment status tracking
- Automatic length-of-service calculation
- Employee search, sorting, and filtering
- Customizable table columns
- Compact and Detailed views
- Missing employee information indicators
- Employee Trash and restoration

### 📁 201-File Management

Monitor employee document submissions and identify missing requirements.

| Document | Supported |
|---|:---:|
| Medical documents | ✓ |
| Resume / Biodata | ✓ |
| Valid identification | ✓ |
| Multiple valid ID types | ✓ |
| TOR / Diploma | ✓ |
| NBI / Police Clearance | ✓ |

### 📥 Employee Import and Export

- Import employee records from Excel and CSV
- Automatic column mapping
- Spreadsheet data normalization
- Duplicate employee detection
- Bulk corrections and validation
- Import incomplete employee profiles
- Reusable import templates
- Export complete or customized employee masterlists
- Import up to 500 selected employees per batch

### 📅 Attendance Management

- Manual attendance recording
- Individual attendance history
- Attendance calendars
- Daily and monthly attendance reports
- Late, absence, and undertime monitoring

### ⚠️ AWOL Management

- Record AWOL incidents
- Monitor unresolved cases
- Record incident resolutions
- Maintain employee incident history

### 📑 Reports

- Employee masterlist
- Active employees
- Separated employees
- New hires
- Department summaries
- Attendance reports
- Complete and incomplete 201-file reports
- Excel and CSV exports

### 🖥️ Multi-PC Access

- Single PC operation
- Host and Client architecture
- Secure HTTPS connections
- Connection code pairing
- Host fingerprint verification
- Automatic refresh of shared records
- Concurrent editing conflict protection

### 🔐 Account and Security

- Individual user accounts
- Role-based access control
- Password management
- One-time administrator recovery codes
- Audit logs
- Error logs
- Signed application updates

### 💾 Backup and Recovery

- Manual database backups
- Scheduled automatic backups
- Database restoration
- Configurable backup retention
- Backup export
- Automatic safety backups before supported updates and restores

### 🎨 Personalization

- Multiple color theme presets
- Original Omnihub theme
- Adjustable table density
- Saved masterlist column preferences
- Light and modern interface
- Loading animations and transitions

### ⚙️ Desktop Integration

- Automatic startup with Windows
- System tray support
- Single-instance application behavior
- Built-in application updater
- What's New and version history

---

## Download and Installation

### System Requirements

| Component | Requirement |
|---|---|
| Operating System | Windows 10 or 11, 64-bit |
| Architecture | x64 |
| Runtime | Microsoft Edge WebView2 |
| Database | SQLite, included |
| Network | Required for Multi-PC access |
| Internet | Required for downloading application updates |

### Installation

1. Open the [Latest Release](https://github.com/EVR13/HR-Management-System/releases/latest).
2. Download the Windows installer ending in `.msi`.
3. Run the installer.
4. Follow the installation wizard.
5. Launch **Omnihub HR System**.

> [!NOTE]
> The `.msi.zip`, `.sig`, and `latest.json` files are used by the automatic update system. For a new installation, download the standalone `.msi` installer.

---

## Getting Started

Omnihub HR System supports two deployment configurations.

### Single PC

Recommended for organizations managing HR records on one computer.

1. Launch Omnihub HR System.
2. Select **Administrator setup**.
3. Create your administrator account.
4. Complete your organization settings.
5. Begin adding or importing employees.

Your employee database is stored locally on the computer.

### Multi-PC

Recommended for HR teams working across multiple computers.

```text
                    ┌──────────────────────┐
                    │       Host PC        │
                    │   Shared Database    │
                    │    Administrator     │
                    └──────────┬───────────┘
                               │
                     Secure Local Network
                               │
              ┌────────────────┼────────────────┐
              │                │                │
       ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐
       │  Client PC  │  │  Client PC  │  │  Client PC  │
       │  HR Staff   │  │  HR Staff   │  │   Viewer    │
       └─────────────┘  └─────────────┘  └─────────────┘
```

#### Setting up the Host

1. Create an administrator account.
2. Navigate to **Settings → System → Multi-PC Access**.
3. Select **Host**.
4. Click **Save and restart**.
5. Create the required user accounts under **Users & Roles**.
6. Return to Multi-PC Access and select **Show connection code**.
7. Share the connection code securely with authorized staff.

#### Connecting a Client

1. Install Omnihub HR System on the Client computer.
2. Select **Join existing Host** on the initial setup screen.
3. Enter the Host connection code.
4. Select **Review code**.
5. Verify the Host fingerprint with your administrator.
6. Select **Connect and restart**.
7. Sign in using your assigned account.

> [!IMPORTANT]
> The Host computer must remain powered on, connected to the network, and running Omnihub HR System for Clients to access shared records.

---

## User Roles

Omnihub HR System provides three account types.

| Permission | Administrator | HR Staff | Viewer |
|---|:---:|:---:|:---:|
| View employee records | ✓ | ✓ | ✓ |
| Add employees | ✓ | ✓ | — |
| Edit employees | ✓ | ✓ | — |
| Delete employees | ✓ | — | — |
| Manage employee documents | ✓ | ✓ | — |
| Record attendance | ✓ | ✓ | — |
| Import employees | ✓ | ✓ | — |
| Manage user accounts | ✓ | — | — |
| Manage system settings | ✓ | — | — |
| Customize appearance | ✓ | ✓ | ✓ |

Permissions are enforced by the application backend.

---

## Data Privacy and Security

Omnihub HR System stores employee records in a local SQLite database.

In Multi-PC mode, the Host manages the shared database and provides authorized Clients with access through secure HTTPS connections.

### Recommended practices

- Assign individual accounts to authorized personnel.
- Use strong, unique passwords.
- Store administrator recovery codes securely.
- Verify Host fingerprints before connecting.
- Restrict access to database backups and exported spreadsheets.
- Maintain regular backups in a separate secure location.
- Keep all computers on the same application version.
- Never upload confidential employee information to public repositories.

> [!WARNING]
> Database backups and exported spreadsheets may contain sensitive personal information. Handle these files according to your organization's data protection policies.

---

## Backup and Restoration

Database backup options are available under:

**Settings → Backup & Data**

Administrators can create backups, configure automatic backup schedules, export existing backups, and restore supported database snapshots.

Creating an additional backup before major updates or bulk employee imports is strongly recommended.

---

## Application Updates

Omnihub HR System supports signed Windows application updates.

### Updating the application

1. Open **Settings → System → Application Updates**.
2. Select **Check for updates**.
3. Review the available version and release notes.
4. Confirm the installation.
5. Allow the application to complete the update.

Client computers can also access application updates from the sign-in screen.

### Recommended Multi-PC update order

1. Back up the Host database.
2. Update the Host computer.
3. Update all Client computers.
4. Verify connectivity and shared employee records.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Tauri | Desktop application framework |
| Rust | Backend and business logic |
| SQLite | Local database |
| HTML5 | Application interface |
| CSS3 | Styling and responsive layouts |
| Vanilla JavaScript | Frontend functionality |
| Microsoft WebView2 | Windows web runtime |
| GitHub Releases | Application distribution and updates |

The application is designed to remain lightweight while supporting everyday HR operations.

---

## Release History

| Version | Highlights |
|---|---|
| v1.2.0 | Expanded employee masterlist, company management, multiple valid IDs, customizable columns, and improved spreadsheet workflows |
| v1.1.0 | Employee import and export, incomplete profiles, duplicate detection, and administrator password recovery |
| v1.0.4 | Improved date navigation and protection against unsaved employee changes |
| v1.0.3 | Secure Multi-PC connections and Host verification |
| v1.0.2 | Desktop integration, application improvements, and live refresh |
| v1.0.1 | Client application updates and account improvements |
| v1.0.0 | Initial release |

View the complete [release history](https://github.com/EVR13/HR-Management-System/releases).

---

## Troubleshooting

### Unable to connect to the Host

- Verify that the Host computer is running.
- Confirm that both computers can communicate over the local network.
- Verify the Host address and connection code.
- Confirm that both computers are using compatible application versions.

### Application is already running

Omnihub HR System supports background operation through the Windows system tray.

Open the application from the system tray or launch it again to restore its window.

To completely exit the application, right-click the tray icon and select **Quit Omnihub**.

### Forgot administrator password

Use a previously generated administrator recovery code through the password recovery option on the sign-in screen.

### Missing employee birthdays on the calendar

Confirm that the employee's birthday is recorded correctly and that the selected calendar period includes the upcoming birthday.

---

## About This Repository

This repository provides official Omnihub HR System installation packages, release notes, and signed application update files.

Application source code is maintained separately in a private repository.

For technical assistance, contact your designated system administrator or the application developer.

---

## License

Copyright © 2026 EVR. All rights reserved.

Omnihub HR System is proprietary software.

This repository is intended for official application distribution,
release notes, and software updates.

The application source code is privately maintained.


<div align="center">

**Omnihub HR System**

Developed and maintained by **EVR**

</div>

