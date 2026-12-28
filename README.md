# ABC+ (A Better Companion +)

A friendlier way to manage your VRChat projects, alongside the VRChat Creator Companion.

**Website and download: https://zetph.github.io/ABCPlus/**

## Download

Get **ABC-Plus-Setup-x.exe** from the [latest release](../../releases/latest) and run it. ABC+ keeps itself up to date after that.
The portable exe is the same app as a single file, without installing (it doesn't update itself).

## "Windows protected your PC"?

ABC+ isn't code-signed yet. Signing certificates for individual developers in the UK are costly, so for now each build is unsigned. Because of that:

- Windows SmartScreen may show "Windows protected your PC" the first time. Click **More info**, then **Run anyway**.
- A few antivirus scanners that guess from how a file looks (rather than matching known malware) may flag the installer. The major engines (Microsoft Defender, BitDefender, Kaspersky, ESET and others) don't.

To check a download yourself, every release lists:

- **SHA-256 checksums** for each file (also in `SHA256SUMS.txt`). In PowerShell, `Get-FileHash .\ABC-Plus-Setup-x.exe` should print the same value.
- **VirusTotal links** with the full scan results for each file.

## Credits

ABC+ uses [vrc-get](https://github.com/vrc-get/vrc-get)'s open-source library (MIT) to manage projects and packages, and [ALCOM's project templates](https://github.com/vrc-get/vrc-get/tree/master/vrc-get-gui/project-templates) (MPL-2.0) for new projects. ABC+ is a separate app and isn't affiliated with vrc-get, ALCOM or VRChat Inc. Every licence is in the app, under Settings > Credits and licences.
