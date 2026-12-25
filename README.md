# WiFi Security Scanner

### Advanced Wi-Fi Network Analysis for Windows

WiFi Security Scanner is a native Windows desktop application developed in C. It is designed to scan, monitor and analyze nearby wireless networks through a graphical user interface.

The application provides detailed information about wireless network conditions, signal strength, channel distribution, channel widths, frequency overlap, security configurations and Wi-Fi adapter capabilities.

With separate **Standard** and **Expert** operating modes, the application provides an accessible interface for everyday use while retaining advanced analysis and configuration options.

## Features

- **Wi-Fi Network Scanning** – Scan and identify nearby wireless networks, including their SSIDs, BSSIDs, channels, signal levels and security configurations.
- **Signal Monitoring** – Monitor wireless network conditions using configurable scan intervals and monitoring durations.
- **Signal History** – Track signal strength over time with graphical history for individual wireless networks.
- **Signal Graphs** – Visualize signal levels and compare networks using per-network graphs and historical measurements.
- **Multi-Band Analysis** – Analyze 2.4 GHz, 5 GHz and 6 GHz frequency bands, depending on adapter and driver capabilities.
- **Channel Analysis** – Examine channel distribution, reported channel widths, frequency positions and overlapping networks.
- **Channel Width Analysis** – Visualize reported channel widths and channel overlap across supported frequency bands.
- **Wi-Fi Security Assessment** – Review detected wireless security and encryption configurations.
- **Wi-Fi 6E and Wi-Fi 7 Awareness** – Identify supported wireless technologies and adapter capabilities where reported by the hardware and driver.
- **Standard and Expert Modes** – Choose between a streamlined interface and additional advanced controls.
- **Network Filtering** – Filter detected networks by band and other available criteria.
- **Network History Cleanup** – Configure the handling of networks that are no longer detected.
- **CSV Export** – Export detected network information for further analysis.
- **HTML Reports** – Generate detailed reports with channel and network analysis information.
- **IEEE OUI Database** – Update the vendor identification database used for MAC address analysis.
- **Native Windows Interface** – Built specifically for the Windows desktop environment.

## Technology

- Programming language: C
- Platform: Microsoft Windows
- Development environment: Microsoft Visual Studio
- Windows Win32 API
- Windows WLAN API

## Screenshots

### Main Application

The main interface provides Wi-Fi scanning, signal monitoring, network filtering, adapter capability information and access to the analysis tools. Standard and Expert modes provide different levels of interface complexity.

### Signal History and Channel Analysis

Visual analysis of wireless networks across the 2.4 GHz, 5 GHz and 6 GHz bands. The graphs display signal history, reported channel widths and channel overlap information.

![WiFi Security Scanner Main Application](images/wifi_security_scanner_readme_sanitized.png)


### HTML Channel Width Overlap Report

The HTML report provides a detailed view of reported channel widths, frequency ranges, overlapping channels and detected wireless networks.

![HTML Channel Width Overlap Report](images/html-channel-width-overlap-report.png)

## Installation

Two download options are available:

### Windows Installer (Recommended)

1. Download `WiFiSecurityScanner_Setup_5.9.9.exe` from the [Releases](../../releases) page.
2. Run the installer.
3. Follow the installation instructions.
4. Launch WiFi Security Scanner from the Start Menu.

The installer is digitally signed with a Certum Code Signing certificate.

### Portable Version

1. Download `WifiSecurityScanner_5.9.9.zip` from the [Releases](../../releases) page.
2. Extract the ZIP package.
3. Run `WifiSecurityScanner.exe`.

No installation is required for the portable version.

WiFi Security Scanner is proprietary software. All rights reserved.

## System Requirements

- Windows 10 or Windows 11
- Compatible Wi-Fi adapter
- Appropriate adapter and driver support for the frequency bands being analyzed
- Windows WLAN service enabled

Available features and frequency-band information depend on the wireless adapter, driver and Windows WLAN API capabilities.

## License

WiFi Security Scanner is proprietary software. All rights reserved.

Unauthorized copying, modification, redistribution or commercial use
is prohibited without prior written permission from the copyright holder.
