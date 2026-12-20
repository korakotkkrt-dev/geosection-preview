# GeoSection dev review pack — 21 Dec 2026 (for review of look and behaviour)

*English summary at the bottom. ภาษาไทยก่อน*

ชุดนี้ให้ตรวจ **หน้าตาและการทำงาน** ของหน้าจอใหม่ของ GeoSection (หน้า 1 "ผิว 3 มิติ" ในขั้น Geometry) ภาพทั้งหมดเป็นภาพจับจากหน้าต่างโปรแกรมจริง (ไม่ใช่ภาพออกแบบ) แต่ **ขับด้วยอีเวนต์ Tk ในโปรแกรม ไม่ใช่เมาส์และคีย์บอร์ดจริง** ที่เก็บนี้ไม่มีซอร์สโค้ด

## 1. หน้า 1 = หน้าวาด 3 มิติแบบ SketchUp

- โปรเจกต์ใหม่เปิดที่หน้า 1: มุมมอง 3 มิติใหญ่ (กริดแบบ SLOPE/W + แกน X แดง / Y เขียว / Z น้ำเงิน) และแปลนอยู่ด้านข้าง
- เครื่องมือวาด (ปุ่มลัดผูกกับรหัสปุ่ม จึงควรใช้ได้ภายใต้แป้นพิมพ์ไทย แต่ยังไม่ได้ทดสอบด้วยแป้นพิมพ์จริง): Line `L`, Point `D`, Rectangle `R`, Circle `C`, Polygon `G`, Arc 2 จุด `A`, Select `Space`, Move `M` (+Ctrl คัดลอก, `3x` อาเรย์), Rotate `Q`, Offset `F`, Push/Pull `P`, Erase `E`, Tape `T`
- พิมพ์ค่าได้เสมอ: พิมพ์ `x y z` เพื่อวางจุด, ตัวเลขเดียวเพื่อระยะ/มุม/ความสูง, ลูกศรขึ้น = ล็อกแกน Z (แบบ SketchUp)
- ลากเมาส์เปล่าใน 3 มิติ = หมุนภาพ, คลิก = วาดบนระนาบแนวนอนที่ระดับ Z ในช่อง Z

![blank 3D page](screenshots/page1_01_page1_blank_3d_grid.png)
![3D rectangle preview](screenshots/page1_02_3d_rectangle_preview.png)
![3D line with vertical lock](screenshots/page1_03_3d_line_with_vertical_lock.png)

## 2. ป๊อปอัพ Points (แบบ SLOPE/W) และแก้พิกัดจาก Explorer (แบบ PLAXIS 2D)

- Draw > Points... เปิดป๊อปอัพ: ช่อง X/Y/Z, เพิ่มจุด / แก้จุดที่เลือก / ลบ / วางจากตาราง Excel / คัดลอก, ตารางจุดทั้งหมดและมุมของเส้น, ดับเบิลคลิกช่องเพื่อแก้
- Model explorer แสดง Points / Lines และจุดมุมของแต่ละเส้น; Selection explorer แสดง x, y, z ของสิ่งที่เลือกและดับเบิลคลิกแก้ได้; ทุกทางแก้ผ่านจุดเดียวกัน (Ctrl+Z ย้อนครั้งละหนึ่งการแก้)
- Draw > Set Grid...: Spacing X/Y, Snap interval, แสดงกริด, Snap to grid (ใช้กับเครื่องมือวาดด้วย)

![points popup](screenshots/page1_04_points_popup.png)
![explorers](screenshots/page1_05_explorers_with_selected_point.png)

## 3. เครื่องมือแบบ SketchUp (ภาพเพิ่มเติม)

![rectangle](screenshots/tools_01_rectangle_preview.png)
![shapes](screenshots/tools_02_shapes_drawn.png)
![select](screenshots/tools_03_select_rectangle.png)
![push pull](screenshots/tools_04_pushpull_up_3m.png)
![move](screenshots/tools_05_move_preview.png)
![offset](screenshots/tools_06_offset_preview.png)
![tape](screenshots/tools_07_tape_measure.png)
![surface from drawing](screenshots/tools_08_surface_from_the_drawing.png)

## 4. ผิว Arc (หมุนโปรไฟล์รอบปลาย A หรือ B)

