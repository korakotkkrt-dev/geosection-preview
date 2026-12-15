# GeoSection: โครงสร้างหน้าจอ (UI_STRUCTURE)

อธิบายว่าโปรแกรมแบ่งหน้าจอ เมนู แถบเครื่องมือ และหน้าต่างอย่างไร ณ รุ่นทดลอง `7.0-preview-2026-12-16` ภาพทุกภาพมาจากโปรแกรมที่เปิดใช้งานจริง (ดู [README.md](README.md)) กฎสี ฟอนต์ ขนาด อยู่ใน [UI_DESIGN_SYSTEM.md](UI_DESIGN_SYSTEM.md)

ข้อมูลในภาพเป็นโครงการตัวอย่างที่สมมติขึ้นเอง ไม่ใช่ข้อมูลโครงการจริง

## 1. โครงหน้าต่างหลัก (เหมือนกันทุกหน้าจอ)

```
┌ เมนูหลัก (native Windows)  File  Edit  View ...                                     ┐ ~20 px
├ แถบปุ่มเครื่องมือด้านบน (ปุ่มไอคอน 32 px)                                             ┤ ~38 px
├ ลูกศรขั้นตอน (4 ลูกศร)                                                               ┤ 34 px
├──────────────┬──┬──────────────────────────────────────────────────────────────────┤
│ แผงซ้าย      │ r│ แถบคำใบ้ (สีฟ้าอ่อน)                                              │
│ (Explorer /  │ a│ พื้นที่ทำงาน (แท็บมุมมอง + ภาพวาด)  │ คอลัมน์ขวา (เฉพาะขั้นแรก)     │
│  Solve Mgr)  │ i│                                     │                              │
│ 230 / 336 px │ l│                                     │                              │
│              │38│ แถวสถานะ/พิกัด/สวิตช์ snap                                        │
└──────────────┴──┴──────────────────────────────────────────────────────────────────┘
```

ไม่มี status bar แบบแถบเดี่ยวทั้งความกว้างของหน้าต่าง: ข้อความสถานะแสดงที่แถบคำใบ้ด้านบนพื้นที่ทำงาน ส่วนแถวล่างของพื้นที่ทำงานเป็นช่องพิกัดกับสวิตช์ snap

### ลูกศรขั้นตอน (4 ลูกศร กดข้ามได้ ไม่มีลำดับบังคับ)

| ลูกศร | สี | โหมดภาพที่ใช้ |
|---|---|---|
| พื้นผิวและชั้นดิน (`model`) | น้ำเงิน | **หน้าจอหลัก 1: soil** |
| น้ำ (`water`) | เขียว | ใช้หน้าจอเดียวกับวิเคราะห์ (หน้าจอหลัก 2) แต่แถบเครื่องมือซ้ายเป็นของน้ำ |
| โครงสร้างและวิเคราะห์ (`analysis`) | เขียว | **หน้าจอหลัก 2: analysis** |
| ผลและรายงาน (`results`) | เขียว | **หน้าจอหลัก 3: results** |

มีหน้าจอเสริมที่ไม่อยู่ในลูกศร: **โหมดร่างรูปดิน (structures / sketch)** เปิดจากไอคอนล่างสุดของแถบซ้ายในขั้นแรก ใช้ร่างประกอบแบบ ไม่เข้าการคำนวณ ภาพ: `screenshots/sketch-mode.png`

## 2. หน้าจอหลัก 3 หน้า

### 2.1 หน้าจอหลัก 1: พื้นผิวและชั้นดิน (`01-main-screen.png`)

