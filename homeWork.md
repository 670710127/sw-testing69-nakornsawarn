# Assignment 14 Dec

## 1. เกิดอะไรขึ้น

วันที่ 14 ธันวาคม 2026 ผู้ใช้ Facebook, Instagram และ WhatsApp ในหลายประเทศเจอปัญหาขณะใช้แอป บางคนโพสต์ไม่ได้ บางคนเปิดฟีดไม่ขึ้น หรือส่งข้อความไม่ออก หลังจากแก้ไขแล้ว Meta บอกว่าเกิดปัญหาทางเทคนิคในระบบภายใน แต่ไม่ได้บอกว่าระบบส่วนไหนขัดข้องหรือเกิดจากอะไร

### ลำดับเหตุการณ์

- **03:45 UTC:** Zernio ซึ่งเป็นบริการตั้งเวลาโพสต์ เริ่มบันทึกว่าการลงโพสต์บนแพลตฟอร์มของ Meta มีปัญหา
- **ประมาณ 04:00 UTC (11:00 น. เวลาไทย):** มีรายงานว่าผู้ใช้ในไทยพบปัญหา เช่น โพสต์หรือส่งข้อความไม่ได้
- **06:45 UTC:** Zernio แจ้งว่าการเผยแพร่โพสต์ผ่านบริการของตนกลับมาเป็นปกติ และโพสต์ที่ลงไม่สำเร็จก่อนหน้านั้นสามารถลองส่งใหม่ได้

**หมายเหตุเรื่องเวลา:** รายงานนี้ใช้ UTC เป็นหลัก ช่วง 03:45–06:45 UTC เป็นช่วงที่ Zernio บันทึกผลกระทบต่อบริการของตน จึงไม่สามารถใช้สรุปว่าแอปของ Meta ทุกแอปล่มทั่วโลกนาน 3 ชั่วโมง

### แหล่งอ้างอิง

1. Reuters (14 ธันวาคม 2026). [Meta’s Instagram, Facebook, WhatsApp recover after outage hits thousands of users](https://www.reuters.com/technology/metas-instagram-facebook-whatsapp-down-thousands-us-users-downdetector-shows-2026-12-14/).
2. Zernio (14 ธันวาคม 2026). [Facebook, Instagram, Threads and WhatsApp: failed posts during a Meta outage](https://www.zernio-status.com/incident/1155002?mp=true).
3. ชญานิน ฟ้าประกาย, CloudPang (15 ธันวาคม 2026). [ระบบ Meta ล่มทั่วโลก เฟซบุ๊ก ไอจี วอตส์แอป ใช้งานไม่ได้ 14 ธ.ค. 2569](https://readthecloud.co/%E0%B8%A3%E0%B8%B0%E0%B8%9A%E0%B8%9A-meta/).
4. Meta. [ประวัติสถานะ WhatsApp Business Platform](https://metastatus.com/whatsapp-business-apI/history). ใช้ตรวจสอบสถานะเหตุขัดข้องของ WhatsApp Business ในวันดังกล่าว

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

Meta ยังไม่ได้เปิดเผยสาเหตุทางเทคนิคที่แท้จริง จากการวิเคราะห์ของ CodeVizag พบว่า DNS และเส้นทางเครือข่ายของ Meta ยังทำงานได้ แม้ผู้ใช้จะประสบปัญหาในการใช้งานบริการ จึงมีการสันนิษฐานความเป็นไปได้ว่าปัญหาอาจอยู่ในระบบภายในหรือ Backend ที่บริการต่าง ๆ ใช้งานร่วมกัน
ควรใช้การทดสอบ 2 ระดับ

- **Integration Testing:** ทดสอบการทำงานร่วมกันระหว่าง service ต่าง ๆ โดยจำลองกรณีที่ Backend หรือระบบที่ใช้ร่วมกันขัดข้อง เพื่อตรวจสอบว่าความผิดพลาดส่งผลกระทบต่อบริการอื่นหรือไม่
- **System Testing:** ทดสอบระบบโดยรวมเมื่อระบบ Backend บางส่วนไม่สามารถใช้งานได้ เช่น การเข้าสู่ระบบ การโหลด Feed และการส่งข้อความ เพื่อดูว่าระบบสามารถทำงานต่อหรือกู้คืนได้หรือไม่

การทดสอบควรจำลองกรณีที่ระบบภายในบางส่วนขัดข้อง เพื่อตรวจสอบว่าบริการอื่นยังสามารถทำงานได้ และระบบสามารถนการกู้คืนของระบบกลับมาใช้งานได้ตามปกติหรือไม่

### แหล่งอ้างอิง

1. codevizag (14 ธันวาคม 2026). [Meta Outage, 14 December 2026: What Happened and Why](https://codevizag.com/blog/meta-outage-december-2026).