วาดโปรไฟล์ (section) ก่อน แล้วเลือก Arc: เลือกจุดหมุน A/B, กรอก **องศารวม** หรือ **ความยาวส่วนโค้งนอกรวม (m)** (อีกช่องเปลี่ยนตาม) หรือลากเมาส์ ผิวสมมาตรสองข้างของโปรไฟล์เสมอ ค่าที่กรอกคือผลรวมสองข้าง (ภาพแสดง "ข้างละ …") วัดที่รัศมีนอก = ความยาวโปรไฟล์
ตัวอย่างโปรไฟล์ Pattaya Site 1 (ผิวสมมติ ไม่ใช่การสำรวจ): พิมพ์ 11.5 m → 35.448° → ผิว 129.73 ตร.ม. (ค่าวิเคราะห์ 129.885)

![arc boxes](screenshots/arc_1_typed_arc_length_degrees_follow.png)
![arc surface](screenshots/arc_2_surface_made.png)

## 5. เทียบกับ SketchUp (ผิวชุดเดียวกัน)

ดู [COMPARISON_SketchUp_vs_GeoSection.md](COMPARISON_SketchUp_vs_GeoSection.md): SketchUp Follow Me 129.389 ตร.ม., GeoSection (Rotate-copy 12x + TIN) 129.840 ตร.ม. จุดที่ GeoSection ยังขาด: Follow Me, Arc แบบกำหนดจุดศูนย์กลาง/Pie, หน้า (Face)

![SketchUp reference](screenshots/su_followme_reference.png)
![GeoSection copies](screenshots/gs_rotate_copies.png)
![GeoSection surface](screenshots/gs_surface_from_copies.png)

## ขอให้ตรวจเรื่องอะไร

1. หน้าตา: การจัดวาง (Explorer ซ้าย / แถบเครื่องมือ / 3 มิติใหญ่ + แปลน / แผงเครื่องมือขวา) อ่านง่ายและใกล้ SketchUp / SLOPE/W / PLAXIS ที่ตั้งใจเลียนหรือไม่
2. ลำดับการทำงาน: วาดจุด/เส้น → สร้างผิว (TIN หรือ Arc) สื่อได้ชัดหรือไม่ (โปรแกรมตั้งใจไม่มีรายการขั้นตอนบนจอ)
3. จุดที่น่าสับสน เช่น ลากเมาส์ใน 3 มิติ = หมุนภาพ ขณะวาดใช้คลิก, ค่าที่กรอกใน Arc เป็นผลรวมสองข้าง
4. ภาษา: ข้อความไทยตัดบรรทัด/ล้นหรือไม่

## สถานะการทดสอบ (พูดตรงๆ)

- ชุดทดสอบอัตโนมัติ 613 เคสผ่านหมด (0 โมดูลไม่ผ่าน) แต่เป็นอีเวนต์ Tk ในโปรแกรม **ไม่ใช่เมาส์จริง** และยังไม่ได้ทดสอบกับแป้นพิมพ์ไทยด้วยเมาส์จริง
- การคลิกใน 3 มิติใช้ระนาบแนวนอนที่ระดับ Z ที่กรอก (ยังไม่จับบนหน้า/ผิวที่มีอยู่), ยังไม่มีกล่องเลือกใน 3 มิติ, ยังไม่มีหน้า 3 มิติจริง (Push/Pull ยกทั้งเส้นปิด), TIN เป็นกรอบนูนเท่านั้น
- Arc เลือกจุดหมุนได้แค่ปลาย A/B
- ผิวทั้งหมดเป็นผิวสมมติจากโปรไฟล์เดียว ไม่ใช่ผลสำรวจ; ผลออกแบบต้องผ่านการตรวจโดยวิศวกรก่อนใช้งานจริง

---

## English summary (for a reviewer)

Page 1 of the new GeoSection screen is now a SketchUp-style 3D drawing page: a big 3D view with a SLOPE/W-like grid and XYZ axes, the plan beside it, SketchUp tools (Line, Point, Rectangle, Circle, Polygon, 2-point Arc, Select, Move/copy/array, Rotate, Offset, Push/Pull, Erase, Tape) with typed values (`x y z`, lengths, angles) and an Up-arrow Z lock. A SLOPE/W-style Points pop-up lets you key in X/Y/Z, paste from Excel and edit cells; the Model/Selection explorers (PLAXIS 2D style) list points/lines and edit coordinates in place. Set Grid controls spacing and snapping. An Arc surface tool revolves a drawn profile about its end A or B; the opening can be typed as total degrees or total outer arc length (always symmetric).

Screenshots are real window captures, but driven by in-process Tk events, not a real mouse. No source code is in this repository. All surfaces are assumed (single drawn profile), not surveyed, and every design result must be checked by a qualified engineer.
