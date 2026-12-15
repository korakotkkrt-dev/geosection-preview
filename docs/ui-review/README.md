# GeoSection: UI/UX Review Pack

ชุดภาพและเอกสารสำหรับให้ผู้ตรวจ (เช่น ChatGPT) ดูหน้าตาของโปรแกรม **GeoSection** (โปรแกรมเดสก์ท็อป Windows สำหรับงานธรณีเทคนิค) และเสนอแนวทางปรับปรุงการออกแบบ ภาพทุกภาพมาจากโปรแกรมที่เปิดใช้งานจริงบน Windows ไม่ใช่ภาพจำลอง และ **ยังไม่มีการแก้ UI หรือซอร์สโค้ด**

| ไฟล์ | เนื้อหา |
|---|---|
| [UI_DESIGN_SYSTEM.md](UI_DESIGN_SYSTEM.md) | Framework, ฟอนต์, สี (พร้อมอัตราส่วนความต่างสี), ไอคอน, ปุ่ม/มุมโค้ง, ขนาดแผง |
| [UI_STRUCTURE.md](UI_STRUCTURE.md) | โครงหน้าต่าง, หน้าจอหลัก 3 หน้า, เมนู, แผงเครื่องมือ, ไดอะล็อก, การนำทาง |

## วิธีถ่ายภาพ และข้อจำกัดที่ต้องรู้ก่อนดูภาพ