| ส่วน | เนื้อหา |
|---|---|
| เมนูหลัก (9 เมนู) | File, Edit, View, Soil, Structures, Water, Analysis, Tools, Help |
| แผงซ้าย | **Selection explorer** (วัตถุที่เลือก) บน และ **Model explorer** (ต้นไม้: Soil > Ground surface / Boreholes / Soil layers, Water > Piezometric line, Structures > Dowel piles / Reinforcement / Loads, Analyses, Dimensions, Sketch geometry) ปุ่มตาเปิด/ปิดการแสดงผลของแต่ละกลุ่ม กว้าง 230 px |
| แถบเครื่องมือซ้าย (rail) | select · วาดผิวดิน (ground) · ลากแนว Profile · สร้างผิว 3 มิติ (กลุ่ม Pull / Arc) · สร้างหลุมเจาะ · ย้ายหลุม · Dimension (กลุ่ม ระยะราบ / ดิ่ง / ตามแนว / อัตโนมัติ) · ร่างรูปดิน |
| พื้นที่ทำงานหลัก (การ์ดซ้าย 62 %) | แท็บมุมมอง หน้าตัด / 3D / แปลน (สลับได้), ชื่อมุมมอง ("หน้าตัด · วาดเอง 30 m"); แถวเครื่องมือผิวดิน (Profile, ตารางจุดผิวดิน, คืนค่าจาก DSM, Point cloud / CSV); แถวหลุมเจาะ (เลือกหลุม, วางบนผิวดิน, "วางแล้ว 3 จาก 3 หลุม", คำอธิบายสีเส้นผิวดิน); ภาพหน้าตัดพร้อมไม้บรรทัด ตาราง และเส้นขอบโมเดล |
| คอลัมน์ขวา | การ์ดมุมมองที่สอง (ค่าตั้งต้น = 3D) พร้อมแท็บ หน้าตัด / 3D / แปลน และช่องเลือก "mesh จริง" และ "ตัดดู" กับปุ่ม "มองตรงหน้าตัด"; ใต้ลงมาคือ **แผงเครื่องมือ (Tools)** แบ่ง 5 หมวดพับได้ (ดู §3) |
| แถวล่าง | Coordinates ( x , y ) m · ช่อง "พิมพ์ x y:" · สวิตช์ Rulers, Origin, Crosshair, Snap to object, Snap to grid, Grid · ปุ่ม Snapping... |

### 2.2 หน้าจอหลัก 2: โครงสร้างและวิเคราะห์ (`02-main-screen.png`)

หน้าจอแบบ SLOPE/W (Definition view) ใช้ร่วมกับขั้น "น้ำ"

| ส่วน | เนื้อหา |
|---|---|
| เมนูหลัก (7 เมนู) | File, Edit, View, Define, Draw, Window, Help (ชุดเมนูเปลี่ยนจาก 9 เมนูของหน้าจอ 1) |
| แผงซ้าย (336 px) | **Analysis Explorer** (แถว Define Analyses / Clone / Materials และต้นไม้ โครงการ > Profile > Case) และ **Solve Manager** (Start, Stop, Compare, ปุ่มรีเฟรช, ตารางชื่อการวิเคราะห์ + สถานะ เช่น "Not Solved") |
| แถบเครื่องมือซ้าย (rail) | select · Define Analyses · KeyIn Materials · Structures (กลุ่ม: เสาเข็ม / สมอยึด / ตะปูดิน / แผ่นเสริมแรง / ตาราง) · Loads (กลุ่ม: แรงจุด / น้ำหนักบรรทุก / ตาราง / แผ่นดินไหว) · Slip Surface (กลุ่ม: Grid / Radius / Entry / Exit / Block ซ้าย-ขวา / Fully Specified / กรอบอัตโนมัติ) · Limits |
| พื้นที่ทำงาน | ภาพหน้าตัดแบบ SLOPE/W: กริดศูนย์กลางวงเลื่อนเอียงได้ เส้น piezometric ภาระ (S1 γ=20) ตะปูดิน (N1) แกน Distance (m) / Elevation (m) ข้อความทิศการเคลื่อนที่ (Direction of movement) |
| แถบเครื่องมือขวา | สวิตช์มุมมอง (View Preferences) 17 ปุ่ม: สีวัสดุ, จุด, เส้นผิวดิน, หลุมเจาะ, เส้นน้ำ, กริดหน้ากระดาษ, แกน, กริดและรัศมีวงเลื่อน, ระบายสีมวลเลื่อน, ชิ้น, ค่า F.S. วงวิกฤต, เส้นชั้น F.S., ระบายสี F.S., ค่า F.S. ทุกศูนย์กลาง, ค่าความปลอดภัย, ทุกวงเลื่อน, Legend |
| แถวล่าง | ช่องพิมพ์, ปุ่ม Snap, ตัวเลข, ปุ่มซูม และมาตราส่วน (เช่น 1:155) |

