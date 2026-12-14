# Dashboard for NetLogger

<p align="center">
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows-0078D4?logo=windows&logoColor=white">
  <img alt="IDE: C++Builder" src="https://img.shields.io/badge/IDE-C%2B%2BBuilder-C71A36">
  <img alt="Framework: VCL" src="https://img.shields.io/badge/framework-VCL-6F42C1">
  <img alt="Data: SQLite" src="https://img.shields.io/badge/data-SQLite-003B57?logo=sqlite&logoColor=white">
  <img alt="Status: Active" src="https://img.shields.io/badge/status-active%20development-2EA44F">
</p>

<p align="center">
  <strong>Fast, readable monitoring of live amateur-radio nets and check-ins on Windows.</strong>
</p>

<p align="center">
  <a href="https://www.netlogger.org">NetLogger</a> &bull;
  <a href="#highlights">Highlights</a> &bull;
  <a href="#features">Features</a> &bull;
  <a href="#architecture">Architecture</a> &bull;
  <a href="#building">Building</a> &bull;
  <a href="#release">Release</a>
</p>

**Dashboard** is a native Windows application for viewing live and completed [NetLogger](https://www.netlogger.org) amateur-radio nets. It presents check-ins, net-control information, frequencies, bands, modes, and status updates in a fast, customizable VCL grid.

The interface is deliberately focused: enough information to monitor an on-air net at a glance, without unnecessary screen clutter.

> **Project status:** Active development. The application supports live NetLogger check-ins, active and historical net browsing, configurable refresh, persistent layout preferences, CSV export, and automatic update checks.

### What works today

| Area | Status |
|---|---|
| Live net monitoring | Working |
| Active and past net browsing | Working |
| Check-in REST data | Working |
| Configurable polling | 20-180 seconds |
| Column sorting | Working |
| Grid layout persistence | Working |
| CSV export | Working |
| Callsign QRZ lookup | Working |
| SQLite storage | Foundation in place |
| Automatic updates | Working |

---

## Highlights

- Native Windows desktop application
- Live NetLogger check-in monitoring
- Active and completed net browser
- Configurable polling interval
- Clickable column sorting
- Real-time clock with local, 12/24-hour, and UTC display options
- Pointer-record highlighting
- Automatic column sizing
- Persistent window, column, and theme preferences
- Multiple light and dark VCL themes
- Callsign lookup through QRZ.com
- CSV export with sanitized filenames
- Built-in help and automatic update checks

---

## Features

### Net monitoring

Dashboard retrieves check-in data from the NetLogger API and presents it in a FireDAC memory table backed DBGrid view. Refresh timing is adjustable from 20 to 180 seconds, so operators can balance responsiveness and network activity.

Active nets can be monitored while check-ins arrive. Past nets remain available for browsing when the session has ended.

### Check-in display

The grid provides useful at-a-glance information, including:

- Callsign
- Check-in status
- Frequency and band
- Mode
- Net control operator
- Logger name
- Additional NetLogger check-in details

Clicking a column header sorts the displayed data. The grid can also resize its columns to fit the available content.

### Desktop integration

The application stores preferences in the Windows Registry:

- Window position and state
- Column visibility
- Column width
- Column order
- Selected theme
- Clock and refresh options

These settings allow Dashboard to reopen in the same working configuration used during the previous session.

### Utilities

- Double-click a callsign to open its QRZ.com lookup page
- Export the current grid to CSV
- Search and select active or past nets
- Use a built-in CHM help file
- Check for application updates and install a downloaded release

---

## Architecture

```text
NetLogger REST API
        |
        v
REST response / XML parsing
        |
        v
FireDAC memory table
        |
        v
DBGrid / VCL interface
        |
        v
Windows desktop client
```

Dashboard is organized around the native VCL event model: timed refresh events retrieve NetLogger data, parsing produces records in a memory table, and the DBGrid provides sorting and display. Column and window preferences remain separate from the live-data state.

### Core technologies

- C++Builder / Embarcadero RAD Studio
- Delphi VCL framework
- TLabeledDBGrid from Ethea DB-Aware Components
- FireDAC memory table
- SQLite foundation
- Windows Registry preferences
- REST and XML data handling
- CodeSite logging
- Inno Setup release installer

---

## Building

### Requirements

- Embarcadero C++Builder
- Windows development environment
- Internet access for NetLogger API data
- Optional TLabeledDBGrid components from Ethea

The project builds directly in C++Builder and does not require a separate make-based build system.

### Build steps

1. Open the C++Builder project or project group in RAD Studio.
2. Confirm that the required VCL and third-party components are installed.
3. Select a compatible Windows 32-bit or 64-bit build configuration.
4. Build the project.
5. Launch the generated executable.

Keep machine-specific settings outside source control.

---

## Data and Privacy

Dashboard is a client application for public NetLogger net and check-in data. It does not require a central application database for normal monitoring. FireDAC SQLite support is included as a foundation for future features such as expanded local history and querying.

Preferences and UI state are stored locally in the Windows Registry. Callsign lookup opens QRZ.com in the user's browser.

---

## Release

The latest labeled release is [1.2.0.0](https://github.com/GeneGajewski/Dashboard/releases/tag/1.2.0.0).

The repository also includes installer support for Windows distribution. Download the appropriate release package from the [GitHub Releases page](https://github.com/GeneGajewski/Dashboard/releases).

---

## Repository Guide

| Path / component | Purpose |
|---|---|
| VCL forms | Main application and preferences interface |
| DBGrid integration | Check-in display, sorting, sizing, and persistence |
| NetLogger REST handling | Active net and check-in retrieval |
| XML parsing | Conversion of API responses into application data |
| Preferences | Registry-backed window and layout settings |
| CHM help | In-application documentation |
| Installer resources | Windows setup and deployment |

---

## About

Dashboard began as a practical amateur-radio hobby project and remains a lightweight Windows utility for seeing what is happening on NetLogger nets in near real time.

Maintained by [WG5ENE](https://qrz.com/db/wg5ene).