- **ความละเอียดภาพ: 1366 × 768 ไม่ถึง 1920 × 1080** จอของเครื่องนี้รองรับสูงสุด 1366 × 768 (ตรวจจากรายการโหมดแสดงผลของ Windows) จึงถ่ายแบบเต็มจอที่ความละเอียดจริงของจอ ไม่ย่อ ไม่บีบ ไม่ขยาย ภาพจึงยังเล็กกว่าที่ขอ ผมลองเปิดหน้าต่างขนาด 1920 × 1080 นอกจอแล้ว Windows วาดส่วนที่เกินจอไม่ครบ (ภาพว่างเป็นหย่อม) จึงไม่ใช้ภาพนั้น
- โปรแกรม: ซอร์สชุดเดียวกับรุ่นทดลอง [`v7.0-preview-2026-12-16`](https://github.com/korakotkkrt-dev/geosection-preview/releases/tag/v7.0-preview-2026-12-16) รันจากโฟลเดอร์ซอร์สด้วย Python 3.12 (ไม่ได้รันจาก `GeoSection.exe` ที่แพ็ก) บน Windows 11
- หน้าต่างหลักเปิดแบบ **เต็มจอ (fullscreen)** และโหลดโครงการตัวอย่างผ่านขั้นตอนเปิดไฟล์ของโปรแกรม ภาพหน้าต่างและไดอะล็อกถ่ายด้วยฟังก์ชัน Win32 `PrintWindow` จากหน้าต่างที่เปิดอยู่ ภาพเมนูถ่ายจากหน้าจอจริงเพราะเมนูเป็นแบบ native ของ Windows (ตัดเฉพาะมุมบนซ้าย) การคลิกและพิมพ์ทำผ่านสคริปต์ที่สั่งงานโปรแกรมที่เปิดอยู่ ไม่ได้ใช้เมาส์จริงของคนทดสอบ
- **ข้อมูลในภาพเป็นโครงการตัวอย่างที่สร้างขึ้นเอง** (ชื่อ "ตัวอย่างโครงการ (ข้อมูลสมมติ)", หลุมเจาะ BH-1 ถึง BH-3 ค่าสมมติ, ลาด 30 ม.) ไม่ใช้ข้อมูลโครงการจริง ผู้ว่าจ้าง สถานที่ หรือชื่อบุคคล ภาพทั้งหมดถูกดูทีละภาพก่อนเผยแพร่
- ผลคำนวณ F.S. ในภาพเป็นค่าจากข้อมูลสมมติ ใช้ดูหน้าตาของโปรแกรมเท่านั้น
- ใน `03-main-screen.png` ใต้ตาราง Solve Manager มีคำเตือนสีแดง 2 บรรทัด (ชั้นดินมีจุดมุมซ้ำกัน และข้อความเตือนจากการคำนวณ) เกิดจากข้อมูลสมมติที่ผมสร้างและโปรแกรมแสดงตามจริง ไม่ได้ซ่อนหรือแต่งภาพ
- ไม่ได้ทดสอบ: จอความละเอียดสูง / DPI ที่ไม่ใช่ 100 %, เครื่องอื่น

## หน้าจอหลัก 3 หน้า

โปรแกรมมีลูกศรขั้นตอน 4 อัน แต่ใช้ภาพหลัก 3 แบบ (ขั้น "น้ำ" ใช้หน้าจอเดียวกับ "โครงสร้างและวิเคราะห์") จึงถ่ายหน้าจอหลักเป็น 3 ภาพ และเก็บขั้น "น้ำ" กับโหมดร่างรูปดินไว้ใน `screenshots/`

### 01-main-screen.png: พื้นผิวและชั้นดิน

![หน้าจอหลัก 1: พื้นผิวและชั้นดิน](01-main-screen.png)

เมนู 9 เมนู, แถบปุ่มด้านบน, ลูกศรขั้นตอน, Selection/Model explorer ซ้าย, แถบเครื่องมือแนวตั้ง, หน้าตัดพร้อมหลุมเจาะ BH-1..3 และชั้นดิน, การ์ด 3D และแผงเครื่องมือ (Tools) ทางขวา, แถวพิกัดและสวิตช์ snap ด้านล่าง

### 02-main-screen.png: โครงสร้างและวิเคราะห์

![หน้าจอหลัก 2: โครงสร้างและวิเคราะห์](02-main-screen.png)

เมนูแบบ SLOPE/W 7 เมนู, Analysis Explorer และ Solve Manager ซ้าย, แถบเครื่องมือวิเคราะห์, กริดวงเลื่อน เส้นน้ำ ภาระ ตะปูดิน, แถบสวิตช์มุมมองทางขวา, แถวสถานะด้านล่าง

### 03-main-screen.png: ผลและรายงาน

![หน้าจอหลัก 3: ผลและรายงาน](03-main-screen.png)

ผลหลังกด Start: วงเลื่อนวิกฤต แผนที่เส้นชั้น F.S. Legend ตาราง Slip Surfaces และสรุป F.S. แต่ละวิธีที่แผงซ้ายล่าง

## การแก้ไขหลังถ่ายภาพชุดแรก (16 ธ.ค. 2026)

ภาพ `01`–`03` และภาพใน `screenshots/` ที่ไม่ขึ้นต้นด้วย `after-fix-` ถ่ายจากซอร์สชุดเดียวกับรุ่นทดลอง `v7.0-preview-2026-12-16` ต่อมาพบ 2 เรื่องที่แก้ในซอร์สแล้ว **แต่ยังไม่ได้อยู่ใน zip ของรุ่นทดลอง** (zip ยังเป็นไฟล์เดิม ต้องสร้างรุ่นใหม่ถ้าต้องการแจก)

**1. หน้าผล: กริดที่วาดไม่ตรงกับ contour** ใน `03-main-screen.png` กริดเส้นประสีเขียวเอียง แต่ contour เป็นบล็อกตั้งฉากแกน สาเหตุ: โหมด Auto ค้นหาสองแบบ (กรอบสี่เหลี่ยม กับกริดขนานลาด) แล้วเก็บแบบที่ F.S. ต่ำกว่า ในตัวอย่างนี้กรอบสี่เหลี่ยมชนะ contour จึงสร้างจากกรอบนั้น แต่หน้าผลวาดกริดขนานลาดที่แพ้ ซึ่งต่างจาก SLOPE/W ที่ contour อยู่บนกริดเดียวกับที่กำหนดเสมอ หลังแก้ หน้าผลวาดกริดของการค้นหาที่ชนะ (F.S. ไม่เปลี่ยน แก้เฉพาะการวาด)

![หลังแก้: กริดตรงกับ contour](screenshots/after-fix-results-grid-matches-contour.png)

**2. ไดอะล็อกการกระจายค่าพารามิเตอร์: เพิ่มเส้นโค้ง Normal แบบ SLOPE/W** เดิมเป็นฮิสโตแกรมอย่างเดียว ตอนนี้เลือกได้ ฮิสโตแกรม / เส้นโค้ง Normal / ทั้งสอง เส้นโค้งคำนวณจาก (เฉลี่ย, SD) ของค่าอ่าน แรเงา ± 1 SD ช่วงแกนเป็น ± 3 SD และมีช่อง "SD เอง" สำหรับลองดูรูประฆัง (ใช้กับกราฟเท่านั้น ไม่เปลี่ยนค่าในโครงการ) ถ้า SD = 0 (เช่น φ' ของ CL Very Loose ที่ได้จากตารางความสัมพันธ์ ค่าอ่านทุกค่าเท่ากัน) จะแจ้งว่าวางเส้นโค้งไม่ได้ ไม่แต่งความกว้างให้เอง

| ฮิสโตแกรม + เส้นโค้ง (c') | เส้นโค้งอย่างเดียว (c') |
|---|---|
| ![ทั้งสอง](screenshots/after-fix-dialog-distribution-histogram-and-normal-curve.png) | ![เส้นโค้ง](screenshots/after-fix-dialog-distribution-normal-curve-only.png) |

| SD = 0 (φ') | พิมพ์ SD เอง = 1.5 (φ') |
|---|---|
| ![SD 0](screenshots/after-fix-dialog-distribution-sd-zero-note.png) | ![SD เอง](screenshots/after-fix-dialog-distribution-typed-sd.png) |

## ภาพเพิ่มเติม (`screenshots/`)

### มุมมองและเครื่องมือ

**`screenshots/analysis-grid-tool-active.png`** (1366 × 768): ขั้นวิเคราะห์: เครื่องมือ Draw Slip Surface Grid ใช้งานอยู่

![ขั้นวิเคราะห์: เครื่องมือ Draw Slip Surface Grid ใช้งานอยู่](screenshots/analysis-grid-tool-active.png)

**`screenshots/results-slice-information-tool.png`** (1366 × 768): ขั้นผล: เครื่องมือ View Slice Information

![ขั้นผล: เครื่องมือ View Slice Information](screenshots/results-slice-information-tool.png)

**`screenshots/sketch-mode.png`** (1366 × 768): โหมดร่างรูปดิน (ไม่เข้าการคำนวณ)

![โหมดร่างรูปดิน (ไม่เข้าการคำนวณ)](screenshots/sketch-mode.png)

**`screenshots/soil-3d-view.png`** (1366 × 768): ขั้นพื้นผิวและชั้นดิน: การ์ดหลักสลับเป็นแท็บ 3D

![ขั้นพื้นผิวและชั้นดิน: การ์ดหลักสลับเป็นแท็บ 3D](screenshots/soil-3d-view.png)

**`screenshots/soil-arc-tool-active.png`** (1366 × 768): เครื่องมือ Arc ที่กำลังใช้งาน: แถบตัวเลือกและคำใบ้ขึ้นบนการ์ดหลัก (แปลน)

![เครื่องมือ Arc ที่กำลังใช้งาน: แถบตัวเลือกและคำใบ้ขึ้นบนการ์ดหลัก (แปลน)](screenshots/soil-arc-tool-active.png)

**`screenshots/soil-plan-view.png`** (1366 × 768): ขั้นพื้นผิวและชั้นดิน: การ์ดหลักสลับเป็นแท็บแปลน (ไม่มีโมเดลโดรนในตัวอย่าง จึงเห็นแนว Profile A–B)

![ขั้นพื้นผิวและชั้นดิน: การ์ดหลักสลับเป็นแท็บแปลน (ไม่มีโมเดลโดรนในตัวอย่าง จึงเห็นแนว Profile A–B)](screenshots/soil-plan-view.png)

**`screenshots/soil-tool-panel-expanded.png`** (1366 × 768): แผงเครื่องมือด้านขวา เปิดทุกหมวด (หลุมเจาะ และ ระยะ ถูกขยาย)

![แผงเครื่องมือด้านขวา เปิดทุกหมวด (หลุมเจาะ และ ระยะ ถูกขยาย)](screenshots/soil-tool-panel-expanded.png)

**`screenshots/water-step.png`** (1366 × 768): ขั้นน้ำ: แถบเครื่องมือซ้ายเป็นของเส้นน้ำ

![ขั้นน้ำ: แถบเครื่องมือซ้ายเป็นของเส้นน้ำ](screenshots/water-step.png)

### เมนู (ถ่ายจากหน้าจอจริง ตัดเฉพาะมุมบนซ้าย)

**`screenshots/analysis-menu-Define.png`** (640 × 600): เมนู Define (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)

![เมนู Define (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)](screenshots/analysis-menu-Define.png)

**`screenshots/analysis-menu-Draw.png`** (640 × 600): เมนู Draw (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)

![เมนู Draw (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)](screenshots/analysis-menu-Draw.png)

**`screenshots/analysis-menu-Edit.png`** (640 × 600): เมนู Edit (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)

![เมนู Edit (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)](screenshots/analysis-menu-Edit.png)

**`screenshots/analysis-menu-File.png`** (640 × 600): เมนู File (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)

![เมนู File (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)](screenshots/analysis-menu-File.png)

**`screenshots/analysis-menu-Help.png`** (640 × 600): เมนู Help (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)

![เมนู Help (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)](screenshots/analysis-menu-Help.png)

**`screenshots/analysis-menu-View.png`** (640 × 600): เมนู View (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)

![เมนู View (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)](screenshots/analysis-menu-View.png)

**`screenshots/analysis-menu-Window.png`** (640 × 600): เมนู Window (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)

![เมนู Window (ขั้นวิเคราะห์ / ผล แบบ SLOPE/W)](screenshots/analysis-menu-Window.png)

**`screenshots/soil-menu-Analysis.png`** (640 × 600): เมนู Analysis (ขั้นพื้นผิวและชั้นดิน)

![เมนู Analysis (ขั้นพื้นผิวและชั้นดิน)](screenshots/soil-menu-Analysis.png)

**`screenshots/soil-menu-Edit.png`** (640 × 600): เมนู Edit (ขั้นพื้นผิวและชั้นดิน)

![เมนู Edit (ขั้นพื้นผิวและชั้นดิน)](screenshots/soil-menu-Edit.png)

**`screenshots/soil-menu-File.png`** (640 × 600): เมนู File (ขั้นพื้นผิวและชั้นดิน)

![เมนู File (ขั้นพื้นผิวและชั้นดิน)](screenshots/soil-menu-File.png)

**`screenshots/soil-menu-Help.png`** (640 × 600): เมนู Help (ขั้นพื้นผิวและชั้นดิน)

![เมนู Help (ขั้นพื้นผิวและชั้นดิน)](screenshots/soil-menu-Help.png)

**`screenshots/soil-menu-Soil.png`** (640 × 600): เมนู Soil (ขั้นพื้นผิวและชั้นดิน)

![เมนู Soil (ขั้นพื้นผิวและชั้นดิน)](screenshots/soil-menu-Soil.png)

**`screenshots/soil-menu-Structures.png`** (640 × 600): เมนู Structures (ขั้นพื้นผิวและชั้นดิน)

![เมนู Structures (ขั้นพื้นผิวและชั้นดิน)](screenshots/soil-menu-Structures.png)

**`screenshots/soil-menu-Tools.png`** (640 × 600): เมนู Tools (ขั้นพื้นผิวและชั้นดิน)

![เมนู Tools (ขั้นพื้นผิวและชั้นดิน)](screenshots/soil-menu-Tools.png)

**`screenshots/soil-menu-View.png`** (640 × 600): เมนู View (ขั้นพื้นผิวและชั้นดิน)

![เมนู View (ขั้นพื้นผิวและชั้นดิน)](screenshots/soil-menu-View.png)

**`screenshots/soil-menu-Water.png`** (640 × 600): เมนู Water (ขั้นพื้นผิวและชั้นดิน)

![เมนู Water (ขั้นพื้นผิวและชั้นดิน)](screenshots/soil-menu-Water.png)

### หน้าต่างตั้งค่าและไดอะล็อก

**`screenshots/dialog-define-analyses.png`** (820 × 721): หน้าต่าง: Define Analyses

![หน้าต่าง: Define Analyses](screenshots/dialog-define-analyses.png)

**`screenshots/dialog-ground-table.png`** (360 × 471): หน้าต่าง: จุดผิวดิน (Ground points)

![หน้าต่าง: จุดผิวดิน (Ground points)](screenshots/dialog-ground-table.png)

**`screenshots/dialog-keyin-materials.png`** (620 × 501): หน้าต่าง: KeyIn Materials

![หน้าต่าง: KeyIn Materials](screenshots/dialog-keyin-materials.png)

**`screenshots/dialog-load-table.png`** (820 × 411): หน้าต่าง: KeyIn Point / Surcharge Loads

![หน้าต่าง: KeyIn Point / Surcharge Loads](screenshots/dialog-load-table.png)

**`screenshots/dialog-materials.png`** (566 × 310): หน้าต่าง: Material sets

![หน้าต่าง: Material sets](screenshots/dialog-materials.png)

**`screenshots/dialog-messages.png`** (617 × 365): หน้าต่าง: ข้อความจากโปรแกรม

![หน้าต่าง: ข้อความจากโปรแกรม](screenshots/dialog-messages.png)

**`screenshots/dialog-parameter-distribution.png`** (1180 × 780): หน้าต่าง: การกระจายค่าพารามิเตอร์ชั้นดิน

![หน้าต่าง: การกระจายค่าพารามิเตอร์ชั้นดิน](screenshots/dialog-parameter-distribution.png)

**`screenshots/dialog-probability.png`** (960 × 731): หน้าต่าง: Probability / Sensitivity

![หน้าต่าง: Probability / Sensitivity](screenshots/dialog-probability.png)

**`screenshots/dialog-project-properties.png`** (310 × 530): หน้าต่าง: Project properties

![หน้าต่าง: Project properties](screenshots/dialog-project-properties.png)

**`screenshots/dialog-reinforcement-table.png`** (940 × 461): หน้าต่าง: KeyIn Reinforcement

![หน้าต่าง: KeyIn Reinforcement](screenshots/dialog-reinforcement-table.png)

**`screenshots/dialog-seismic-load.png`** (316 × 184): หน้าต่าง: KeyIn Seismic Load

![หน้าต่าง: KeyIn Seismic Load](screenshots/dialog-seismic-load.png)

**`screenshots/dialog-snapping-options.png`** (249 × 186): หน้าต่าง: Snapping options

![หน้าต่าง: Snapping options](screenshots/dialog-snapping-options.png)

**`screenshots/dialog-soil-layers.png`** (1180 × 561): หน้าต่าง: Modify soil layers

![หน้าต่าง: Modify soil layers](screenshots/dialog-soil-layers.png)

**`screenshots/dialog-solve-compare.png`** (920 × 631): หน้าต่าง: Compare cases

![หน้าต่าง: Compare cases](screenshots/dialog-solve-compare.png)

**`screenshots/dialog-water-table.png`** (284 × 319): หน้าต่าง: จุดของเส้นระดับน้ำ

![หน้าต่าง: จุดของเส้นระดับน้ำ](screenshots/dialog-water-table.png)

**`screenshots/window-report-preview.png`** (1180 × 780): ตัวอย่างรายงาน PDF (หน้าต่างแยก)

![ตัวอย่างรายงาน PDF (หน้าต่างแยก)](screenshots/window-report-preview.png)

