# VingarACARS

**Book on the website. Track with ACARS. Review on the website.**

VingarACARS is a free, open-source, independent flight tracking client for virtual airlines running phpVMS 7. It is designed to record and report flights with minimal pilot interaction, while leaving bookings, flight planning, maps and airline management to the airline's existing website.

Developed for Vingar Virtual with the assistance of ChatGPT, VingarACARS uses the existing phpVMS core REST API. No custom server-side module is required for new flights.

[Download the latest release](https://github.com/OhMyRedbeard/VingarACARS/releases/latest) · [Report an issue](https://github.com/OhMyRedbeard/VingarACARS/issues) · [Changelog](CHANGELOG.md)

## Features

- Simple flight tracking window with live simulator and server connection status.
- Retrieval and selection of existing phpVMS flight bookings.
- Automatic recording of flight phases, flight time, distance, fuel consumption and landing rate.
- Live position and flight status reporting to phpVMS for display on the airline website.
- Native PIREP creation and submission through the phpVMS API.
- Local aircraft type comparison using simulator data; identification warnings are advisory.
- Local recording during supported server outages and recovery after ACARS restarts.
- Unified **Resume Flight** and **Submit PIREP** recovery actions.
- Optional secure API key storage through Windows Credential Manager.
- Application update checks through GitHub releases.

There is no integrated moving map, flight booking system, flight briefing interface or airline administration panel. These functions belong on the airline website.

## Compatibility

| Platform | Support | Requirements |
| --- | --- | --- |
| Microsoft Flight Simulator 2020 | Supported | FSUIPC7 (free, unregistered) |
| Microsoft Flight Simulator 2024 | Supported | FSUIPC7 (free, unregistered) |
| X-Plane 11 | Supported | No FSUIPC7 required |
| X-Plane 12 | Experimental | No FSUIPC7 required; sustained live filing is not yet fully validated |
| Operating system | Windows x64 | Microsoft Visual C++ v14 x64 Redistributable |
| Virtual airline backend | phpVMS 7 | Airline URL, pilot API key and a booked flight |

MSFS 2024 identification uses the same FSUIPC interface for traditional aircraft packages and native modular aircraft. It does not scan aircraft directories or require special livery configuration. Availability and accuracy of identification data depend on the simulator and aircraft.

## Installation

1. Download the version-matched `VingarACARS-<version>-Setup.exe` from [GitHub Releases](https://github.com/OhMyRedbeard/VingarACARS/releases).
2. Run the installer. If the Microsoft Visual C++ runtime is missing or needs repair, Setup offers to download the official redistributable with your approval. Microsoft's interactive installer handles its own license acceptance and installation. ACARS Setup rechecks the prerequisite before continuing.
3. For **MSFS only**, install [FSUIPC7](https://fsuipc.com/downloadspage/) if it is not already installed. The free, unregistered version is sufficient; enable automatic startup with MSFS if offered.
4. Launch your simulator, ensure FSUIPC7 is running if using MSFS, and open VingarACARS.

Pilots do not need Python, an MSFS SDK, a FSUIPC SDK or a separately installed SimConnect library for VingarACARS. X-Plane users do not need FSUIPC7. FSUIPC7 itself is obtained separately and is not bundled.

If automatic Visual C++ installation cannot complete, obtain the [official Microsoft x64 redistributable](https://aka.ms/vc14/vc_redist.x64.exe), install or repair it, restart Windows if requested, and rerun Setup. Declining the prerequisite installation stops ACARS installation; unattended Setup requires the runtime to be installed first.

### Download verification

The installer is unsigned. Download only from the official release and compare its SHA-256 checksum with the accompanying `.exe.sha256` file. For example, in PowerShell:

```powershell
Get-FileHash .\VingarACARS-1.3.8-Setup.exe -Algorithm SHA256
```

A matching checksum verifies the file against the published checksum; it does not establish independent Authenticode publisher identity. Do not disable Windows security protections.

## Pilot quick start

### First connection

Book a flight through your airline's website. In VingarACARS, open **Settings**, enter the airline website URL and your pilot API key, select your simulator, and choose **Save & Connect**. Optionally remember the key in Windows Credential Manager for automatic connection on future launches.

Use the API key supplied by your airline, not your GitHub credentials or website password. Never post the key in an issue report.

### Track and submit a flight

1. Select the booked flight. A single available booking is selected automatically; use **Refresh bookings** if necessary.
2. With your aircraft parked at the correct departure airport, select **Start Flight**. Wait until the client is receiving flight data before moving.
3. Fly normally. The client reports live progress to phpVMS. You can minimize the ACARS window while flying.
4. After landing and parking at your destination, select **Finish Flight**.
5. Review the recorded totals and select **Submit PIREP**. The server determines whether the report is accepted.

Select **Submit Later** if you need to return to a finished recording before submitting it.

## Flight recovery and offline operation

Flight recordings are kept locally so an interruption does not automatically discard the entire flight. If ACARS closes or restarts, reconnect to the original airline using the same pilot account, then open **Flight recovery** and select the saved flight.

| Action | When to use it |
| --- | --- |
| **Resume Flight** | An interrupted flight that is still in progress. |
| **Submit PIREP** | A completed flight awaiting review and submission. ACARS selects the existing online or deferred filing path automatically. |
| **Advanced support** | Diagnostic exports, server status checks and exceptional administrator-assisted recovery. |

A fixed restart timeout or simulator pause is not required. Nevertheless, finishing an active flight before updating is recommended whenever possible. Missing time and distance are not credited, fuel across an interruption uses measured endpoint changes, and a missed touchdown does not generate an invented landing rate. Filing checks still apply, and some incomplete recordings may not be eligible for submission.

When phpVMS is temporarily unavailable, recently authenticated cached bookings may be available under the existing offline rules. ACARS preserves locally recorded data. Reconnect when the server becomes available and use the recovery interface to submit an eligible completed flight.

Duplicate PIREP protection remains in place. If a submission outcome is uncertain, check the server before attempting another submission. Only use administrative guard-release controls after the original PIREP state has been reconciled.

By default, submitted flight recordings are cleaned up automatically. Enable **Keep submitted flight recordings for support** in Settings if you need to retain them. Unresolved sessions are preserved.

## phpVMS integration

VingarACARS relies on the standard phpVMS REST API for authentication, bookings, PIREP creation, position and status reports, and filing. No VingarACARS Laravel module, custom database migration or additional server API is necessary for new flights.

Fuel measurements are submitted in pounds using the native API convention. phpVMS handles its internal processing and configured website display units. The pilot does not configure a separate fuel conversion mode.

Aircraft identification is local and advisory. The booked aircraft and its eligibility remain governed by phpVMS. VingarACARS does not implement custom server-side aircraft enforcement.

If upgrading from an older client that required the VingarACARS server module, finish or reconcile outstanding sessions first, particularly older kilogram-input sessions, and refresh cached bookings online. Once those sessions and any older clients relying on the module are resolved, the module can be disabled.

## Updates

Open **Settings → Application updates → Check for updates**. The application uses published stable GitHub releases and checks the release asset's SHA-256 digest before installation. Complete or save any active flight before installing an update.

## Building from source

Source builds are intended for developers and maintainers, not pilots.

### Requirements

- Windows x64 build environment with the required Microsoft Visual C++ x64 runtime installed.
- [Inno Setup 7 or later](https://jrsoftware.org/isinfo.php), subject to its [applicable licensing terms](https://jrsoftware.org/inno-setup/purchase).
- Internet access to acquire verified runtime and build prerequisites.
- The version-matched VingarACARS application source archive or equivalent source checkout.

Extract the source into a fresh directory and run:

```bat
build-installer.bat
```

The existing build script prepares the pinned Python environment and SQLite runtime, runs the focused checks, creates and checks the frozen Windows application, compiles the installer, and generates checksums and release evidence. FSUIPC7 does not need to be installed on the build machine. No simulator SDK is required.

Build output is written to `build-output\<version>-<unique suffix>\`. The 1.3.8 build generates `VingarACARS-1.3.8-Setup.exe`, its checksum and `VingarACARS-1.3.8-application-source.zip`. A source ZIP alone is not a compiled installer.

Dependency versions are recorded in `requirements.txt` and `requirements-build.txt`. The build is not claimed to be bit-for-bit reproducible. Routine builds use 90 focused checks; extended regression coverage remains available for development changes. Refer to [SOURCE-AND-BUILD.md](SOURCE-AND-BUILD.md) and [TEST-RESULTS.txt](TEST-RESULTS.txt).

## License, attribution and corresponding source

VingarACARS application code is licensed under the [GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)](LICENSE). Third-party components retain their own licenses. Vingar names and logo artwork are subject to separate rights; the application license does not grant trademark rights. See [TRADEMARKS.md](TRADEMARKS.md).

The version-matched application source archive and build scripts are provided alongside binary releases on [GitHub Releases](https://github.com/OhMyRedbeard/VingarACARS/releases). See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), [SOURCE-AND-BUILD.md](SOURCE-AND-BUILD.md), the bundled `THIRD-PARTY-LICENSES` directory, and the included GPL and LGPL license texts for detailed notices and source information.

### Qt / PySide6 / Shiboken6

Version 6.12.1 is pinned in this release. Applicable LGPL/GPL terms and notices are retained.

- [Qt 6.12.1 complete upstream source archive](https://download.qt.io/official_releases/qt/6.12/6.12.1/single/qt-everywhere-src-6.12.1.tar.xz)
- [PySide6 and Shiboken6 6.12.1 complete upstream source archive](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.1-src/pyside-setup-everywhere-src-6.12.1.tar.xz)
- [Qt open-source LGPL obligations](https://www.qt.io/development/open-source-lgpl-obligations)
- [Qt third-party licenses](https://doc.qt.io/qt-6/licenses-used-in-qt.html)
- [GNU LGPL v3](https://www.gnu.org/licenses/lgpl-3.0.html) and [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html)

Qt libraries are dynamically loaded and distributed separately from the application executable. Users may replace them with compatible modified libraries for debugging modifications. VingarACARS imposes no additional restrictions on reverse engineering for that purpose. Any applicable modifications and corresponding source for the actual distributed libraries must accompany the distribution or be made available through a compliant source delivery arrangement. The upstream links alone do not establish exact wheel-build provenance.

### Other components

| Component | Source, license or official download |
| --- | --- |
| Python 3.14.10 | [Source and downloads](https://www.python.org/ftp/python/3.14.10/) · [Python license](https://docs.python.org/3/license.html) |
| SQLite 3.54.1 | [Official source](https://sqlite.org/download.html) · [Public domain declaration](https://sqlite.org/copyright.html) |
| PyInstaller 6.22.3 | [Versioned source and distribution](https://pypi.org/project/pyinstaller/6.22.3/) (GPL with bootloader exception) |
| Keyring and transitive packages | Exact versions and license notices in the build dependency inventory and bundled notices |
| Montserrat | [SIL Open Font License](https://openfontlicense.org/) · bundled font notice |
| FSUIPC7 | [Official external download](https://fsuipc.com/downloadspage/) |
| Microsoft Visual C++ runtime | [Microsoft documentation and official download](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/) |
| Inno Setup | [Official site](https://jrsoftware.org/isinfo.php) · [Licensing information](https://jrsoftware.org/inno-setup/purchase) |

Python's bundled native components (including OpenSSL and Expat) have their own notices; refer to the actual packaged component inventory. FSUIPC7 binaries and SDK files, Microsoft runtime DLLs, and the former Python-SimConnect integration are not distributed with VingarACARS 1.3.8. Required external applications remain subject to their respective terms.

## Support and known limitations

- X-Plane 12 remains experimental.
- Aircraft identification depends on the values exposed by the simulator. An unidentified aircraft warning does not by itself prevent filing.
- Time and distance cannot be reconstructed reliably when telemetry was not recorded; missed touchdown information may prevent submission.
- Server-side eligibility and PIREP acceptance are determined by phpVMS.
- The installer is unsigned. A matching download checksum is not a publisher signature.

See the [pilot guide](PILOT-GUIDE.md) for additional instructions and [security policy](SECURITY.md) for vulnerability reporting. Report application problems through the [GitHub issue tracker](https://github.com/OhMyRedbeard/VingarACARS/issues). Include the client version, simulator, relevant error message and reproduction details. Share only redacted diagnostic recordings when needed; never post API keys, the entire local database or private flight information.

VingarACARS is an independent project, not an official product of phpVMS, Microsoft, FSUIPC or Laminar Research. Third-party trademarks belong to their respective owners.
