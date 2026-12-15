<div align="center">

# Windows &nbsp;&amp;&nbsp; Office Activation

**Permanent, open-source activation for Windows and Office — in under 40 seconds.**

[![Docs](https://img.shields.io/badge/Documentation-nirevil.github.io%2Fwindows--activation-1f6feb?style=flat-square&logo=readthedocs&logoColor=white)][en]
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20%7C%20Server-0078d4?style=flat-square&logo=windows&logoColor=white)][hwid]
[![Office](https://img.shields.io/badge/Office-2013%20%E2%80%93%202024-d83b01?style=flat-square&logo=microsoftoffice&logoColor=white)][ohook]
[![License](https://img.shields.io/badge/License-MIT-2ea043?style=flat-square&logo=opensourceinitiative&logoColor=white)](LICENSE)

[![English](https://img.shields.io/badge/README-English-1f6feb?style=flat-square&logo=readme&logoColor=white)](README.md)
[![ไทย](https://img.shields.io/badge/README-ไทย-2ea043?style=flat-square&logo=readme&logoColor=white)](README-TH.md)
[![فارسی](https://img.shields.io/badge/README-%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-8957e5?style=flat-square&logo=readme&logoColor=white)](README-FA.md)
[![Legacy](https://img.shields.io/badge/Legacy%20guide-Old%20branch-6e7681?style=flat-square&logo=github&logoColor=white)][old]

</div>

---

## Overview

This repository is the documentation hub for a set of open-source activation methods — **HWID**, **KMS**, **KMS38**, **Ohook**, **TSforge** and **Online KMS** — that activate Windows 10/11, Windows Server and Microsoft Office safely and permanently.

Every method is documented on the [documentation site][en] with step-by-step instructions, a full method comparison and troubleshooting. The repository itself holds the sources for that site.

<div align="center">

| Method | Activates | Validity | Internet | Guide |
| :----- | :-------- | :------- | :------: | :---: |
| **HWID** | Windows 10 / 11 | Permanent | Required | [Read][hwid] |
| **KMS38** | Windows 10 / 11 / Server | Until 2038 | Not required | [Read][kms38] |
| **Online KMS** | Windows / Office | 180 days — lifetime with renewal | Required | [Read][online_kms] |
| **Ohook** | Office | Permanent | Not required | [Read][ohook] |
| **TSforge** | Windows / ESU / Office | Permanent | Required (19041+) | [Read][tsforge] |
| **KMS** | Windows 10 / 11 | 180 days | Required | [Read][kms] |

</div>

> Not sure which one fits your case? Start with the [method comparison chart][chart].

---

## Quick start

Open **PowerShell as Administrator** and run:

```powershell
irm https://get.activated.win | iex
```

The script detects your edition and offers the methods above. For anything manual, follow the [documentation][en] instead — it covers each method in full, including offline variants.

---

## Documentation

| | Language | Entry point |
| :-: | :------- | :---------- |
| 🇦🇺 | **English** | [nirevil.github.io/windows-activation][en] |
| 🇮🇷 | **Persian** | [nirevil.github.io/windows-activation/fa][fa] |

### In this repository

| Path | Contents |
| :--- | :------- |
| [`docs/wa/`](docs/wa/) | Activation methods, comparison chart, troubleshooting |
| [`docs/fa/`](docs/fa/) | Persian translations |
| [`package.json`](package.json) | Documentation site build |
| [`LICENSE`](LICENSE) | MIT |

### Topic index

| Topic | Docs |
| :---- | :--- |
| Activation methods | [HWID][hwid] · [KMS][kms] · [KMS38][kms38] · [Online KMS][online_kms] · [Ohook][ohook] · [TSforge][tsforge] |
| Editions & upgrades | [Change Windows edition][edition] · [Change Office edition][office_edition] · [Evaluation editions][evaluation] |
| Troubleshooting | [Common issues][troubleshoot] · [Fix PowerShell][ps] · [Licensing servers][licensing] · [Non-genuine Office][nongenuine] |
| Reference | [Command-line switches][switches] · [Genuine installation media][media] · [FAQ][faq] |

---

## Legacy guide

The original long-form, screenshot-by-screenshot walkthrough is preserved untouched on the [`Old`][old] branch, together with the [legacy license-key and KMS instructions][old].

---

## Disclaimer

This project is provided **for educational purposes only**. It is not affiliated with, endorsed by, or sponsored by Microsoft.

Activating software without a valid license may violate Microsoft's terms of service and the laws of your country. You are responsible for how you use this material. If you rely on Windows or Office commercially, **buy a genuine license**.

---

## Credits

Built on the work of the [MAS project](https://github.com/massgravel/Microsoft-Activation-Scripts) and its contributors. See the [full credits][credits].

<div align="center">

<sub>Maintained by <a href="https://github.com/NiREvil">NiREvil</a> · Fork maintained by <a href="https://github.com/ZXD44">ZXD44</a></sub>

</div>

<!-- reference links -->
[en]: https://nirevil.github.io/windows-activation/
[fa]: https://nirevil.github.io/windows-activation/fa/
[old]: https://github.com/NiREvil/windows-activation/tree/Old
[chart]: https://nirevil.github.io/windows-activation/wa/chart
[hwid]: https://nirevil.github.io/windows-activation/wa/hwid
[kms]: https://nirevil.github.io/windows-activation/wa/kms
[kms38]: https://nirevil.github.io/windows-activation/wa/kms38
[online_kms]: https://nirevil.github.io/windows-activation/wa/online_kms
[ohook]: https://nirevil.github.io/windows-activation/wa/ohook
[tsforge]: https://nirevil.github.io/windows-activation/wa/tsforge
[faq]: https://nirevil.github.io/windows-activation/wa/faq
[troubleshoot]: https://nirevil.github.io/windows-activation/wa/troubleshoot
[credits]: https://nirevil.github.io/windows-activation/wa/credits
[edition]: https://nirevil.github.io/windows-activation/wa/change_windows_edition
[office_edition]: https://nirevil.github.io/windows-activation/wa/change_office_edition
[evaluation]: https://nirevil.github.io/windows-activation/wa/evaluation_editions
[ps]: https://nirevil.github.io/windows-activation/wa/fix_powershell
[licensing]: https://nirevil.github.io/windows-activation/wa/licensing-servers-issue
[nongenuine]: https://nirevil.github.io/windows-activation/wa/office-license-is-not-genuine
[switches]: https://nirevil.github.io/windows-activation/wa/command_line_switches
[media]: https://nirevil.github.io/windows-activation/wa/genuine-installation-media
