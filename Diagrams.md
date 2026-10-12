# สารบัญแผนภาพ · 42 ภาพ

ทุกภาพเขียนด้วย Mermaid และฝังอยู่ในหน้าของ feature นั้น · GitHub เรนเดอร์ให้เอง แก้ข้อความได้ตรงๆ ไม่ต้องวาดใหม่

| Pack | เส้นทางของหนึ่งคำขอ | ตารางที่ flow แตะ | วงจรชีวิต |
|---|---|---|---|
| [FEAT-01 Merchant Onboarding](FEAT-01-Merchant-Onboarding) | [เปิด](FEAT-01-Merchant-Onboarding) | [เปิด](FEAT-01-Merchant-Onboarding) | [เปิด](FEAT-01-Merchant-Onboarding) |
| [FEAT-02 Customer Register + OTP](FEAT-02-Customer-Register-OTP) | [เปิด](FEAT-02-Customer-Register-OTP) | [เปิด](FEAT-02-Customer-Register-OTP) | [เปิด](FEAT-02-Customer-Register-OTP) |
| [FEAT-03 Auth · login, token, refresh](FEAT-03-Auth-login-token-refresh) | [เปิด](FEAT-03-Auth-login-token-refresh) | [เปิด](FEAT-03-Auth-login-token-refresh) | [เปิด](FEAT-03-Auth-login-token-refresh) |
| [FEAT-04 Create Point Type](FEAT-04-Create-Point-Type) | [เปิด](FEAT-04-Create-Point-Type) | [เปิด](FEAT-04-Create-Point-Type) | [เปิด](FEAT-04-Create-Point-Type) |
| [FEAT-05 Transfer Point](FEAT-05-Transfer-Point) | [เปิด](FEAT-05-Transfer-Point) | [เปิด](FEAT-05-Transfer-Point) | [เปิด](FEAT-05-Transfer-Point) |
| [FEAT-06 Point Balance · bucket + expiry](FEAT-06-Point-Balance-bucket-expiry) | [เปิด](FEAT-06-Point-Balance-bucket-expiry) | [เปิด](FEAT-06-Point-Balance-bucket-expiry) | [เปิด](FEAT-06-Point-Balance-bucket-expiry) |
| [FEAT-07 Coupon Type + Issue](FEAT-07-Coupon-Type-Issue) | [เปิด](FEAT-07-Coupon-Type-Issue) | [เปิด](FEAT-07-Coupon-Type-Issue) | [เปิด](FEAT-07-Coupon-Type-Issue) |
| [FEAT-11 Redeem Coupon](FEAT-11-Redeem-Coupon) | [เปิด](FEAT-11-Redeem-Coupon) | [เปิด](FEAT-11-Redeem-Coupon) | [เปิด](FEAT-11-Redeem-Coupon) |
| [FEAT-08 List on Marketplace](FEAT-08-List-on-Marketplace) | [เปิด](FEAT-08-List-on-Marketplace) | [เปิด](FEAT-08-List-on-Marketplace) | [เปิด](FEAT-08-List-on-Marketplace) |
| [FEAT-09 Delist](FEAT-09-Delist) | [เปิด](FEAT-09-Delist) | [เปิด](FEAT-09-Delist) | [เปิด](FEAT-09-Delist) |
| [FEAT-10 Buy Coupon](FEAT-10-Buy-Coupon) | [เปิด](FEAT-10-Buy-Coupon) | [เปิด](FEAT-10-Buy-Coupon) | [เปิด](FEAT-10-Buy-Coupon) |
| [FEAT-12 THB Deposit & Mint](FEAT-12-THB-Deposit-Mint) | [เปิด](FEAT-12-THB-Deposit-Mint) | [เปิด](FEAT-12-THB-Deposit-Mint) | [เปิด](FEAT-12-THB-Deposit-Mint) |
| [FEAT-13 Operation Status + Webhook](FEAT-13-Operation-Status-Webhook) | [เปิด](FEAT-13-Operation-Status-Webhook) | [เปิด](FEAT-13-Operation-Status-Webhook) | [เปิด](FEAT-13-Operation-Status-Webhook) |
| [FEAT-14 Indexer + Projector](FEAT-14-Indexer-Projector) | [เปิด](FEAT-14-Indexer-Projector) | [เปิด](FEAT-14-Indexer-Projector) | [เปิด](FEAT-14-Indexer-Projector) |

## ภาพรวมระดับระบบ

อยู่ที่หน้า [สถาปัตยกรรม](Architecture)

- **การไหลของงาน** · client ไป api ไป PostgreSQL ไป worker ไป chain ไป indexer แล้ววนกลับ
- **สถานะของ operation** · สิบสถานะที่ใช้ร่วมกันทุก feature รวมถึงเส้นทางที่ถอยหลังเมื่อเกิด reorg

## แผนภาพแต่ละชนิดบอกอะไร

| ชนิด | ตอบคำถามว่า | ดูตอนไหน |
|---|---|---|
| sequence | คำขอหนึ่งใบเดินผ่านใครบ้าง ตามลำดับไหน และตรงไหนที่ commit | ตอนจะเขียน endpoint หรือ worker ของ feature นั้น |
| ER | flow นี้แตะตารางไหนบ้าง และตารางเหล่านั้นสัมพันธ์กันอย่างไร | ตอนจะแก้ schema หรือกลัวว่าจะกระทบของคนอื่น |
| state | ของชิ้นหนึ่งเปลี่ยนสถานะไปทางไหนได้บ้าง และทางไหนที่ห้าม | ตอนจะเขียน guard หรือจะเพิ่มสถานะใหม่ |

## แก้แผนภาพยังไง

แก้ข้อความในบล็อก `mermaid` ของหน้านั้นได้ตรงๆ แล้วเซฟ GitHub เรนเดอร์ใหม่ให้ทันที
ถ้าแก้เยอะ ให้แก้ที่ `diagrams/*.mmd` ใน dev pack ต้นทางแล้วสร้างใหม่ทั้งชุด จะได้ไม่หลุดจากกัน
