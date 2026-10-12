# Acceptance criteria · 366 ข้อ

ทุกข้อรันบน PostgreSQL 16 จริงและผ่านทั้งหมดในชั้น schema

**แต่ยังไม่มี unit test, integration test หรือ e2e เลย** ชั้นที่หายไปคือความเสี่ยงอันดับหนึ่งของโครงการ ดูงานที่ปิดช่องนี้ที่ `EP-10` ใน [แผนงาน](Roadmap)

| Pack | ข้อ | รายละเอียด |
|---|---|---|
| FEAT-01 | **14** | [เปิดตารางเต็ม](FEAT-01-Merchant-Onboarding) |
| FEAT-02 | **39** | [เปิดตารางเต็ม](FEAT-02-Customer-Register-OTP) |
| FEAT-03 | **15** | [เปิดตารางเต็ม](FEAT-03-Auth-login-token-refresh) |
| FEAT-04 | **17** | [เปิดตารางเต็ม](FEAT-04-Create-Point-Type) |
| FEAT-05 | **20** | [เปิดตารางเต็ม](FEAT-05-Transfer-Point) |
| FEAT-06 | **20** | [เปิดตารางเต็ม](FEAT-06-Point-Balance-bucket-expiry) |
| FEAT-07 | **23** | [เปิดตารางเต็ม](FEAT-07-Coupon-Type-Issue) |
| FEAT-11 | **12** | [เปิดตารางเต็ม](FEAT-11-Redeem-Coupon) |
| FEAT-08 | **25** | [เปิดตารางเต็ม](FEAT-08-List-on-Marketplace) |
| FEAT-09 | **34** | [เปิดตารางเต็ม](FEAT-09-Delist) |
| FEAT-10 | **36** | [เปิดตารางเต็ม](FEAT-10-Buy-Coupon) |
| FEAT-12 | **34** | [เปิดตารางเต็ม](FEAT-12-THB-Deposit-Mint) |
| FEAT-13 | **41** | [เปิดตารางเต็ม](FEAT-13-Operation-Status-Webhook) |
| FEAT-14 | **36** | [เปิดตารางเต็ม](FEAT-14-Indexer-Projector) |
| | **366** | ผ่านทั้งหมด ไม่ผ่าน 0 |

## งาน backlog ทุกใบผูกกับข้อเหล่านี้

ทั้ง 366 ข้อถูกกระจายลง task ครบ ไม่ซ้ำและไม่ตกหล่น · acceptance ของแต่ละ issue เขียนในรูป Given / When / Then พร้อมรหัส `T#` กำกับ จึงตรวจย้อนได้ว่า task ไหนทำให้ข้อไหนเขียว
