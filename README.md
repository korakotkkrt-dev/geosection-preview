# GeoSection (รุ่นทดลอง / preview)

โปรแกรมเดสก์ท็อปสำหรับ Windows ช่วยงานวิศวกรรมธรณีเทคนิค: สร้างผิวดิน 3 มิติ หน้าตัด Profile หลุมเจาะ วิเคราะห์เสถียรภาพลาดด้วยวิธี LEM และส่งออกรายงาน

หน้านี้ใช้แจกไฟล์สำหรับทดลองใช้เท่านั้น ไม่มีซอร์สโค้ดในที่เก็บนี้

## ลิงก์ทั้งหมดอยู่ที่หน้านี้

ลิงก์เดียวที่ต้องจำคือหน้านี้: https://github.com/korakotkkrt-dev/geosection-preview (ทุกลิงก์ด้านล่างเปิดจากที่นี่ได้)

| ต้องการ | ลิงก์ |
|---|---|
| โหลดโปรแกรม (zip) | [Release v7.0-preview-2026-12-16](https://github.com/korakotkkrt-dev/geosection-preview/releases/tag/v7.0-preview-2026-12-16) |
| ดูหน้าตาโปรแกรมทั้งหมด (ภาพ + คำอธิบาย) | [docs/ui-review/README.md](docs/ui-review/README.md) |
| สรุป Design System (ฟอนต์ สี ไอคอน ปุ่ม) | [UI_DESIGN_SYSTEM.md](docs/ui-review/UI_DESIGN_SYSTEM.md) |
| โครงสร้างหน้าจอและเมนู | [UI_STRUCTURE.md](docs/ui-review/UI_STRUCTURE.md) |
| ภาพหน้าจอหลัก 3 หน้า | [01](docs/ui-review/01-main-screen.png) · [02](docs/ui-review/02-main-screen.png) · [03](docs/ui-review/03-main-screen.png) |
| ภาพเพิ่มเติม (เมนู ไดอะล็อก มุมมอง) | [docs/ui-review/screenshots/](docs/ui-review/screenshots/) |
| รุ่น dev 21 ธ.ค. 2026: หน้า 1 วาด 3 มิติแบบ SketchUp, Points, Set Grid, ผิว Arc (ภาพ + คำอธิบายการทำงาน + สิ่งที่ขอให้ตรวจ) | [docs/dev-review-2026-12-21/README.md](docs/dev-review-2026-12-21/README.md) |

## ดาวน์โหลด

ไปที่ [Releases](../../releases/latest) แล้วโหลดไฟล์ `GeoSection_Portable_...zip` (ประมาณ 117 MB)

## วิธีใช้

1. แตก zip ทั้งไฟล์ไปไว้ในโฟลเดอร์ที่เขียนไฟล์ได้ เช่น `C:\GeoSection` อย่าเปิดจากในไฟล์ zip
2. ดับเบิลคลิก `GeoSection.exe` (ไม่ต้องติดตั้ง Python เพราะมีมาในโฟลเดอร์ `python\` แล้ว)
3. ถ้า Windows ขึ้น "Windows protected your PC" (SmartScreen) ให้กด **More info** แล้ว **Run anyway** เพราะโปรแกรมนี้ยังไม่ได้ลงลายเซ็นดิจิทัล

## ลองสร้างผิว 3 มิติโดยไม่ต้องมีโมเดลโดรน

- เมนู Soil > "Profile ใหม่ (วาดเอง)" ใส่ความยาว แล้ววาดผิวดินด้วยเครื่องมือ Ground (คลิก หรือพิมพ์ `x z` แล้วกด Enter)
- แผงขวา "เครื่องมือ" เลือก Pull (ดึง) หรือ Arc: คลิก ลากเมาส์ หรือพิมพ์ค่า เช่น `12`, `6;6`, `35`, `10;20`, `11.5m`
- ผิวที่ได้เป็นสมมติฐานจากเส้นเดียว ไม่ใช่ผลการวัดจริง

## ข้อจำกัด

- เป็นรุ่นทดลอง ทดสอบบนเครื่องผู้พัฒนาเครื่องเดียว ยังไม่ผ่านการทดสอบบนเครื่องอื่นหลายเครื่อง
- 3 มิติแบบ mesh ต้องการการ์ดจอที่รองรับ OpenGL ถ้าไม่มีจะแสดงเป็นจุดสี
- การนำเข้าโมเดลโดรนต้องมีไฟล์ผลลัพธ์จาก WebODM
- ผลวิเคราะห์เป็นเครื่องมือช่วยงานวิศวกรรม ต้องให้วิศวกรผู้รับผิดชอบตรวจสอบก่อนนำไปใช้จริง
- โฟลเดอร์ที่แตกแล้วประมาณ 300 MB เพราะรวม Python และไลบรารีไว้ให้
- ยังไม่ได้กำหนดสัญญาอนุญาตการใช้งาน (license)

## ตรวจไฟล์

SHA-256 ของ zip รุ่น `7.0-preview-2026-12-16`:

```
C39866E5B0693014C39DC163CA0C1B94CB542A8C68DB5D2A82345137ACA15F56
```

ตรวจใน PowerShell: `Get-FileHash .\GeoSection_Portable_7.0-preview-2026-12-16.zip -Algorithm SHA256`

แจ้งปัญหาได้ที่แท็บ Issues