### 2.3 หน้าจอหลัก 3: ผลและรายงาน (`03-main-screen.png`)

โครงเดียวกับหน้าจอ 2 (เมนู 7 เมนู ชุดเดียวกัน) ต่างที่แผงซ้ายและแถบเครื่องมือ

| ส่วน | เนื้อหา |
|---|---|
| แผงซ้าย | Analysis Explorer, Solve Manager (สถานะ "Solved ..." และรายการข้อความเตือน) และแผง **Slip Surfaces**: ตัวกรอง "All slip surfaces", ช่อง Select Slip #, ช่อง "Auto select critical", ตาราง Slip # / F of S / X Center / Y Center / Radius / Details และบรรทัดสรุป F.S. วิกฤตของแต่ละวิธี (Morgenstern-Price, Spencer, Bishop, Janbu ฯลฯ) |
| แถบเครื่องมือซ้าย | Select Slip Surface · View Slice Information · Draw Slip Surface Color Map · Draw Graph · ตารางชิ้น (slices) · บันทึกตารางชิ้นเป็น CSV |
| พื้นที่ทำงาน | ภาพหน้าตัดพร้อมมวลเลื่อนวิกฤต (ลายขวาง) แผนที่เส้นชั้น F.S. บนกริด ป้ายค่า F.S. ต่ำสุด และกล่อง Legend "Factor of Safety" 11 ช่วงสี |
| หมายเหตุ | ผลคำนวณไม่ถูกเก็บในไฟล์ `.geos` ต้องกด Start (F9) ใหม่ทุกครั้งที่เปิดโครงการ ก่อนคำนวณภาพนี้จะขึ้นข้อความ "ยังไม่ได้คำนวณ: กด Start ใน Solve Manager (F9)" |

## 3. แผงเครื่องมือ (Tools) ด้านขวา ของหน้าจอ 1

หัวแผง "เครื่องมือ (Tools)" + ปุ่ม "ซ่อน ▼" (ซ่อนแล้วเหลือแถบเล็กให้เปิดกลับ) แต่ละหมวดคลิกหัวเพื่อพับ/ขยาย (▼/▶) ปุ่มเรียง 2 คอลัมน์ ไอคอน 32 px + ป้ายข้อความ ปุ่มที่เป็นเครื่องมือวาดจะติดสีเมื่อใช้งาน (เหมือนแถบซ้าย)

| หมวด (ค่าตั้งต้น) | รายการ |
|---|---|
| ผิว 3 มิติ (เปิด) | นำเข้า WebODM · Profile ใหม่ (วาดเอง) · Pull (ดึง) · Arc (หมุน) |
| Profile และผิวดิน (เปิด) | ลากแนว Profile · วาดผิวดิน · ตารางจุดผิวดิน · คืนค่าจาก DSM · Point cloud / CSV |
| หลุมเจาะ (พับ) | สร้างหลุมเจาะ · วางหลุมบนผิวดิน · ย้ายหลุม |
| ระยะ (Dimension) (พับ) | ระยะราบ · ระยะดิ่ง · ระยะตามแนว · ราบ/ดิ่ง อัตโนมัติ · มุม · ความลาดชัน · ลบเส้นระยะ |
| วัด (Measurement) (เปิด) | แถวไอคอนเครื่องมือวัดแบบ WebODM (มุม จุด ระยะ ความสูง วงกลม ทิศ พื้นที่ ปริมาตร Profile หมุดข้อความ ลบการวัดทั้งหมด) · ช่อง "ป้ายค่า" / "แสดงผลการวัด" · พื้นที่แสดงผล |

ภาพ: `screenshots/soil-tool-panel-expanded.png` (ทุกหมวดเปิด) และ `screenshots/soil-arc-tool-active.png` (เครื่องมือ Arc ใช้งานอยู่)

## 4. เมนู

เมนูเป็น native ของ Windows ภาพเมนูถ่ายจากหน้าจอจริงแล้วตัดเฉพาะมุมบนซ้าย

