# แผนที่วิทยาลัยสารพัดช่างสระบุรี (ต้นแบบ)

- `index.html` คือหน้าแผนที่หลัก เปิดในเบราว์เซอร์ได้เลย หรืออัปขึ้น GitHub Pages เพื่อใช้ GPS จริง (ต้องเป็น HTTPS)
- `concept/campus-warp-demo.html` คือเดโม่แนวคิดแรก ใช้แผนที่สมมติ

## แก้ข้อมูลอาคาร
เปิด `index.html` แล้วหา `const BUILDINGS=[` ด้านบนของสคริปต์
- `name` ชื่ออาคาร
- `units` รายชื่อหน่วยงาน/แผนก เช่น `['งานทะเบียน','แผนกช่างยนต์']` (ค้นหาได้ทันที)
- `px` ขอบอาคาร เป็นพิกัดพิกเซลบนภาพ Google Maps (zoom 19.5, 0.2044 ม./px)
- `rs.floors` ห้องของแต่ละชั้น (ตอนนี้มีเฉพาะอาคาร 7 และ 11 และเป็นข้อมูลตัวอย่าง)
- `RED_ROOF` หมายเลขอาคารที่หลังคาเป็นสีแดง

## ลิงก์ QR ประจำอาคาร
ต่อท้ายที่อยู่เว็บด้วย `#b<หมายเลข>` เช่น `https://<user>.github.io/saraburi-campus-map/#b11`

## เวอร์ชัน 3 มิติ (12 พ.ย. 2569)
`index.html` เป็นแบบจำลอง 3 มิติแล้ว (เวอร์ชัน 2 มิติเดิมอยู่ในประวัติ git)
- `BUILDINGS`: `name` ชื่อจริง (เว้น '' ถ้ายังไม่ทราบ), `hint` ชื่อชั่วคราว, `sty` หน้าตาอาคาร (red/blue/new/pink/hall/brick/shed), `nF` จำนวนชั้น, `units` หน่วยงาน, `rs.floors` ห้องแต่ละชั้น
- `POIS`: จุดสำคัญที่ไม่ใช่อาคาร (ประตู ลานโดม เสาธง ฯลฯ)
- โฟลเดอร์ `photo/` เป็นรูปอ้างอิง มีป้ายทะเบียนรถและบุคคลติดอยู่ ไม่ควร push ขึ้น repo สาธารณะ

## เวอร์ชัน
| เวอร์ชัน | git tag | เปิดดู | รายละเอียด |
|---|---|---|---|
| v1 | `v1.0` | `versions/v1-2d/` | แผนที่ 2 มิติแบบแรก |
| v2 | `v2.0` | `versions/v2-3d/` | แผนที่ 3 มิติแบบเรียบ สร้างด้วยโค้ดในหน้าเว็บ + ห้อง SRB Grand Hall |
| v3 | `v3.0` `v3.1` | `versions/v3-blender/` | ใช้โมเดลละเอียดจาก Blender เป็นค่าเริ่มต้น (ปุ่มมุมซ้ายล่างสลับเป็นโหมดเรียบได้) ผังตึกตามแปลน ถนนขึ้นทางหลวง 362 · 7-Eleven · ลานโต๊ะจีน 40 โต๊ะ + เวที 8 ม. |
| v3.2 | `v3.2` | `index.html` | เมนูสถานที่ไฮไลต์ 4 แห่ง วาร์ปเข้าไปดูข้างใน (Grand Hall · ลานกิจกรรมอาคาร 3 · สนามในโดม · ลานโต๊ะจีน) · ภาพดาวเทียมรอบวิทยาลัย · ต้นไม้ · รถ · ช่องจอดและถนนตามจริง · ลานโต๊ะจีนย้ายตามภาพ Google Earth · หน้าเครดิต `credits.html` · ใช้โมเดล Blender อย่างเดียว (เอาปุ่มสลับโหมดออก) |
| v3.3 | `v3.3` | `versions/v3.3-before-events/` | เป็นมิตรกับมือถือ: บีบโมเดล (วิทยาลัย 10.4 → 3.2 MB) · หน้าโหลดพร้อมเปอร์เซ็นต์ · ชิปวาร์ปเข้าห้อง 3 มิติในการ์ดล่าง · มือถือใช้แผงล่างแบบ Google Maps (ค้นหาอยู่ในแผง ลากย่อ/ขยายได้) |
| v3.4 | `v3.4` | `index.html` | จัดฉากงาน 3 ที่: ลานกิจกรรมอาคาร 3 = พิธีวันครู (เก้าอี้ไม้ขาว เวที โต๊ะหมู่ ดอกไม้) · ลานโต๊ะจีน = Teacher's Night Out (โต๊ะจีน 48 ตัว บุฟเฟต์ ฟลอร์ LED ซุ้มลูกโป่ง) · โดม = งานกีฬา (เวที อัฒจันทร์ เสาธง) · ของที่ซ้ำกันวาดแบบ instancing (`models/chair` `banquet` `flowers`) · บันไดอาคาร 3 ฝั่งโดมย้ายไปชิดมุม · ปุ่มเครดิตโชว์ในมือถือ |

