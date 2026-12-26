<div align="center">

Avarwand

# Windows Toolkit

[![WinGet Package](https://img.shields.io/winget/v/Avarwand.AWT?style=for-the-badge&logo=windows&logoColor=white&label=WINGET&labelColor=1F1F1F&color=0078D4)](https://winstall.app/apps/Avarwand.AWT)


</div>

**AWT** is a modern Windows GUI tool that brings the system settings you otherwise reach through many different menus together in one window: antivirus, network, Wi-Fi, devices on your network, user accounts and groups, and power options.

It lets you check and change these settings quickly, without the command line and without searching through Windows Settings and Control Panel.

## Features

* **User and Groups**: See the logged-on user, computer name, network type (domain, workgroup, or Microsoft Entra ID), and all local, domain, and cloud groups. A live lookup queries the domain controller directly, including nested groups, and shows all sessions on the PC with their IP addresses.
* **Antivirus**: View the Microsoft Defender status and turn individual protection features on or off, or all at once, with optional automatic re-enabling after a set time. Includes quick and full scans, signature updates, exclusions, and recent detections.
* **Network**: Manage network adapters: connect and disconnect, enable and disable (also several adapters at once), renew IP addresses, flush the DNS cache, test the internet connection, and see active connections.
* **Wi-Fi**: Live channel and signal graphs of all nearby access points with zoom and network selection, plus management of saved Wi-Fi profiles, including passwords, export to Excel or CSV, and import from a list.
* **Devices on Network**: Find all devices in your local network, including phones on Wi-Fi, with IP address, hostname, MAC address, estimated connection type, external IP address, and open ports. Results can be sorted, copied, and exported to Excel or CSV.
* **Power**: See battery and power status, switch power plans, and change sleep, display, lid, and processor settings separately for plugged-in and battery operation.
* **Normal User Mode**: Runs without administrator rights as well. Functions that require administrator rights are clearly greyed out and can be unlocked with one click.
* **Built-in Help**: A searchable help page and a reference of common network ports are included in the Info window.
* **Modern GUI**: Clean, fast interface that loads in the background, with colour-coded status information and no command-line knowledge required.

## System Requirements

* Windows 10 or Windows 11
* No additional software required
* Administrator rights are optional; they are needed only to change system settings

## Installation

The easiest way to install AWT is with WinGet:

```powershell
winget install Avarwand.AWT
```

Alternatively, download a release from the [GitHub Releases](https://github.com/avarwand/AWT/releases) page.

When AWT starts, Windows asks whether to allow administrator rights. Choose **Yes** to use all functions, or **No** to run AWT as a normal user with read-only access to protected settings.


## Good to Know

* **Tamper Protection**: Windows does not allow any program to switch off Tamper Protection. When a change needs it, AWT opens the right switch in Windows Security and completes the change automatically once Tamper Protection is off.
* **Wi-Fi scan on Windows 11**: Scanning for Wi-Fi networks requires location access for desktop apps (*Settings > Privacy & security > Location*).
* **Network scans**: Only scan networks that you own or are authorized to examine.
* **Exported files**: Exported Wi-Fi profiles can contain passwords in plain text. Keep these files safe.

## Use Cases

AWT can be useful for:

* Temporarily turning off antivirus protection and reliably turning it back on
* Troubleshooting network and internet connection problems
* Finding the best Wi-Fi channel and checking signal strength
* Backing up and restoring Wi-Fi profiles
* Getting an overview of all devices on a home or office network
* Checking user accounts, group memberships, and sessions
* Adjusting power and sleep settings
* General IT support and administration tasks

---

## License

AWT is **freeware**, released under a custom End User License Agreement (EULA) by **Avarwand**.

You may use and share AWT free of charge, subject to the terms of the included [LICENSE.md](LICENSE.md).

AWT is provided **"as is"**, without warranty of any kind.

---

## Code Statistics

Initial Release: October 2026  <br>
Latest Update: November 2026 (v1.5.3.29)

![Code lines Progression and Complexity Progression](docs/statistics_Codelines_Complexity.svg)

---

## Contributing

AWT is primarily maintained by Avarwand.
Suggestions, bug reports, and improvement ideas are welcome. Pull requests are currently not accepted.

---

## About

**Developed by Avarwand Software**

📧 [avarwand@yahoo.com](mailto:avarwand@yahoo.com)  
🌐 [github.com/avarwand](https://github.com/avarwand/)

© 2026 Avarwand. All rights reserved.



