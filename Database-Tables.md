# ตารางในฐานข้อมูล

เลขรวม 180 ตารางคือการนับทุก pack ที่คลุมตารางซ้ำกัน · หลังรวมเป็น schema เดียวเหลือราว 49 ตาราง

| Pack | ตาราง |
|---|---|
| [FEAT-01](FEAT-01-Merchant-Onboarding) | `merchant` `merchant_admin` `wallet` `signer` `idempotency_key` `operation` `operation_step` `outbox` `operation_event` `chain_event` `indexer_cursor` |
| [FEAT-02](FEAT-02-Customer-Register-OTP) | `customer` `wallet` `otp_challenge` `otp_attempt` `phone_throttle` `idempotency_key` `operation` `signer` `operation_step` `outbox` `operation_event` `customer_session` |
| [FEAT-03](FEAT-03-Auth-login-token-refresh) | `merchant` `merchant_admin` `customer` `auth_session` `login_attempt` `login_lockout` `auth_event` |
| [FEAT-04](FEAT-04-Create-Point-Type) | `merchant` `wallet` `signer` `point_type` `point_type_chain` `idempotency_key` `operation` `operation_step` `outbox` `operation_event` `chain_event` `indexer_cursor` |
| [FEAT-05](FEAT-05-Transfer-Point) | `merchant` `customer` `wallet` `signer` `point_type` `point_type_chain` `point_balance_bucket` `ledger_entry` `idempotency_key` `operation` `operation_step` `outbox` `reservation` `operation_event` `chain_event` |
| [FEAT-06](FEAT-06-Point-Balance-bucket-expiry) | `merchant` `customer` `point_type` `point_type_chain` `point_balance_bucket` `reservation` `projection_watermark` `indexer_cursor` `expiry_notice` |
| [FEAT-07](FEAT-07-Coupon-Type-Issue) | `merchant` `signer` `coupon_type` `coupon_type_chain` `coupon_code` `issue_batch` `idempotency_key` `operation` `operation_step` `outbox` `operation_event` `chain_event` |
| [FEAT-11](FEAT-11-Redeem-Coupon) | `merchant` `customer` `wallet` `coupon_type` `coupon_code` `idempotency_key` `operation` `operation_step` `outbox` `reservation` `operation_event` `chain_event` `coupon_holding` `escrow` |
| [FEAT-08](FEAT-08-List-on-Marketplace) | `merchant` `signer` `coupon_type` `coupon_code` `listing` `listing_item` `listing_chain` `idempotency_key` `operation` `operation_step` `outbox` `reservation` `operation_event` `chain_event` |
| [FEAT-09](FEAT-09-Delist) | `merchant` `customer` `signer` `coupon_type` `coupon_code` `listing` `listing_item` `listing_chain` `idempotency_key` `operation` `operation_step` `outbox` `reservation` `operation_event` `chain_event` |
| [FEAT-10](FEAT-10-Buy-Coupon) | `merchant` `customer` `signer` `coupon_type` `coupon_code` `listing` `listing_item` `listing_chain` `fee_schedule` `thb_balance` `ledger_entry` `purchase` `coupon_holding` `idempotency_key` `operation` `operation_step` `outbox` `reservation` `operation_event` `chain_event` |
| [FEAT-12](FEAT-12-THB-Deposit-Mint) | `merchant` `customer` `signer` `psp_webhook` `thb_deposit` `idempotency_key` `operation` `operation_step` `outbox` `operation_event` `chain_event` `thb_mint` `thb_balance` `ledger_entry` `reservation` `deposit_reversal` |
| [FEAT-13](FEAT-13-Operation-Status-Webhook) | `merchant` `idempotency_key` `operation` `operation_step` `operation_event` `outbox` `chain_event` `webhook_endpoint` `webhook_delivery` `webhook_delivery_attempt` |
| [FEAT-14](FEAT-14-Indexer-Projector) | `merchant` `customer` `point_type` `coupon_type` `coupon_code` `operation` `finality_config` `indexer_cursor` `raw_block` `chain_event` `coupon_holding` `point_balance` `reorg_log` |

## ตารางที่ถูกนิยามในหลาย pack

ตารางกลุ่มนี้ต้องใช้ฉบับเดียวกันหลังรวม schema · เป็นงานของ task `BE-0002`

| ตาราง | ถูกนิยามใน |
|---|---|
| `merchant` | FEAT-01 FEAT-03 FEAT-04 FEAT-05 FEAT-06 FEAT-07 FEAT-11 FEAT-08 FEAT-09 FEAT-10 FEAT-12 FEAT-13 FEAT-14 |
| `operation` | FEAT-01 FEAT-02 FEAT-04 FEAT-05 FEAT-07 FEAT-11 FEAT-08 FEAT-09 FEAT-10 FEAT-12 FEAT-13 FEAT-14 |
| `idempotency_key` | FEAT-01 FEAT-02 FEAT-04 FEAT-05 FEAT-07 FEAT-11 FEAT-08 FEAT-09 FEAT-10 FEAT-12 FEAT-13 |
| `operation_step` | FEAT-01 FEAT-02 FEAT-04 FEAT-05 FEAT-07 FEAT-11 FEAT-08 FEAT-09 FEAT-10 FEAT-12 FEAT-13 |
| `outbox` | FEAT-01 FEAT-02 FEAT-04 FEAT-05 FEAT-07 FEAT-11 FEAT-08 FEAT-09 FEAT-10 FEAT-12 FEAT-13 |
| `operation_event` | FEAT-01 FEAT-02 FEAT-04 FEAT-05 FEAT-07 FEAT-11 FEAT-08 FEAT-09 FEAT-10 FEAT-12 FEAT-13 |
| `chain_event` | FEAT-01 FEAT-04 FEAT-05 FEAT-07 FEAT-11 FEAT-08 FEAT-09 FEAT-10 FEAT-12 FEAT-13 FEAT-14 |
| `signer` | FEAT-01 FEAT-02 FEAT-04 FEAT-05 FEAT-07 FEAT-08 FEAT-09 FEAT-10 FEAT-12 |
| `customer` | FEAT-02 FEAT-03 FEAT-05 FEAT-06 FEAT-11 FEAT-09 FEAT-10 FEAT-12 FEAT-14 |
| `reservation` | FEAT-05 FEAT-06 FEAT-11 FEAT-08 FEAT-09 FEAT-10 FEAT-12 |
| `coupon_type` | FEAT-07 FEAT-11 FEAT-08 FEAT-09 FEAT-10 FEAT-14 |
| `coupon_code` | FEAT-07 FEAT-11 FEAT-08 FEAT-09 FEAT-10 FEAT-14 |
| `wallet` | FEAT-01 FEAT-02 FEAT-04 FEAT-05 FEAT-11 |
| `indexer_cursor` | FEAT-01 FEAT-04 FEAT-06 FEAT-14 |
| `point_type` | FEAT-04 FEAT-05 FEAT-06 FEAT-14 |
| `point_type_chain` | FEAT-04 FEAT-05 FEAT-06 |
| `ledger_entry` | FEAT-05 FEAT-10 FEAT-12 |
| `coupon_holding` | FEAT-11 FEAT-10 FEAT-14 |
| `listing` | FEAT-08 FEAT-09 FEAT-10 |
| `listing_item` | FEAT-08 FEAT-09 FEAT-10 |
| `listing_chain` | FEAT-08 FEAT-09 FEAT-10 |
| `merchant_admin` | FEAT-01 FEAT-03 |
| `point_balance_bucket` | FEAT-05 FEAT-06 |
| `thb_balance` | FEAT-10 FEAT-12 |