| ภาพ | เนื้อหาหลัก |
|---|---|
| `screenshots/soil-menu-File.png` | New, Open, Save, Save as, Project properties, ส่งออก SLOPE/W, รายงาน PDF (ดูตัวอย่างก่อนบันทึก / บันทึก), รายงาน Excel, Exit |
| `screenshots/soil-menu-Edit.png` | Undo, Redo, Select all, Delete selection |
| `screenshots/soil-menu-View.png` | Zoom extents / in / out, Pan, Selection explorer, Model explorer, Rulers, Origin, Crosshair, Snap to object / grid, Grid, แสดงที่ซ่อนไว้ทั้งหมด, เมนูย่อยหน้าจอใหญ่ (หน้าตัด / 3D / แปลน) |
| `screenshots/soil-menu-Soil.png` | Select, Move borehole, Ground surface, Pull, Arc, Profile ใหม่ (วาดเอง), สร้างหลุมใหม่, วางหลุมบนผิวดิน, Modify soil layers, ดึงหลุมจาก .geos / KPT จาก Excel, การกระจายค่าพารามิเตอร์ |
| `screenshots/soil-menu-Structures.png` | Dowel / anchor / nail / geosynthetic, Loads (เมนูย่อย), Show materials, KeyIn Materials, Geometry (ร่างรูปประกอบแบบ) |
| `screenshots/soil-menu-Water.png` | Create water line, KeyIn Pore-Water Pressure, Piezometric line จากหลุม, เส้นน้ำตลิ่ง (HWL/NWL/LWL), ลบเส้นน้ำ |
| `screenshots/soil-menu-Analysis.png` | Definition, Define Analyses, Solve / Start (F9), Results, Compare cases, Probability / Sensitivity (Monte Carlo), หน้าต่างวิเคราะห์เดิม, ส่งออก SLOPE/W |
| `screenshots/soil-menu-Tools.png` | Snapping options, ลบเส้นบอกระยะทั้งหมด |
| `screenshots/soil-menu-Help.png` | ข้อความจากโปรแกรม, About |
| `screenshots/analysis-menu-Define.png` | Analyses, Materials, Material distribution, Pore Water Pressure, River bank water line, Slip Surface (เมนูย่อย), Loads, Seismic, Reinforcement |
| `screenshots/analysis-menu-Draw.png` | Pore-Water Pressure, Slip Surface (เมนูย่อย), Loads, Reinforcement, Select Slip Surface, Color Map, Contours, Graph |
| `screenshots/analysis-menu-Window.png` | สลับขั้นตอน (พื้นผิวและชั้นดิน / น้ำ / ร่าง / Definition / Results), Solve Manager Start, Slip Surfaces, Compare cases, Probability, หน้าต่างเดิม |
| `screenshots/analysis-menu-File.png`, `-Edit`, `-View`, `-Help` | เมนู File / Edit / View / Help ของโหมด SLOPE/W |

## 5. หน้าต่างย่อยและไดอะล็อก

| ภาพ | หน้าต่าง | เปิดจาก |
|---|---|---|
| `dialog-project-properties.png` | Project properties: ชื่อ, ขอบเขตโมเดล, หน่วย, ข้อมูลสำหรับรายงาน | File > Project properties |
| `dialog-snapping-options.png` | Snapping: snap to object / grid, ระยะ | Tools > Snapping options |
| `dialog-materials.png` | Material sets (ตารางวัสดุจากหลุมเจาะ) | Structures > Show materials |
| `dialog-soil-layers.png` | Modify soil layers: คอลัมน์หลุม, ค่าที่อ่านได้ (KPT/SPT), ชั้นดิน | Soil > Modify soil layers |
| `dialog-parameter-distribution.png` | การกระจายค่าพารามิเตอร์ชั้นดิน (ฮิสโตแกรม + ตาราง) ภาพนี้เป็นรุ่นทดลองเดิม ตอนนี้มีตัวเลือกเส้นโค้ง Normal และช่อง "SD เอง" ดู README หัวข้อ "การแก้ไขหลังถ่ายภาพชุดแรก" | Soil > การกระจายค่าพารามิเตอร์ |
| `dialog-ground-table.png` | จุดผิวดิน (วางตารางจาก Excel ได้) | ปุ่ม "ตารางจุดผิวดิน" |
| `dialog-water-table.png` | จุดของเส้นระดับน้ำ | Water > KeyIn Pore-Water Pressure |
| `dialog-define-analyses.png` | Define Analyses (แท็บ Settings / Slip Surface / Advanced) | Define > Analyses |
| `dialog-keyin-materials.png` | KeyIn Materials (Mohr-Coulomb) | Define > Materials |
| `dialog-reinforcement-table.png` | KeyIn Reinforcement | Define > Reinforcement |
| `dialog-load-table.png` | KeyIn Point Loads / Surcharge Loads | Define > Point Loads / Surcharge |
| `dialog-seismic-load.png` | KeyIn Seismic Load | Define > Seismic Load |
| `dialog-solve-compare.png` | Compare cases (เทียบ F.S. ทุกการวิเคราะห์) | Window > Compare cases |
| `dialog-probability.png` | Probability / Sensitivity (Monte Carlo) | Window > Probability |
| `dialog-messages.png` | ข้อความจากโปรแกรม | Help |
| `window-report-preview.png` | ตัวอย่างรายงาน PDF: ต้นไม้หัวข้อ (ติ๊กใส่/เอาออก), หน้าที่ 1/22, ปุ่มบันทึก PDF | File > รายงาน PDF (ดูตัวอย่างก่อนบันทึก) |

