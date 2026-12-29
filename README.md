<p align="center"><img src="screenshots/logo.png" alt="Microsoft Safety Scanner 2026 logo" width="96"></p>
<h1 align="center">Microsoft Safety Scanner 2026</h1>
<p align="center">Portable on-demand malware scanner from Microsoft that checks a Windows PC for viruses, spyware and unwanted software</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-GPL-3.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-1.463.531.0-informational">
</p>

<p align="center">
  <a href="https://software-expert.cc/download_microsoft-safety-scanner-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

Microsoft Safety Scanner 2026 is the current build of Microsoft's one-shot malware scanner, signed 29 November 2026 as version 1.463.531.0 (228 MB, single file msert.exe). It is not an antivirus suite and does not install anything: you run the file, pick a scan type, and when the scan finishes you close the window. The package carries its own definitions and stops working ten days after the day it was downloaded, so the copy you use should always be the one from the current period.

The first screen offers three radio buttons: Quick scan checks the places malware usually hides in memory, startup entries and common folders; Full scan walks every file on the fixed disks; Custom scan lets you point it at a folder. The window then shows a progress page with a path and file count while it works, and ends on a Scan results page that either lists what was found and removed or reports that no viruses, spyware or other potentially unwanted software were detected. The same window title displays the scanner engine build (1.0.3001.0) while the file version is 1.463.531.0. The tool needs administrator rights, runs alongside Windows Defender rather than replacing it, and offers no real-time protection. This repository covers the Windows edition: requirements, feature tour, scan steps, real interface screenshots and a short FAQ. The button above leads to our own download page.

## Screenshots

![Microsoft Safety Scanner 2026 start window with Quick scan, Full scan and Custom scan radio buttons](screenshots/mss-2026-scan-types.png)

![Microsoft Safety Scanner 2026 scan results page reporting that no viruses, spyware or unwanted software were detected](screenshots/mss-2026-scan-results.png)

<p align="center">
  <a href="https://software-expert.cc/download_microsoft-safety-scanner-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## What's inside

- **Three scan types:** Quick scan looks at the locations malware usually occupies, Full scan checks all fixed drives file by file, and Custom scan limits the run to a folder you choose.
- **Portable single file:** The whole tool is one executable, msert.exe; it needs no installation, no reboot and leaves nothing in Programs and Features.
- **Hands-off removal:** When a threat is found the scanner removes it during the run and reports what it cleaned on the results page, without asking at every file.
- **Signed Microsoft definitions:** Each download bundles freshly signed engine and virus definitions from Microsoft, built on the same code base as Microsoft Defender.
- **Clear result report:** The final page states plainly whether anything was detected, and the run writes its findings to a log next to the executable for later reading.
- **Coexists with Defender:** The scanner runs on demand beside the installed antivirus, adds no background service and does not change existing protection settings.
- **Works from Safe Mode:** Because it is a standalone executable it can be started in Safe Mode when malware blocks normal tools from launching.
- **No account, no telemetry setup:** There is no sign-in, no licence key and no configuration wizard; the only choice is the scan type.

## How it works

1. Press the download button on this page and save msert.exe from the landing page; the file is about 228 MB because the definitions are inside it.
2. Right-click msert.exe and choose Run as administrator, accept the licence terms and wait for the main window to appear.
3. Pick Quick scan for the usual hiding places, Full scan for every file on the drives, or Custom scan to browse to a single folder, then press Next.
4. Let the progress page finish; the Scan results page reports either the detected items that were removed or that nothing was found.
5. Read the detail if you need it in the msert.log file created beside the executable, then delete the scanner file; a new download is required after ten days.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | Windows 7, 8, 8.1, 10 or 11 | Windows 11 or Windows 10 (64-bit) |
| Processor | 1 GHz or faster CPU | Multi-core CPU for a full scan |
| Memory (RAM) | 512 MB minimum | 2 GB or more |
| Disk Space | About 250 MB for msert.exe plus room for the scan log | Free space equal to the executable size |
| Privileges | Administrator rights to start the scan and remove threats | Local administrator account |
| Network | Only needed to download the current scanner package | Any connection |

## Compatibility

- Windows 7, 8, 8.1, 10 and 11, 32-bit and 64-bit editions, from a single msert.exe
- Runs alongside Windows Defender or a third-party antivirus, with no real-time protection of its own
- Scans local fixed disks, removable drives mounted as letters and network shares selected in a custom scan
- Can be started in Safe Mode when normal applications are blocked
- Definitions expire ten days after download; the current package is rebuilt on Microsoft's release cycle

## FAQ

<details>
<summary>Is Microsoft Safety Scanner free?</summary>

Yes. Microsoft distributes it at no cost; there is no licence key, account or paid tier, and this repository only documents the tool.

</details>

<details>
<summary>Does the scanner install on the system?</summary>

No. It is a single executable, msert.exe, that runs from wherever you save it. There is nothing in Programs and Features to uninstall and no service left behind.

</details>

<details>
<summary>How long does the download work?</summary>

Ten days from the day you download it. After that the bundled definitions are too old and the tool asks for a fresh copy, so grab the current package before each scan.

</details>

<details>
<summary>Is it a replacement for Windows Defender?</summary>

No. Safety Scanner is an on-demand second opinion with no background protection. Windows Defender or another antivirus should stay enabled.

</details>

<details>
<summary>What is the difference between quick, full and custom scan?</summary>

Quick scan checks memory, startup items and the folders malware usually uses and takes minutes; full scan reads every file on the fixed disks; custom scan covers only the folder you select.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cc/download_microsoft-safety-scanner-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## License

Released under the GPL-3.0 License. Copyright (c) 2026 Petr Svoboda.
