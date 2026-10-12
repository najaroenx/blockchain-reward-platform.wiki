# API ทั้งหมด · 53 endpoint

สัญญาฉบับเต็มอยู่ใน `api/openapi.yaml` ของแต่ละ pack · หน้านี้คือสารบัญ

| Path | Method | Summary | Idempotency-Key | Pack |
|---|---|---|---|---|
| `/internal/indexer/pending` | `GET` | event ที่อ่านมาแล้วแต่ยังไม่ apply | — | [FEAT-14](FEAT-14-Indexer-Projector) |
| `/internal/indexer/status` | `GET` | cursor อยู่ไหน ตามหลัง chain เท่าไร | — | [FEAT-14](FEAT-14-Indexer-Projector) |
| `/internal/projections/replay` | `POST` | ลบ projection แล้วสร้างใหม่จาก chain_event | ต้องมี | [FEAT-14](FEAT-14-Indexer-Projector) |
| `/internal/reorgs` | `GET` | reorg ที่เคยเกิด | — | [FEAT-14](FEAT-14-Indexer-Projector) |
| `/v1/auth/login` | `POST` | ล็อกอินด้วยอีเมลและรหัสผ่าน | — | [FEAT-03](FEAT-03-Auth-login-token-refresh) |
| `/v1/auth/logout` | `POST` | ออกจากระบบเครื่องนี้ | — | [FEAT-03](FEAT-03-Auth-login-token-refresh) |
| `/v1/auth/otp/request` | `POST` | ขอ OTP ไปที่เบอร์โทร | — | [FEAT-02](FEAT-02-Customer-Register-OTP) |
| `/v1/auth/otp/verify` | `POST` | ยืนยัน OTP · สมัครให้เลยถ้ายังไม่มีบัญชี | — | [FEAT-02](FEAT-02-Customer-Register-OTP) |
| `/v1/auth/refresh` | `POST` | ขอ access token ใบใหม่ | — | [FEAT-03](FEAT-03-Auth-login-token-refresh) |
| `/v1/auth/sessions` | `DELETE` | ออกจากระบบทุกเครื่อง | — | [FEAT-03](FEAT-03-Auth-login-token-refresh) |
| `/v1/auth/sessions` | `GET` | ดูเครื่องที่ล็อกอินอยู่ | — | [FEAT-03](FEAT-03-Auth-login-token-refresh) |
| `/v1/balance` | `GET` | ยอด THB ของผู้เรียก | — | [FEAT-10](FEAT-10-Buy-Coupon) |
| `/v1/balance` | `GET` | ยอด THB ของผู้เรียก | ต้องมี | [FEAT-12](FEAT-12-THB-Deposit-Mint) |
| `/v1/coupon-types` | `GET` | ดูประเภทคูปองทั้งหมดของร้าน | — | [FEAT-07](FEAT-07-Coupon-Type-Issue) |
| `/v1/coupon-types` | `POST` | สร้างประเภทคูปอง | ต้องมี | [FEAT-07](FEAT-07-Coupon-Type-Issue) |
| `/v1/coupon-types/{couponTypeId}/codes` | `POST` | ออกรหัสคูปองเป็นชุด | ต้องมี | [FEAT-07](FEAT-07-Coupon-Type-Issue) |
| `/v1/coupons/redeem` | `POST` | ใช้คูปองหนึ่งใบ | ต้องมี | [FEAT-11](FEAT-11-Redeem-Coupon) |
| `/v1/deposits` | `POST` | สร้างรายการฝากเงิน | — | [FEAT-12](FEAT-12-THB-Deposit-Mint) |
| `/v1/deposits/{depositId}` | `GET` | สถานะของการฝากหนึ่งรายการ | — | [FEAT-12](FEAT-12-THB-Deposit-Mint) |
| `/v1/listings` | `GET` | ดูรายการที่ขายอยู่ | — | [FEAT-08](FEAT-08-List-on-Marketplace) |
| `/v1/listings` | `GET` | รายการที่ขายอยู่ | — | [FEAT-10](FEAT-10-Buy-Coupon) |
| `/v1/listings` | `POST` | ลงขายคูปอง | ต้องมี | [FEAT-08](FEAT-08-List-on-Marketplace) |
| `/v1/listings/{listingId}` | `DELETE` | ถอดรายการขายออกจาก marketplace | ต้องมี | [FEAT-09](FEAT-09-Delist) |
| `/v1/listings/{listingId}` | `GET` | ดูรายการขายหนึ่งอัน | — | [FEAT-08](FEAT-08-List-on-Marketplace) |
| `/v1/listings/{listingId}` | `GET` | ดูรายการขายหนึ่งใบ | — | [FEAT-09](FEAT-09-Delist) |
| `/v1/listings/{listingId}/purchase` | `POST` | ซื้อรายการขายทั้งใบ | — | [FEAT-10](FEAT-10-Buy-Coupon) |
| `/v1/me` | `GET` | ข้อมูลของตัวเอง | ต้องมี | [FEAT-02](FEAT-02-Customer-Register-OTP) |
| `/v1/merchants` | `POST` | สมัครร้านค้า | ต้องมี | [FEAT-01](FEAT-01-Merchant-Onboarding) |
| `/v1/merchants/{merchantId}` | `GET` | ดูข้อมูลร้าน | — | [FEAT-01](FEAT-01-Merchant-Onboarding) |
| `/v1/operations` | `GET` | งานของผู้เรียก เรียงใหม่ไปเก่า | — | [FEAT-13](FEAT-13-Operation-Status-Webhook) |
| `/v1/operations/{operationId}` | `GET` | ดูสถานะงาน provision | ต้องมี | [FEAT-01](FEAT-01-Merchant-Onboarding) |
| `/v1/operations/{operationId}` | `GET` | ดูสถานะงาน deploy | ต้องมี | [FEAT-04](FEAT-04-Create-Point-Type) |
| `/v1/operations/{operationId}` | `GET` | ดูสถานะงานโอน | ต้องมี | [FEAT-05](FEAT-05-Transfer-Point) |
| `/v1/operations/{operationId}` | `GET` | ดูสถานะงาน | ต้องมี | [FEAT-07](FEAT-07-Coupon-Type-Issue) |
| `/v1/operations/{operationId}` | `GET` | ดูสถานะงาน | ต้องมี | [FEAT-11](FEAT-11-Redeem-Coupon) |
| `/v1/operations/{operationId}` | `GET` | ดูสถานะงานลงขาย | ต้องมี | [FEAT-08](FEAT-08-List-on-Marketplace) |
| `/v1/operations/{operationId}` | `GET` | สถานะงานและขั้นของมัน | ต้องมี | [FEAT-09](FEAT-09-Delist) |
| `/v1/operations/{operationId}` | `GET` | สถานะงานและขั้นของมัน | ต้องมี | [FEAT-10](FEAT-10-Buy-Coupon) |
| `/v1/operations/{operationId}` | `GET` | สถานะงานและประวัติทั้งหมด | — | [FEAT-13](FEAT-13-Operation-Status-Webhook) |
| `/v1/point-balances` | `GET` | ดูยอด point ของผู้ถือคนหนึ่ง | — | [FEAT-05](FEAT-05-Transfer-Point) |
| `/v1/point-balances` | `GET` | ยอด point ของผู้ถือคนหนึ่ง | — | [FEAT-06](FEAT-06-Point-Balance-bucket-expiry) |
| `/v1/point-balances/expiry-forecast` | `GET` | ยอดที่จะหมดอายุในแต่ละวัน | — | [FEAT-06](FEAT-06-Point-Balance-bucket-expiry) |
| `/v1/point-balances/expiry-notices` | `POST` | บันทึกว่าแจ้งเตือนไปแล้ว | — | [FEAT-06](FEAT-06-Point-Balance-bucket-expiry) |
| `/v1/point-transfers` | `POST` | โอน point ให้ลูกค้า | ต้องมี | [FEAT-05](FEAT-05-Transfer-Point) |
| `/v1/point-types` | `GET` | ดู point type ทั้งหมดของร้าน | — | [FEAT-04](FEAT-04-Create-Point-Type) |
| `/v1/point-types` | `POST` | ประกาศ point type ใหม่ | ต้องมี | [FEAT-04](FEAT-04-Create-Point-Type) |
| `/v1/point-types/{pointTypeId}` | `GET` | ดู point type หนึ่งอัน | — | [FEAT-04](FEAT-04-Create-Point-Type) |
| `/v1/purchases/{purchaseId}` | `GET` | รายละเอียดการซื้อหนึ่งครั้ง | — | [FEAT-10](FEAT-10-Buy-Coupon) |
| `/v1/webhook-deliveries/{deliveryId}/replay` | `POST` | ส่งซ้ำงานที่ DEAD | ต้องมี | [FEAT-13](FEAT-13-Operation-Status-Webhook) |
| `/v1/webhook-endpoints` | `GET` | ปลายทางที่ลงทะเบียนไว้ | — | [FEAT-13](FEAT-13-Operation-Status-Webhook) |
| `/v1/webhook-endpoints` | `POST` | ลงทะเบียนปลายทางใหม่ | — | [FEAT-13](FEAT-13-Operation-Status-Webhook) |
| `/v1/webhook-endpoints/{endpointId}/deliveries` | `GET` | ประวัติการส่งของปลายทางนี้ | — | [FEAT-13](FEAT-13-Operation-Status-Webhook) |
| `/v1/webhooks/psp/{provider}` | `POST` | ผู้ให้บริการชำระเงินแจ้งผล | — | [FEAT-12](FEAT-12-THB-Deposit-Mint) |

## กติกาที่ใช้กับทุก endpoint

- ทุก endpoint ที่เปลี่ยนสถานะรับ `Idempotency-Key` และคืนคำตอบเดิมทุกไบต์เมื่อ key ซ้ำ
- ยอดและจำนวนส่งบน wire เป็น **string** เสมอ เพราะ base unit เป็น `numeric(78,0)` ซึ่งเกินช่วงของ number ในหลายภาษา
- `status` ของ operation **ไม่เดินหน้าทางเดียว** · reorg ทำให้ `CONFIRMED` กลายเป็น `ORPHANED` ได้
  client ต้องใช้ `eventSeq` เป็นตัวเทียบ ซึ่งเพิ่มขึ้นเสมอและเรียงติดกันไม่ขาดช่วง
- ของที่ไม่ใช่ของผู้เรียกตอบ `404` ไม่ใช่ `403` เพื่อไม่ให้รู้ว่ามีอยู่จริง
- error จาก trigger ถูกแปลงเป็นรหัสตามสเปคเสมอ ไม่มี `500` ดิบหลุดออกไป