หน้าต่างทั้งหมดเป็น Toplevel ของ Tk ใช้ธีมเดียวกับหน้าต่างหลัก (พื้น `#F5F6F8`) ขนาดตามเนื้อหา ปุ่มปิดอยู่มุมขวาบนตามปกติของ Windows

ไม่ได้ถ่ายหน้าต่างที่เป็นกล่องข้อความ native ของ Windows (`messagebox` เช่น About) เพราะจับภาพจากโปรแกรมโดยตรงไม่ได้ และไม่ได้ถ่ายไดอะล็อกถามค่าของเครื่องมือเสริมกำลัง/แรงจุดแต่ละตัว

## 6. มุมมองและแท็บอื่นของขั้นพื้นผิวและชั้นดิน

| ภาพ | มุมมอง |
|---|---|
| `screenshots/soil-3d-view.png` | การ์ดหลักสลับเป็นแท็บ 3D |
| `screenshots/soil-plan-view.png` | การ์ดหลักสลับเป็นแท็บแปลน (ตัวอย่างนี้ไม่มีโมเดลโดรน จึงเห็นเฉพาะแนว Profile A–B) |
| `screenshots/water-step.png` | ขั้นน้ำ: แถบซ้ายเป็นเครื่องมือน้ำ |
| `screenshots/analysis-grid-tool-active.png` | เครื่องมือ Draw Slip Surface Grid กำลังใช้งาน |
| `screenshots/results-slice-information-tool.png` | เครื่องมือ View Slice Information |
| `screenshots/sketch-mode.png` | โหมดร่างรูปดิน (เมนูกลับเป็น 9 เมนู แถบซ้ายเป็นเครื่องมือวาดรูป) |

## 7. การนำทางและการโต้ตอบ (จากโค้ด)

- เปลี่ยนขั้นตอน: กดลูกศร หรือเมนู Window / Analysis; เครื่องมือของขั้นอื่นจะสลับขั้นให้เอง
- แป้นลัด: Ctrl+N / O / S, Ctrl+Z / Y, F9 = Solve, Esc = กลับไปเครื่องมือ Select, Del = ลบที่เลือก (ผูกกับรหัสปุ่ม keycode ไม่ใช่ตัวอักษร เพื่อให้ทำงานเมื่อใช้แป้นไทย)
- เครื่องมือวาดทุกตัวมีคำใบ้ภาษาไทยที่แถบสีฟ้าอ่อน; พิมพ์ค่าพิกัดหรือขนาดแล้วกด Enter ได้ผ่านช่อง "พิมพ์ x y"
- ไม่มีรายการขั้นตอนหรือตัวนับความคืบหน้าบนหน้าจอ (ตั้งใจ: ลำดับการทำงานอยู่ในคู่มือ PDF)
- ผลลัพธ์การคำนวณทำงานเบื้องหลัง (thread) แสดงสถานะที่ Solve Manager
