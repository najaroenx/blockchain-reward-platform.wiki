# FEAT-09 · Delist

> Marketplace · 15 ตาราง · 34 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 15 | 39 | 7 | 7 | **34** ผ่านทั้งหมด | 3 | 3 |

### FEAT-09 · Delist

ร้านถอดรายการขายของตัวเองออกจาก marketplace

```
pack09/
├── db/
│   ├── migration.sql       15 ตาราง · 39 index · 7 trigger · รันบน PG 16 ได้ตรงๆ
│   └── schema.prisma       สะท้อน migration · ตรวจแล้วตรงกัน 15/15 ตาราง 11/11 enum
├── api/
│   └── openapi.yaml        OpenAPI 3.1 · 2 path · 3 operation · 13 schema
├── src/
│   ├── types.ts            type ร่วม · brand type ของ base units
│   └── delist.service.ts   ชั้น ADMIT · tsc --strict ผ่าน 0 error
├── tests/
│   ├── acceptance.sql      34 ข้อรับประกัน
│   └── last-run.txt         ผลรันจริง
└── diagrams/
    ├── sequence.{mmd,svg}  ลำดับงานตั้งแต่กดถอดถึงคูปองกลับมา
    ├── er.{mmd,svg}        ความสัมพันธ์ของ 15 ตาราง
    └── state.{mmd,svg}     วงจรชีวิตของรายการขาย
```

**34** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **15** ตารางที่รันจริง · **39** index · **7** trigger · **7** ฟังก์ชัน


## feature นี้มีอยู่เพื่ออะไร

ปิด `F5` โดยตรง

`delistMarketplaceListing.handler.ts` ของระบบเดิม เมื่อหา listing ไม่เจอ
โค้ดเซ็ต `ownerId = merchantId` เองแล้วเดินต่อ แปลว่า **"หาไม่เจอ" กลายเป็น
"ถือว่าเป็นของคนที่ขอ"** — ซึ่งทำให้การตรวจความเป็นเจ้าของหายไปทั้งก้อน

ที่นี่กลับกันสามข้อ

| ระบบเดิม | ที่นี่ |
|---|---|
| หาไม่เจอ → กรอกเจ้าของให้ | หาไม่เจอ → ปฏิเสธ |
| เจ้าของมาจากค่าที่คำขอส่งมา | เจ้าของมาจาก `actor_scope` ที่ผ่าน auth แล้ว |
| ตรวจที่ api layer | ตรวจที่ trigger บนตาราง `operation` |

ข้อที่สามสำคัญที่สุด · guard ในโค้ดข้ามได้ด้วยการเพิ่มเส้นทางใหม่อีกเส้น
(ระบบเดิมมี `/redeem-ais` แยกอีกเส้นจริงๆ — `F11`) แต่ trigger ข้ามไม่ได้
เพราะมันอยู่ชั้นเดียวกับที่เขียนข้อมูล


## สองขั้นที่สลับไม่ได้

```
ลงขาย (FEAT-08)          approveCoupon → createListing → lockInVault
ถอด   (FEAT-09)          cancelListing → releaseFromVault
```

`cancelListing` ต้องมาก่อน · เอาคูปองออกจาก escrow ก่อนปิดรายการ
จะเปิดช่วงที่หน้า marketplace ยังโฆษณาของที่ไม่อยู่ใน escrow แล้ว
มีคนกดซื้อในช่วงนั้นได้ และ chain จะรับ tx ซื้อไปทั้งที่ไม่มีของจะส่งมอบ

ลำดับเดียวกันนี้บังคับสองชั้น

- ฝั่งงาน — `trg_step_order_gate` บน `operation_step`
- ฝั่งข้อมูล — `trg_coupon_hold_until_closed` บน `reservation`

สองชั้นเพราะ worker เขียนผิดลำดับได้ และ indexer ก็เขียนผิดลำดับได้
คนละ process กัน (`L2`) จึงไม่มีใครเห็นภาพรวมแทนกันได้


