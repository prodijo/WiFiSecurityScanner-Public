# WiFi Security Scanner

**Advanced Wi-Fi Network Analysis for Windows**

WiFi Security Scanner is a native Windows desktop application for scanning nearby wireless networks and examining their signal characteristics, channel usage, and security settings.

The application uses the Windows Win32 API and Windows WLAN API. It provides Standard and Expert modes so that network information can be viewed at different levels of detail.

## Features

- **Wi-Fi network scanning** – discover wireless networks visible to the computer's Wi-Fi adapter.
- **Signal monitoring** – monitor reported signal levels and observe changes over time.
- **Signal history and graphs** – review recorded signal information and its trends.
- **Multi-band analysis** – examine networks operating on the 2.4 GHz, 5 GHz, and 6 GHz bands when supported by the adapter, driver, and Windows.
- **Channel analysis** – inspect channel use and channel-width information.
- **Wi-Fi security assessment** – view available wireless security information and assessment results.
- **Wi-Fi 6E and Wi-Fi 7 awareness** – identify relevant capabilities where the adapter information and application database provide sufficient information.
- **Standard and Expert modes** – choose between a simplified overview and more detailed technical information.
- **Filtering** – narrow the displayed network results.
- **History management** – review and clear recorded history.
- **CSV export** – export scan information for further analysis.
- **HTML reports** – create reports containing network and channel-analysis information.
- **IEEE OUI database update** – update the vendor lookup database used to identify manufacturers from MAC address prefixes.
- **Native Windows interface** – a desktop interface built with the Windows Win32 API.

Actual scan results and available radio-band information depend on the Wi-Fi adapter, its driver, Windows WLAN support, and the networks within range. The application cannot display information that the adapter or operating system does not expose.

## Screenshots

### Main application

![WiFi Security Scanner main application](images/wifi_security_scanner_readme_sanitized.png)

### HTML channel-width and overlap report

![HTML channel-width and overlap report](images/html-channel-width-overlap-report.png)

## Downloads

Download the version you want from the [GitHub Releases page](https://github.com/prodijo/WiFiSecurityScanner-Public/releases).

### Windows Installer (recommended)

[Download WiFiSecurityScanner_Setup_6.0.0.exe](https://github.com/prodijo/WiFiSecurityScanner-Public/releases/download/v6.0.0/WiFiSecurityScanner_Setup_6.0.0.exe)

### Portable version

[Download WifiSecurityScanner_6.0.0.zip](https://github.com/prodijo/WiFiSecurityScanner-Public/releases/download/v6.0.0/WifiSecurityScanner_6.0.0.zip)

## Installation

### Windows Installer

1. Download **WiFiSecurityScanner_Setup_6.0.0.exe** from the Downloads section above or from the GitHub release assets.
2. Run the installer.
3. Follow the setup instructions.
4. Start **WiFi Security Scanner** from the Windows Start Menu.

The installer is digitally signed with a Certum Code Signing certificate.

### Portable version

1. Download **WifiSecurityScanner_6.0.0.zip** from the Downloads section above or from the GitHub release assets.
2. Extract the ZIP archive to a folder of your choice.
3. Run **WifiSecurityScanner.exe**.

The portable version does not require installation.

## System requirements

- Microsoft Windows 10 or Windows 11.
- A compatible Wi-Fi network adapter.
- A suitable adapter driver installed.
- The Windows WLAN AutoConfig service enabled.
- Adapter and driver support for the wireless information you want to inspect.

Some features and radio-band details may not be available with every adapter or driver.

## Technical information

WiFi Security Scanner is developed in the C programming language for Microsoft Windows. It uses native Windows technologies, including:

- Win32 API for the desktop application interface.
- Windows WLAN API for wireless network information.

The application analyses information made available by Windows and the installed wireless adapter driver. It does not replace the adapter manufacturer's diagnostic tools or guarantee that every network property can be detected.

## Support and issue reporting

For questions, bug reports, or feature requests, use the project's GitHub repository:

- [WiFi Security Scanner – GitHub repository](https://github.com/prodijo/WiFiSecurityScanner-Public)
- [Report an issue](https://github.com/prodijo/WiFiSecurityScanner-Public/issues)
- [View releases](https://github.com/prodijo/WiFiSecurityScanner-Public/releases)

When reporting a problem, include the application version, Windows version, Wi-Fi adapter model, and a description of the issue. Do not include passwords or other sensitive network information.

## License and copyright

Copyright © 2026 Jorma Rodionoff. All rights reserved.

WiFi Security Scanner is proprietary software. No permission is granted to copy, modify, redistribute, or use the software commercially without prior permission from the copyright holder.