- โมเดลละเอียดสร้างจาก `nongc-ui/workspace/srbpoly3d/build_campus.py` (Blender) แล้ว export เป็น glb ก่อนขึ้นเว็บบีบด้วย `srbpoly3d/tools_node/compress.sh` (WebP + meshopt) เป็น `models/srbpoly_campus.glb`
- ห้อง Grand Hall: `models/grandhall.glb` จาก `srbpoly3d/grandhall/build_grandhall.py`
- โมเดล Blender ใช้แค่ภาพภายนอก การแตะเลือกอาคาร ป้ายชื่อ การนำทาง และภาพตัดชั้น/ห้อง ยังใช้โมเดลแบบเรียบที่ซ่อนอยู่ด้านล่าง (และเป็นตัวสำรองถ้าโหลดโมเดลไม่ได้)
- `rooms.html` หน้าหมุนดู 4 สถานที่แบบแยก · `credits.html` ผู้จัดทำ อาจารย์ที่ปรึกษา และเครดิตทั้งหมด


## เครดิตโมเดลจากภายนอก
- **Toyota GR Supra** โดย [thelightning](https://sketchfab.com/3d-models/toyota-gr-supra-9231f2d5e71a43dd87603dc0b339d99d) (Sketchfab) · สัญญาอนุญาต [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · ดัดแปลง: ตัดภายในรถออก ลดจำนวนโพลีกอน เปลี่ยนเป็นสีเรียบ แล้วรวมเข้ากับ `models/srbpoly_campus.glb` (จอดที่ลานจอดหน้าอาคาร 3 และหน้าโรงช่างยนต์)
- **BMW M3 Coupe (E30) 1986** โดย [Lexyc16](https://sketchfab.com/3d-models/bmw-m3-coupe-e30-1986-8fa21fe97a6042a2a09e0b09fd546b91) (Sketchfab) · สัญญาอนุญาต [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (ห้ามใช้เชิงพาณิชย์) · ดัดแปลง: ตัดภายในรถออก ลดจำนวนโพลีกอน เปลี่ยนเป็นสีเรียบ แล้วรวมเข้ากับ `models/srbpoly_campus.glb` (จอดหน้าประตูม้วนโรงช่างยนต์ B04)
- **ภาพพื้นนอกรั้ว** © Google (Google Earth) · ใช้ประกอบโปรเจกต์ในรายวิชาเท่านั้น จะลบออกหลังส่งงาน · ตั้งค่า `GE_GROUND = False` ใน build_campus.py เพื่อกลับไปใช้พื้นเรียบ
- **Trees Low Poly** โดย [Igor_K.](https://sketchfab.com/3d-models/trees-low-poly-1d2dcca2ccb1496c85b7cc5789a2a261) (Sketchfab) · สัญญาอนุญาต [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · ใช้ 2 แบบ วางตามพุ่มไม้ที่หาได้จากภาพดาวเทียม (`models/trees.glb` + `models/trees.json`)
- **Banquet Table with Catering** โดย [Jeremy E. Grayson](https://sketchfab.com/3d-models/banquet-table-with-catering-f2db713444124d288d1d747ac5c05598) (Sketchfab) · สัญญาอนุญาต [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · ดัดแปลง: แยกเป็นโต๊ะจีนกับโต๊ะบุฟเฟต์ ลดโพลีกอน ปรับขนาด (`models/banquet.glb` + `models/banquet.json`)
- **Flowers pack 4** (Sketchfab) · ยังไม่ได้ยืนยันผู้สร้างและสัญญาอนุญาต · ใช้ 8 แบบ (`models/flowers.glb` + `models/flowers.json`)
- **เก้าอี้ไม้ขาว PBHA** (Sketchfab) · ยังไม่ได้ยืนยันผู้สร้างและสัญญาอนุญาต · ลดโพลีกอน (`models/chair.glb` + `models/chairs.json`)