## การแข่งกับคนซื้อ · ส่วนที่คิดนานที่สุดของ feature นี้

ร้านกดถอดขณะลูกค้ากดซื้อ ไม่ใช่กรณีขอบ · เป็นสิ่งที่จะเกิดทุกวัน
และมันแข่งกันสองรอบ ไม่ใช่รอบเดียว

**รอบแรก ที่ฐานข้อมูล** — ใครแทรกแถว `operation` ได้ก่อนชนะ
`uq_listing_inflight` ให้ผู้ชนะหนึ่งคน ผู้แพ้ได้ `409 LISTING_BUSY`

**รอบสอง ที่ chain** — ชนะรอบแรกแล้วยังแพ้ได้
ถ้า tx ซื้อลงบล็อกก่อน `cancelListing` จะ revert
operation จบที่ `CHAIN_REVERTED` และรายการกลายเป็น `SOLD`

**FEAT-09 เป็น feature แรกที่ `CHAIN_REVERTED` เป็นผลลัพธ์ปกติ ไม่ใช่ error**

ของอื่นๆ ที่ revert แปลว่ามีอะไรผิด — ยอดไม่พอ สัญญาปฏิเสธ gas หมด
แต่ที่นี่ revert แปลว่า "มีคนซื้อไปแล้ว" ซึ่งเป็นผลลัพธ์ที่ถูกต้องสมบูรณ์
`markLostRace()` จึงไม่ย้อนอะไรเลย · คูปองคงอยู่ใน escrow ต่อ
เพราะมันต้องไปหาผู้ซื้อ ไม่ใช่กลับมาหาผู้ขาย — งานนั้นเป็นของ FEAT-10


## PENDING ถอดไม่ได้ · และนั่นถูกแล้ว

รายการที่ยัง `PENDING` ไม่มี `chain_listing_id` จะยกเลิกอะไรบน chain ไม่ได้
คำขอถอดได้ `409 LISTING_NOT_ACTIVE`

ร้านที่ติดอยู่ตรงนี้ต้องรอ — ซึ่งฟังดูไม่น่าพอใจ แต่ทางเลือกอื่นแย่กว่า
ถ้ายอมให้ยกเลิกคำขอที่ยังค้าง จะต้องตอบคำถามว่าถ้า `createListing`
ลงบล็อกหลังจากยกเลิกไปแล้วจะทำอย่างไร — ได้รายการที่ไม่มีใครเป็นเจ้าของ
บน chain `uq_listing_inflight` กันคำขอถอดไว้อยู่แล้วตั้งแต่ชั้น index
ไม่ต้องพึ่งเงื่อนไขสถานะด้วยซ้ำ


## คูปองไม่เคยเปลี่ยน state

ตลอดการลงขายและถอด `coupon_code.state` เป็น `HELD` และ `holder_id`
เป็นร้านเดิมเสมอ · การลงขายแสดงออกผ่าน `reservation` ไม่ใช่ผ่าน state

ทำให้เรื่องหนึ่งหายไปเลย — ไม่มี state ค้างกลางทางให้ต้องกู้
ถ้าถอดล้มกลางคัน ไม่มีอะไรต้องย้อน เพราะไม่มีอะไรถูกเปลี่ยน
มีแต่แถว `reservation` ที่ยังไม่ถูกปล่อย ซึ่งอ่านง่ายและกู้ง่าย


## 404 สองความหมาย

"ไม่พบรายการขาย" กับ "รายการนี้ไม่ใช่ของคุณ" คืน `404` เหมือนกัน
คนนอกจึงเดาไม่ได้ว่า `listingId` ไหนมีอยู่จริง

ฐานข้อมูลแยกสองกรณีได้ และข้อความจริงอยู่ใน log ของ server
`classifyAdmitError()` ใน service คือจุดที่สองกรณีถูกรวบเป็นคำตอบเดียว
และถ้าเจอข้อความที่ไม่รู้จัก มันตอบ `notFound` — ปฏิเสธเป็นค่าตั้งต้น


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

