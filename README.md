<div align="center">

# Windows 10 & 11 Activation

### Activated in under 40 seconds.

[![Windows](https://img.shields.io/badge/WINDOWS-10%20%7C%2011-0078D4?logo=windows&logoColor=white)]()
[![License](https://img.shields.io/badge/LICENSE-MIT-green?logo=opensourceinitiative&logoColor=white)](LICENSE)
[![Stars](https://img.shields.io/github/stars/ZXD44/w-a?color=yellow&logo=github&logoColor=white)](https://github.com/ZXD44/w-a/stargazers)

[![README](https://img.shields.io/badge/README-ENGLISH-blue?logo=readme&logoColor=white)](README.md)
[![README](https://img.shields.io/badge/README-فارسی-blue?logo=readme&logoColor=white)](README-FA.md)

</div>

---

**Works with:** Home · Home N · Home Single Language · Home Country Specific · Professional · Professional N · Education · Education N · Enterprise · Enterprise N

<table>
<tr><th align="center">Method 1</th><th align="center">Method 2</th></tr>
<tr>
<td align="center"><b>PowerShell</b><br><sub>recommended · ~40s</sub></td>
<td align="center"><b>CMD</b><br><sub>manual · slmgr</sub></td>
</tr>
<tr>
<td align="center"><a href="#method-1--powershell-recommended">Jump to steps ↓</a></td>
<td align="center"><a href="#method-2--cmd">Jump to steps ↓</a></td>
</tr>
</table>

## Quick start

Open **PowerShell as Administrator**, paste this line, press <kbd>Enter</kbd>, then pick option `1`:

```powershell
irm https://get.activated.win | iex
```

---

## Method 1 — PowerShell (recommended)

> [!TIP]
> There are many ways to launch PowerShell on Windows 10 & 11. [^1]

The fastest one is a Start menu search — follow the steps below.

### Step 1 — Open PowerShell

Hit the <kbd>Start</kbd> / search icon and type `PowerShell`.

> Another easy way: [^2]

<p align="left">
  <img src="https://github.com/user-attachments/assets/5a10538a-c8c2-4934-868b-fd8e910f1f9e" width="540px">
</p>

### Step 2 — Run as Administrator

Click **Run as Administrator** — this method needs **administrative privileges**.

<p align="left">
  <img src="https://github.com/user-attachments/assets/1f25dd2a-16db-4053-a45c-aac6f8a9e470" width="540px">
</p>

### Step 3 — Copy the command

Give it a moment to load, then copy this line:

```powershell
irm https://get.activated.win | iex
```

### Step 4 — Paste and activate

Paste it with a right-click, press <kbd>Enter</kbd>. In the window that opens, choose option `1` and wait a few seconds.

<p align="left">
  <img src="https://github.com/user-attachments/assets/0c3689a1-1595-40b3-97e2-041dac423237" width="540px">
</p>

> [!NOTE]
> ### 🎉 Congratulations
> Your Windows is activated. Press <kbd>Enter</kbd> to exit CMD, close PowerShell, and confirm in the Activation menu. [^6]

---

## Method 2 — CMD

> [!NOTE]
> You need an **Internet** connection. A **VPN is not required**.

### Step 1 — Open Command Prompt

Hit the <kbd>Start</kbd> / search icon, type `CMD`, then run **Command Prompt** as **administrator**.

> Another easy way: [^2]

<p align="left">
  <img src="https://github.com/user-attachments/assets/88ac970a-f24b-4acc-82c0-f8e7c0b05249" width="480px">
</p>

### Step 2 — Install a KMS client key

Pick the key matching your edition from the table below, then run:

```bat
slmgr /ipk yourlicensekey
```

> [!IMPORTANT]
> Replace `yourlicensekey` with the key for **your** edition of Windows.

> [!TIP]
> How to check your Windows edition → [^3]

#### License keys

|           **Edition**           |            **Key**             |
| :-----------------------------: | :----------------------------: |
|              Home               | `TX9XD-98N7V-6WMQ6-BX7FG-H8Q99` |
|             Home N              | `3KHY7-WNT83-DGQKR-F7HPR-844BM` |
|           Home SL [^4]          | `7HNRX-D7KGG-3K4RQ-4WPJ4-YTDFH` |
|           Home CS [^5]          | `PVMJN-6DFY6–9CCP6–7BKTT-D3WVR` |
|          Professional           | `W269N-WFGWX-YVC9B-4J6C9-T83GX` |
|         Professional N          | `MH37W-N47XK-V7XM9-C7227-GCQG9` |
|           Education             | `NW6C2-QMPVW-D7KKK-3GKT6-VCFB2` |
|          Education N            | `2WH4N-8QGBV-H22JP-CT43Q-MDWWJ` |
|           Enterprise            | `NPPR9-FWDCX-D2C8J-H872K-2YT43` |
|          Enterprise N           | `DPH2V-TTNVB-4X9Q3-TJR4H-KHJW4` |

<p align="left">
  <img src="https://github.com/user-attachments/assets/1b6401e6-7e63-4351-8a92-fa355dfc30cf" width="480px">
</p>

<p align="left">
  <img src="https://github.com/user-attachments/assets/90037069-7ea3-44a8-a9fa-e296f5e8d47b" width="340px">
</p>

### Step 3 — Set the KMS machine address

Connect to the KMS server:

```bat
slmgr /skms kms8.msguides.com
```

<p align="left">
  <img src="https://github.com/user-attachments/assets/9d634454-1c59-47da-874e-bfe575288fe6" width="480px">
</p>

<p align="left">
  <img src="https://github.com/user-attachments/assets/2d2e6cfb-4e85-483f-ae0a-c7157d22da36" width="340px">
</p>

### Step 4 — Activate

```bat
slmgr /ato
```

<p align="left">
  <img src="https://github.com/user-attachments/assets/5e495d42-6ce5-4884-9de2-96a56efb4343" width="480px">
</p>

<p align="left">
  <img src="https://github.com/user-attachments/assets/aecd9cfd-8c09-4433-b410-a62205a8d692" width="240px">
</p>

### Step 5 — Verify

Check the activation status again. [^6]

<p align="left">
  <img src="https://github.com/user-attachments/assets/9ca70137-8e2e-4504-a52d-22f41d959bd7" width="480px">
</p>

> [!NOTE]
> ### ✅ Done
> Your Windows is activated successfully.

---

<div align="center">

**Be curious 🤍**

[![Telegram](https://img.shields.io/badge/TELEGRAM-blue?logo=telegram&logoColor=white)](https://t.me/F_NiREvil)
[![Twitter](https://img.shields.io/badge/TWITTER-blue?logo=x&logoColor=white)](https://twitter.com/NiREvil_)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/25423296/163456776-7f95b81a-f1ed-45f7-b7ab-8fa810d529fa.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
  <img alt="Shows an illustrated sun in light mode and a moon with stars in dark mode." src="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
</picture>

</div>

<br>

[^1]: [10 ways to run PowerShell on Windows](https://www.google.com/amp/s/www.minitool.com/news/open-windows-11-powershell.html%3famp)
[^2]: Another easy way: **right-click** the Start menu to open the quick link menu, then select **Windows Terminal (Admin)** on Windows 11 or **Windows PowerShell (Admin)** on Windows 10.
[^3]: To check your Windows version: **right-click** the Start menu → **System**. The edition is shown in the second section under **Edition**. You can also copy the commands from Method 2 and paste them with a **right-click** in CMD or PowerShell.
[^4]: Home Single Language edition.
[^5]: Home Country Specific edition.
[^6]: To see the activation status: ***Settings → Update & Security → Activation***.
