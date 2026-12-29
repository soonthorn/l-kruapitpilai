# ลิงก์ย่อครัวพิศพิไล

เว็บไซต์: https://l.kruapitpilai.com
โฮสต์บน Cloudflare Pages และเผยแพร่อัตโนมัติจากสาขา main

## รายชื่อการ Redirect

| ลิงก์ย่อ | ปลายทาง | หมายเหตุ |
|---|---|---|
| https://l.kruapitpilai.com/stpr | https://www.youtube.com/playlist?list=PLUv-zEfb4MHI | รวมวิธีใช้และสูตรจากน้ำปรุงส้มตำปลาร้า 350 มล. (YouTube Playlist) |

## เพิ่มหรือแก้ไขลิงก์

- ใช้ไฟล์ `_redirects` ที่ root ของ repo ตามรูปแบบ `/path https://example.com 302` เพื่อให้ Cloudflare Pages ส่งต่อโดยตรง ไม่ต้องโหลดหน้าคั่น
- ใช้ 302 เพื่อเปลี่ยนปลายทางในอนาคตได้ ไม่ติด redirect ถาวรในเบราว์เซอร์
- `/stpr`, `/stpr/` และ `/stpr/index.html` ต้องชี้ไปปลายทางเดียวกัน
- หากเปลี่ยนปลายทางของ `/stpr` ให้แก้ทั้ง `_redirects` และ URL สองตำแหน่งใน `stpr/index.html` (meta refresh และลิงก์สำรอง) ให้ตรงกัน หน้า HTML สำรองรองรับมือถือและไม่หน่วงเวลา
- อัปเดตตารางนี้และบันทึกขึ้นสาขา main รอ Cloudflare Pages เผยแพร่เสร็จ แล้วทดสอบลิงก์จริง
- ใช้ QR เดิมบนขวดต่อได้

โครงสร้างและวิธีส่งต่อเหมือนระบบ link.kruapitpilai.com เดิม แต่แยกรายการลิงก์และโปรเจกต์ออกจากกัน