| # | ชื่อ | ทำอะไร |
|---|---|---|
| 1 | `trg_delist_admissible` | ตรวจว่ารายการมีอยู่ · เป็นของผู้เรียก · สถานะ `ACTIVE` |
| 2 | `uq_listing_inflight` | รายการหนึ่งใบมีงานค้างได้ทีละงานเดียว · รวม `LISTING_BUY` ด้วย |
| 3 | `trg_listing_status_transition` | `DELISTED` และ `SOLD` เป็นปลายทาง · ย้อนกลับไม่ได้ |
| 4 | `trg_step_order_gate` | ขั้นที่ 2 ยิงได้เมื่อขั้นที่ 1 `FINALIZED` แล้ว |
| 5 | `trg_coupon_hold_until_closed` | ปิดรายการก่อน แล้วค่อยปล่อยคูปอง |


### ตารางที่ pack นี้สร้าง

`merchant` `customer` `signer` `coupon_type` `coupon_code` `listing` `listing_item` `listing_chain` `idempotency_key` `operation` `operation_step` `outbox` `reservation` `operation_event` `chain_event`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `GET` | `/v1/listings/{listingId}` | ดูรายการขายหนึ่งใบ | — |
| `DELETE` | `/v1/listings/{listingId}` | ถอดรายการขายออกจาก marketplace | ต้องมี |
| `GET` | `/v1/operations/{operationId}` | สถานะงานและขั้นของมัน | ต้องมี |

## Acceptance criteria · 34 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | ถอดซ้ำด้วย key เดิม → แถวที่สองได้ 0 rows | PASS |
| `T2` | ถอดรายการ ACTIVE ของตัวเอง → ยอมรับ | PASS |
| `T3` | F5 · ถอดรายการของร้านอื่น → ถูกปฏิเสธ | PASS |
| `T4` | F5 · ถอดรายการที่ไม่มีอยู่ → ถูกปฏิเสธ ไม่ใช่กรอกเจ้าของให้ | PASS |
| `T5` | ถอดโดยไม่ระบุ subject_id → ถูกปฏิเสธ | PASS |
| `T6` | ลูกค้าถอดรายการของร้าน → ถูกปฏิเสธ | PASS |
| `T7` | admin ถอดได้ทุกใบ · operation_event บันทึกว่าใครสั่ง | PASS |
| `T8` | actor_scope ไม่มี prefix → ถูกปฏิเสธ | PASS |
| `T9` | ถอดรายการที่ยัง PENDING → ถูกปฏิเสธ | PASS |
| `T10` | ถอดรายการที่ SOLD แล้ว → ถูกปฏิเสธ | PASS |
| `T11` | ถอดรายการที่ DELISTED แล้ว → ถูกปฏิเสธ | PASS |
| `T12` | ถอดใบเดิมซ้ำต่าง key → ชน uq_listing_inflight | PASS |
| `T13` | กดถอดขณะมี LISTING_BUY ค้าง → ถูกปฏิเสธ | PASS |
| `T14` | มีงาน MANUAL_REVIEW ค้าง → ถอดไม่ได้ | PASS |
| `T15` | งานซื้อที่ CHAIN_REVERTED → ร้านถอดได้ | PASS |
| `T16` | ถอด = 2 step เรียงกัน cancelListing → releaseFromVault | PASS |
| `T17` | step_index ซ้ำ → ชน uq_step_order | PASS |
| `T18` | ยิง releaseFromVault ก่อน cancelListing จบ → ถูกปฏิเสธ | PASS |
| `T19` | ขั้นที่ 1 FINALIZED แล้ว → ขั้นที่ 2 ยิงได้ | PASS |
| `T20` | R2 · SUBMITTED โดยไม่มี raw_tx → ถูกปฏิเสธ | PASS |
| `T21` | ปล่อยคูปองขณะรายการยัง ACTIVE → ถูกปฏิเสธ | PASS |
| `T22` | ปิดเป็น DELISTED แล้ว → ปล่อยจองได้ทั้ง 4 แถว | PASS |
| `T23` | ปิดรายการ → closed_at ถูกเติมและไม่ก่อนหน้า active_at | PASS |
| `T24` | ถอดเสร็จ · คูปองยัง HELD กับร้านเดิม ไม่เปลี่ยน state | PASS |
| `T25` | ถอดแล้วลงขายใบเดิมใหม่ได้ · จองใหม่ผ่าน | PASS |
| `T26` | DELISTED → ACTIVE → ถูกปฏิเสธ | PASS |
| `T27` | ซื้อตัดหน้า · ถอด CHAIN_REVERTED → รายการเป็น SOLD | PASS |
| `T28` | close_reason SOLD → CANCELLED → ถูกปฏิเสธ | PASS |
| `T29` | outbox topic ไม่มี .vN → ถูกปฏิเสธ | PASS |
| `T30` | outbox ที่ส่งแล้วไม่ถูกหยิบซ้ำ | PASS |
| `T31` | tx_hash ซ้ำข้าม operation → ถูกปฏิเสธ | PASS |
| `T32` | nonce ซ้ำของ signer เดียวกัน → ถูกปฏิเสธ | PASS |
| `T33` | แก้ chain_listing_id → ถูกปฏิเสธ | PASS |
| `T34` | อ่าน log ช่วงเดิมซ้ำ → chain_event ไม่เกิดแถวซ้ำ | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### สิ่งที่ยังไม่ได้ตัดสิน

