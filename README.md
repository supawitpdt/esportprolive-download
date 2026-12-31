# ดาวน์โหลด Esports Prolive

ไฟล์ติดตั้งสำหรับ Windows 10/11 (64 บิต)

| โปรแกรม | ใช้ทำอะไร | ดาวน์โหลด |
| --- | --- | --- |
| Esports Prolive | โปรแกรมหลัก ควบคุมดราฟ คะแนน และกราฟิกถ่ายทอดสด | [EsportsProlive-Setup.exe](https://github.com/supawitpdt/esportprolive-download/releases/latest/download/EsportsProlive-Setup.exe) |
| EP Studio | แผง RoV Control ใน OBS (กด F10) | [EP-Studio-OBS-Setup.exe](https://github.com/supawitpdt/esportprolive-download/releases/latest/download/EP-Studio-OBS-Setup.exe) |

## ติดตั้ง Esports Prolive

1. ดาวน์โหลดแล้วเปิด `EsportsProlive-Setup.exe`
2. เปิดโปรแกรมแล้วเข้าสู่ระบบด้วยบัญชีที่ได้รับจากผู้ดูแล
3. ครั้งต่อไปอัปเดตได้จากปุ่ม **อัปเดตโปรแกรม** ในโปรแกรม ไม่ต้องโหลดใหม่

## ติดตั้ง EP Studio

1. ติดตั้ง [OBS Studio](https://obsproject.com/download) 33.0.3 ขึ้นไป
2. ติดตั้ง [Node.js LTS](https://nodejs.org/en/download) โดยใช้โฟลเดอร์ที่ตัวติดตั้งแนะนำ
3. ปิด OBS แล้วเปิด `EP-Studio-OBS-Setup.exe`
4. เปิด OBS ไปที่ **Tools > WebSocket Server Settings** แล้วเปิด **Enable WebSocket server** พอร์ต 4455
5. เปิดโปรแกรม Esports Prolive ค้างไว้ ปิดแล้วเปิด OBS ใหม่ จากนั้นกด **F10**

ฟังก์ชันรีเพลย์และ Stinger บางส่วนใน EP Studio ต้องใช้โปรแกรม EP Instant Replay ซึ่งไม่ได้รวมอยู่ในนี้

## ถ้า Windows เตือนตอนเปิดไฟล์

ไฟล์ติดตั้งยังไม่ได้เซ็นใบรับรองผู้เผยแพร่ Windows จึงอาจขึ้นคำเตือน ให้ดาวน์โหลดจากหน้านี้เท่านั้น และเทียบค่า SHA-256 กับไฟล์ `SHA256SUMS.txt` ในหน้า [Releases](https://github.com/supawitpdt/esportprolive-download/releases/latest) ได้
