# blockchain-reward-platform · คู่มือระบบ

ระบบแต้มสะสมและตลาดคูปองบน EVM chain · NestJS · Prisma · PostgreSQL 16
หน้านี้คือจุดเริ่มต้น ทุกอย่างที่ทีมต้องรู้ลิงก์ออกไปจากตรงนี้

| | |
|---|---|
| Feature pack | **14** |
| Acceptance test ที่ผ่าน | **366** · ไม่ผ่าน 0 |
| ตารางในฐานข้อมูล | 180 (นับรวมทุก pack · ชื่อที่ไม่ซ้ำ 50) |
| Trigger · ฟังก์ชัน | 60 · 81 |
| API endpoint | 53 |
| งานใน backlog | **128 task** · 553 point · 15 sprint |

## เริ่มอ่านจากตรงไหน

| ถ้าคุณคือ | อ่าน |
|---|---|
| คนที่เพิ่งเข้าทีม | [สถาปัตยกรรมและข้อที่ล็อกไว้](Architecture) แล้วต่อด้วย [อภิธานศัพท์](Glossary) |
| คนที่จะหยิบงานไปทำ | [แผนงาน 11 epic](Roadmap) แล้วดู [แผน sprint](Sprint-Plan) |
| คนที่จะต่อ API | [API ทั้งหมด](API-Reference) |
| คนที่ดูฐานข้อมูล | [ตารางทั้งหมด](Database-Tables) |
| คนรีวิว pull request | [Definition of Done](Definition-of-Done) |
| คนที่อยากเห็นภาพก่อน | [สารบัญแผนภาพ 44 ภาพ](Diagrams) |
| คนที่ต้องตัดสินใจ | [เรื่องที่ยังไม่ตัดสิน](Open-Decisions) |

## Feature ทั้ง 14

| Phase | Pack | ชื่อ | ตาราง | ข้อรับประกัน | Task |
|---|---|---|---|---|---|
| 1 | [FEAT-01](FEAT-01-Merchant-Onboarding) | Merchant Onboarding | 11 | 14 | 5 |
| 1 | [FEAT-02](FEAT-02-Customer-Register-OTP) | Customer Register + OTP | 12 | 39 | 11 |
| 1 | [FEAT-03](FEAT-03-Auth-login-token-refresh) | Auth · login, token, refresh | 7 | 15 | 8 |
| 2 | [FEAT-04](FEAT-04-Create-Point-Type) | Create Point Type | 12 | 17 | 5 |
| 3 | [FEAT-05](FEAT-05-Transfer-Point) | Transfer Point | 15 | 20 | 3 |
| 2 | [FEAT-06](FEAT-06-Point-Balance-bucket-expiry) | Point Balance · bucket + expiry | 9 | 20 | 4 |
| 2 | [FEAT-07](FEAT-07-Coupon-Type-Issue) | Coupon Type + Issue | 12 | 23 | 7 |
| 3 | [FEAT-11](FEAT-11-Redeem-Coupon) | Redeem Coupon | 14 | 12 | 3 |
| 3 | [FEAT-08](FEAT-08-List-on-Marketplace) | List on Marketplace | 14 | 25 | 6 |
| 3 | [FEAT-09](FEAT-09-Delist) | Delist | 15 | 34 | 5 |
| 3 | [FEAT-10](FEAT-10-Buy-Coupon) | Buy Coupon | 20 | 36 | 9 |
| 2 | [FEAT-12](FEAT-12-THB-Deposit-Mint) | THB Deposit & Mint | 16 | 34 | 7 |
| 4 | [FEAT-13](FEAT-13-Operation-Status-Webhook) | Operation Status + Webhook | 10 | 41 | 6 |
| 4 | [FEAT-14](FEAT-14-Indexer-Projector) | Indexer + Projector | 13 | 36 | 0 |

## สิ่งที่ต้องเข้าใจก่อนอย่างอื่น

ของที่มีวันนี้คือ **schema ที่พิสูจน์แล้ว** ไม่ใช่ระบบที่เดินได้ครบวง
366 ข้อรับประกันคือข้อยืนยันระดับ schema ที่รันบน PostgreSQL จริง ไม่ใช่ unit test ของแอป

ทั้ง 14 pack เขียนตรงกันว่า **worker ที่เซ็นและ broadcast ยังไม่มีโค้ด**
แปลว่าทุก endpoint วันนี้จบที่การรับงานเข้าคิว ไม่มีอะไรไปถึง chain

**อัปเดต 15 ต.ค. 2026** — ได้รับ smart contract ของแต้มมาแล้ว พร้อม ABI และผลทดสอบ 128 เคส
แผนเดิมที่เขียนว่าต้องเขียน contract เองจึงเปลี่ยนเป็นตรวจรับและต่อของจริง
**และมีเรื่องต้องตัดสินก่อนอย่างอื่น** คือเลือกกติกาแต้ม A/B/C/D ซึ่งตั้งได้ครั้งเดียวต่อ token
อ่านที่ [Point smart contract](Point-Smart-Contract)

รอบนี้เริ่มเขียนโค้ดใหม่ทั้งหมด dev pack ใช้เป็นข้อกำหนดและของอ้างอิง ไม่ใช่โค้ดที่ต่อยอด
สิ่งที่เอาไปใช้ได้เกือบทั้งหมดคือ `db/migration.sql` กับ `tests/acceptance.sql`
