# Assignment 14 Dec

## 1. เกิดอะไรขึ้น

เล่าเหตุการณ์สั้น ๆ พร้อมวันที่และแหล่งอ้างอิง

## 2. ผลกระทบ

ใครเดือดร้อน และเสียหายเท่าไร

## 3. Error, Defect และ Failure

แยกให้ออกว่าในเรื่องนี้อะไรคืออะไร

## 4. หลุดจากขั้นไหนของ V-Model

> หมายเหตุ: ณ วันที่ 16 ธ.ค. 2026 Meta ยังไม่เผยแพร่รายงาน root cause อย่างเป็นทางการ มีเพียงคำแถลงของ Andy Stone (VP ฝ่ายสื่อสาร) ว่า "a technical issue in an internal system disrupted some of our services ... This was not a cyber attack" [1][2] ดังนั้นการระบุขั้นด้านล่างเป็น **การวิเคราะห์ของกลุ่มจากข้อเท็จจริงที่มี** ไม่ใช่ข้อสรุปของ Meta

**ขั้นหลัก: High Level Design (System/Architecture Design)**
- ข้อเท็จจริง: ความผิดพลาดใน "ระบบภายใน" ระบบเดียว ทำให้ Instagram, Facebook, WhatsApp, Messenger, WhatsApp Business Platform, Ads Manager และ Muse AI ล่มพร้อมกันในหลายประเทศ [1][2][3]
- เหตุผล: แสดงว่าทุกแอปพึ่งพาระบบภายในร่วมกันตัวเดียว โดยสถาปัตยกรรมไม่ได้แยกส่วน (isolation) หรือจำกัดวงความเสียหาย (blast radius) ไว้ ความผิดพลาดจุดเดียวจึงลามไปทุกบริการ (single point of failure) ซึ่งเป็นเรื่องที่ต้องตัดสินใจตั้งแต่ขั้นออกแบบระบบ ไม่ใช่ขั้นเขียนโค้ด
- Meta เคยล่มทุกแอปพร้อมกันแบบเดียวกันเมื่อ 4 ต.ค. 2021 จากการเปลี่ยนค่าเครือข่ายครั้งเดียว [4] การเกิดซ้ำในรูปแบบเดิมสนับสนุนว่าปัญหาอยู่ที่ระดับสถาปัตยกรรม

**ขั้นรอง (อนุมาน): Low Level Design / Coding ของระบบภายในตัวนั้น**
- ตัว defect ที่ทำให้ระบบภายในพังจริง ๆ (เช่น ค่า config หรือโค้ดที่ผิด) น่าจะเกิดในขั้นนี้ แต่ Meta ยังไม่เปิดเผยรายละเอียด กลุ่มจึงระบุได้แค่ว่าเป็นไปได้ ยังยืนยันไม่ได้

**ทำไมไม่ใช่ Business Requirement**
- ความต้องการ "ให้บริการได้ตลอด 24 ชั่วโมงทั่วโลก" ถูกต้องและชัดเจนอยู่แล้ว ปัญหาคือวิธีออกแบบระบบให้ตอบความต้องการนั้น ไม่ใช่ตัวความต้องการ

### อ้างอิง
[1] Al Jazeera. (2026, December 14). *Instagram, Facebook, WhatsApp restored after a widespread outage hit users*. https://www.aljazeera.com/economy/2026/12/14/instagram-facebook-whatsapp-restored-after-a-widespread-outage-hit-users
[2] Yahoo Finance. (2026, December 14). *Facebook, Instagram and WhatsApp down: Meta confirms reason for huge outage that took its apps offline*. https://sg.finance.yahoo.com/news/facebook-instagram-whatsapp-down-meta-143802934.html
[3] Softwr. (2026). *Meta Outage Dec 2026: Instagram, WhatsApp, Facebook Down*. https://www.softwr.com/news/meta-global-outage-december-2026
[4] Janardhan, S. (2021, October 5). *More details about the October 4 outage*. Engineering at Meta. https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/


## 5. การทดสอบระดับใดควรจับได้

เลือกจากฝั่งขวาของ V-Model และอธิบายว่าควรทดสอบอย่างไร
