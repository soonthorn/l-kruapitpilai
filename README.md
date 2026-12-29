# ลิงก์ย่อครัวพิศพิไล

เว็บไซต์: https://l.kruapitpilai.com
โฮสต์บน Cloudflare Pages และเผยแพร่อัตโนมัติจากสาขา main

## รายชื่อการ Redirect

| ลิงก์ย่อ | ปลายทาง | หมายเหตุ |
|---|---|---|
| https://l.kruapitpilai.com/stpr | https://www.youtube.com/playlist?list=PLUv-zEfb4MHI | รวมวิธีใช้และสูตรจากน้ำปรุงส้มตำปลาร้า 350 มล. (YouTube Playlist) |

## เพิ่มหรือแก้ไขลิงก์

- เพิ่มโฟลเดอร์ชื่อท้ายลิงก์ และคัดลอก index.html จาก stpr ไปไว้ในโฟลเดอร์ใหม่
- เปลี่ยน URL ใน meta http-equiv="refresh" เป็นปลายทางที่ต้องการ
- อัปเดตตารางนี้และบันทึกขึ้นสาขา main
- รอ Cloudflare Pages เผยแพร่เสร็จ แล้วทดสอบลิงก์จริง
- เปลี่ยนปลายทางของ /stpr ได้โดยแก้ stpr/index.html โดยใช้ QR เดิมต่อได้

โครงสร้างและวิธีส่งต่อเหมือนระบบ link.kruapitpilai.com เดิม แต่แยกรายการลิงก์และโปรเจกต์ออกจากกัน
