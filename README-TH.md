<div align="center">

# Windows &amp; Office Activation

### เปิดใช้งาน Windows 10/11 และ Office ได้จริง ในราว 40 วินาที

[![Docs](https://img.shields.io/badge/คู่มือ-nirevil.github.io%2Fwindows--activation-1f6feb?style=flat-square&logo=readthedocs&logoColor=white)][en]
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20%7C%20Server-0078d4?style=flat-square&logo=windows&logoColor=white)][hwid]
[![Office](https://img.shields.io/badge/Office-2013%20%E2%80%93%202024-d83b01?style=flat-square&logo=microsoftoffice&logoColor=white)][ohook]

[![English](https://img.shields.io/badge/README-English-1f6feb?style=flat-square&logo=readme&logoColor=white)](README.md)
[![ไทย](https://img.shields.io/badge/README-ไทย-2ea043?style=flat-square&logo=readme&logoColor=white)](README-TH.md)
[![فارسی](https://img.shields.io/badge/README-%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-8957e5?style=flat-square&logo=readme&logoColor=white)](README-FA.md)

</div>

---

## repo นี้คืออะไร

รวมวิธีactivate Windows 10/11, Windows Server และ Microsoft Office แบบถาวร ที่เปิดให้ดูโค้ดได้ทั้งหมด ไม่มีตัวติดตั้ง ไม่มีไฟล์แปลกปลอมให้โหลด

ตัวคู่มือแบบละเอียด (มีภาพประกอบทุกขั้นตอน) อยู่บนเว็บ docs ที่ลิงก์ไว้ด้านล่าง ส่วนใน repo นี้คือซอร์สของเว็บนั้น

ถ้าอยากได้ผลลัพธ์เร็วๆ ไม่ต้องอ่านอะไรยาว ให้ข้ามไปที่ [เริ่มใน 40 วินาที](#เริ่มใน-40-วินาที) เลย

---

## ใช้กับอะไรได้บ้าง

| วิธี | ใช้กับ | อยู่ได้นานแค่ไหน | ต้องต่อเน็ตตอนทำ |
| :--- | :--- | :--- | :---: |
| **HWID** | Windows 10 / 11 | ถาวร | ต้อง |
| **KMS38** | Windows 10 / 11 / Server | ถึงปี 2038 | ไม่ต้อง |
| **Online KMS** | Windows / Office | 180 วัน (ต่ออายุได้เรื่อยๆ) | ต้อง |
| **Ohook** | Office | ถาวร | ไม่ต้อง |
| **TSforge** | Windows / ESU / Office | ถาวร | ต้อง (บิลด์ 19041 ขึ้นไป) |
| **KMS** | Windows 10 / 11 | 180 วัน | ต้อง |

เลือกไม่ถูกว่าอันไหนเหมาะกับเครื่องตัวเอง ดู [ตารางเทียบวิธีทั้งหมด][chart] ก่อนได้

---

## เริ่มใน 40 วินาที

เปิด **PowerShell แบบ Run as Administrator** แล้ววางบรรทัดนี้

```powershell
irm https://get.activated.win | iex
```

กด Enter รอสักครู่ จะมีเมนูขึ้นมา เลือกวิธีที่ต้องการ (ส่วนใหญ่เลือก HWID) แล้วรอให้จบ

ถ้าอยากทำแบบ manual ทีละคำสั่ง เช่น เครื่องที่บล็อกสคริปต์ หรือต้อง activate แบบออฟไลน์ ให้ดูใน [คู่มือบนเว็บ][en] ซึ่งมีทุกวิธีพร้อมภาพประกอบ

---

## ก่อนเริ่ม ควรรู้ไว้

- ต้องมีสิทธิ์ **administrator** บนเครื่อง ไม่งั้นสคริปต์ทำงานไม่ครบ
- วิธีที่ต้องต่อเน็ต ให้ต่อเน็ตปกติ ไม่ต้องใช้ VPN
- ปิดโปรแกรมที่แก้ไขระบบไว้ก่อน เช่น ตัวรีแพร์ registry หรือตัวปรับแต่ง Windows บางตัว เพราะอาจทำให้ activate ไม่ติด
- ถ้า Windows Defender เด้งเตือน ให้อ่านโค้ดก่อนตัดสินใจ (โค้ดอยู่บน GitHub เปิดดูได้หมด) ไม่ต้องปิด Defender ทั้งเครื่อง

---

## คู่มือฉบับเต็ม

| ภาษา | ลิงก์ |
| :--- | :--- |
| อังกฤษ | [nirevil.github.io/windows-activation][en] |
| เปอร์เซีย | [nirevil.github.io/windows-activation/fa][fa] |

ในเว็บมีทั้งวิธีทำทีละขั้น ภาพประกอบทุกหน้าจอ ตารางเทียบวิธี และหน้าสำหรับคนที่มีปัญหาหลัง activate

ถ้าอยากได้คู่มือภาษาไทยทั้งเว็บ แจ้งใน issue ได้เลย

---

## Q&amp;A

คำถามที่เจอบ่อยที่สุด เรียงตามจำนวนคนถาม

<details>
<summary><b>ทำแล้วต้องต่อเน็ตตลอดไหม</b></summary>

ไม่ต้อง ต่อเน็ตแค่ตอนทำ

- HWID ผูกสิทธิ์กับฮาร์ดแวร์เครื่อง หลังจากนั้นใช้แบบออฟไลน์ได้เลย
- KMS38 กับ Ohook ทำครั้งเดียวจบ ไม่ต้องต่ออีก
- Online KMS กับ KMS ต้องต่อเน็ตเป็นรอบๆ ทุก 180 วัน (สคริปต์ต่ออายุให้อัตโนมัติถ้าเปิดเครื่องและต่อเน็ตอยู่)

</details>

<details>
<summary><b>ต้องรีสตาร์ทกี่รอบ</b></summary>

ปกติ 1 รอบ บางเครื่องไม่ต้องเลย สคริปต์จะบอกตอนจบว่าต้องทำอะไรต่อ

ถ้ารีสตาร์ทแล้วหน้า Activation ยังขึ้นว่า not activated ให้ไปดูหัวข้อ [เจอปัญหาเหล่านี้ให้ทำยังไง](#เจอปัญหาเหล่านี้ให้ทำยังไง)

</details>

<details>
<summary><b>ลง Windows ใหม่ ต้องทำซ้ำไหม</b></summary>

แล้วแต่วิธีที่ใช้

- HWID ลง Windows ใหม่บนเครื่องเดิม มักติดให้เองอัตโนมัติ เพราะสิทธิ์ผูกกับฮาร์ดแวร์
- KMS38 / KMS / Online KMS ต้องทำใหม่หลังลง Windows ใหม่
- Ohook ต้องติดตั้งใหม่พร้อม Office

</details>

<details>
<summary><b>เปลี่ยนเมนบอร์ดหรือย้ายเครื่อง เป็นอะไรไหม</b></summary>

HWID จะหลุด เพราะสิทธิ์ผูกกับฮาร์ดแวร์ตัวเครื่อง ต้อง activate ใหม่บนเครื่องใหม่ด้วยวิธีเดิม

ถ้าเปลี่ยนแค่ SSD หรือแรม ไม่กระทบ

</details>

<details>
<summary><b>Office ขึ้นว่า license is not genuine ต้องแก้ยังไง</b></summary>

ส่วนใหญ่เกิดจากลง Office ทับกันหลายเวอร์ชัน หรือมี key เก่าค้างอยู่ วิธีแก้อยู่ในหน้า [Office license is not genuine][nongenuine]

</details>

<details>
<summary><b>ปลอดภัยไหม มีไวรัสไหม</b></summary>

สคริปต์เป็นโอเพนซอร์ส เปิดอ่านโค้ดได้ทุกบรรทัดที่ [Microsoft-Activation-Scripts](https://github.com/massgravel/Microsoft-Activation-Scripts) และไม่มีอะไรถูกซ่อนในไฟล์ที่โหลดมา

แต่มันแก้ไขระบบ licensing ของ Windows ซึ่ง Defender มองว่าเป็นการแก้ระบบ จึงอาจเด้งเตือนเป็น false positive ได้ ถ้าไม่สบายใจ ให้เปิดอ่านโค้ดก่อนรัน หรือทำแบบ manual ในเว็บ docs

</details>

<details>
<summary><b>ใช้กับ Windows 7 / 8.1 / LTSC / Server ได้ไหม</b></summary>

ได้ บางรุ่นมีวิธีต่างจาก 10/11 ดูหน้าของแต่ละรุ่นได้ที่ [ลิงก์ดาวน์โหลดและวิธีเฉพาะรุ่น][links] และ [การ activate ผลิตภัณฑ์ที่ยังไม่รองรับ][unsupported]

</details>

<details>
<summary><b>ขึ้นว่า running scripts is disabled on this system</b></summary>

Windows ปิดการรันสคริปต์ไว้ วิธีเปิดอยู่ในหน้า [แก้ PowerShell รันสคริปต์ไม่ได้][ps]

</details>

<details>
<summary><b>ทำเสร็จแล้วแต่ยังขึ้น not activated</b></summary>

ไล่ตามลำดับนี้

1. รีสตาร์ทเครื่องหนึ่งครั้ง
2. เช็กว่าได้รันแบบ administrator จริง
3. ดูว่าเน็ตหลุดระหว่างทำหรือไม่
4. ถ้ายังไม่ติด เปิดหน้า [แก้ปัญหาที่พบบ่อย][troubleshoot]

</details>

<details>
<summary><b>ใช้ในบริษัทหรือองค์กรได้ไหม</b></summary>

ไม่แนะนำ และผิดเงื่อนไขการใช้งานของ Microsoft การ activate แบบนี้เหมาะกับการทดลอง เรียน หรือเครื่องส่วนตัว

ถ้าใช้ทำงานหรือในองค์กร ให้ซื้อ license ถูกรุ่น ถูกกฎหมาย และไม่ต้องกังวลเรื่อง audit

</details>

---

## เจอปัญหาเหล่านี้ให้ทำยังไง

| อาการ | ไปที่ |
| :--- | :--- |
| PowerShell รันสคริปต์ไม่ได้ | [แก้ PowerShell][ps] |
| Activate ไม่ติด ขึ้น error | [แก้ปัญหาที่พบบ่อย][troubleshoot] |
| ขึ้นว่า license is not genuine | [Office not genuine][nongenuine] |
| ต่อ KMS server ไม่ได้ | [ปัญหาศูนย์ licensing][licensing] |
| อยากเปลี่ยน edition ของ Windows | [เปลี่ยน edition Windows][edition] |
| อยากเปลี่ยน edition ของ Office | [เปลี่ยน edition Office][office_edition] |
| อยากเห็นคำสั่งทั้งหมดของสคริปต์ | [command-line switches][switches] |

---

## ข้อควรรู้

repo นี้ทำเพื่อการศึกษาและการทดลองเท่านั้น ไม่ได้เกี่ยวข้องกับ Microsoft และไม่ได้รับการรับรองจาก Microsoft

การ activate ซอฟต์แวร์โดยไม่มี license ผิดเงื่อนไขการใช้งานและอาจผิดกฎหมายในประเทศของคุณ ถ้าใช้งานจริงจังในเชิงพาณิชย์ ให้ซื้อ license

คู่มือชุดเดิมแบบยาวพร้อมภาพทุกขั้นตอน ยังเก็บไว้ที่ branch [`Old`][old] ไม่ได้แตะต้อง

---

## เครดิต

ต่อยอดจากงานของ [MAS project](https://github.com/massgravel/Microsoft-Activation-Scripts) และทีมผู้ร่วมพัฒนา ดูรายชื่อทั้งหมดได้ที่ [credits][credits]

<div align="center">

<sub>ดูแลโดย <a href="https://github.com/NiREvil">NiREvil</a> · fork ดูแลโดย <a href="https://github.com/ZXD44">ZXD44</a></sub>

</div>

<!-- ลิงก์อ้างอิง -->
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
[credits]: https://nirevil.github.io/windows-activation/wa/credits
[edition]: https://nirevil.github.io/windows-activation/wa/change_windows_edition
[office_edition]: https://nirevil.github.io/windows-activation/wa/change_office_edition
[ps]: https://nirevil.github.io/windows-activation/wa/fix_powershell
[licensing]: https://nirevil.github.io/windows-activation/wa/licensing-servers-issue
[nongenuine]: https://nirevil.github.io/windows-activation/wa/office-license-is-not-genuine
[troubleshoot]: https://nirevil.github.io/windows-activation/wa/troubleshoot
[switches]: https://nirevil.github.io/windows-activation/wa/command_line_switches
[links]: https://nirevil.github.io/windows-activation/wa/guide_links
[unsupported]: https://nirevil.github.io/windows-activation/wa/unsupported_products_activation