- ควรให้ร้านยกเลิกคำขอที่ยัง `PENDING` ได้ไหม · ตอนนี้ตอบว่าไม่ได้
ถ้าจะให้ได้ ต้องมีกลไกจัดการ `createListing` ที่ลงบล็อกช้า
- `admin` ถอดได้ทุกใบ · ควรต้องมีเหตุผลแนบมาด้วยไหม
ตอนนี้บันทึกแค่ว่าใครสั่ง (`operation_event.metadata.by`)
- รายการที่ค้างที่ `MANUAL_REVIEW` นานเกินกำหนด ควรปลดล็อกอัตโนมัติไหม
ตอนนี้กันงานใหม่ไปเรื่อยๆ จนคนมาแก้


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0705](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0705) | ยืนยัน schema และ acceptance ของ FEAT-09 บน schema รวม | [EP-07](Roadmap) | [8](Sprint-Plan) | 3 |
| [BE-0706](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0706) | DELETE /v1/listings/{id} ถอดรายการขาย | [EP-07](Roadmap) | [10](Sprint-Plan) | 5 |
| [BE-0707](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0707) | worker ถอดรายการบน chain สองขั้น | [EP-07](Roadmap) | [10](Sprint-Plan) | 5 |
| [BE-0793](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0793) | ตัดสินใจ: ควรให้ร้านยกเลิกคำขอที่ยัง PENDING ได้ไหม | [EP-07](Roadmap) | [11](Sprint-Plan) | 2 |
| [BE-0794](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0794) | ตัดสินใจ: admin ถอดได้ทุกใบ | [EP-07](Roadmap) | [11](Sprint-Plan) | 2 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
createdb feat09
psql -d feat09 -f db/migration.sql
psql -d feat09 -f tests/acceptance.sql     # ต้องได้ ผ่าน 34 · ไม่ผ่าน 0

npm i -D prisma typescript @types/node
export DATABASE_URL=postgres://localhost/feat09
npx prisma db pull                          # ตรวจว่า schema ตรงกัน
npx prisma generate
rm -rf typings/                             # แล้วเอา paths ออกจาก tsconfig.json
npx tsc --noEmit
```

`typings/@prisma/client.d.ts` เป็นตัวแทนชั่วคราวเพื่อให้ `tsc` ตรวจ `src/`
ได้ก่อน `prisma generate` · ลบทิ้งหลัง generate เสร็จ



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
