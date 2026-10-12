# FEAT-08 · List on Marketplace

> Marketplace · 14 ตาราง · 25 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 14 | 32 | 4 | 4 | **25** ผ่านทั้งหมด | 4 | 3 |

### FEAT-08 · List on Marketplace · dev pack

ร้านเอาคูปองที่ถืออยู่ไปลงขายใน marketplace

```
pack08/
├── api/openapi.yaml          OpenAPI 3.1 · validate ผ่าน
├── db/migration.sql          DDL · รันบน PostgreSQL 16 จริงแล้ว
├── db/schema.prisma          entity · ตรงกับ DB ทุกคอลัมน์
├── src/types.ts              type ที่ใช้ร่วมกัน · tsc strict ผ่าน
├── src/listing.service.ts    ชั้น ADMIT
├── tests/acceptance.sql      25 ข้อรับประกัน · PASS 25 FAIL 0
└── diagrams/                 sequence · ER · state
```

**25** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **14** ตารางที่รันจริง · **32** index · **4** trigger · **4** ฟังก์ชัน


## แผนภาพ

เขียนด้วย Mermaid · GitHub เรนเดอร์ให้เอง แก้ข้อความในนี้ได้ตรงๆ ไม่ต้องวาดใหม่

### เส้นทางของหนึ่งคำขอ

```mermaid
sequenceDiagram
    autonumber
    participant C as client
    participant A as api
    participant D as PostgreSQL
    participant W as worker
    participant N as chain
    participant I as indexer
    participant P as projector

    rect rgb(248,249,250)
    Note over C,D: ADMIT · api · transaction เดียว
    C->>+A: POST /v1/listings · { couponTypeId, unitPrice, couponCodeIds[5] }
    A->>A: ใบซ้ำในคำขอไหม · unitPrice เป็น string และมากกว่า 0 ไหม
    A->>A: totalPrice = unitPrice × 5 ผ่าน bigint
    A->>+D: BEGIN
    A->>D: INSERT idempotency_key ON CONFLICT DO NOTHING
    A->>D: INSERT listing · status PENDING · quantity 5
    loop ทีละใบ
        A->>D: INSERT listing_item
        Note right of D: trigger ตรวจ 4 ข้อ<br/>HELD · อยู่ในมือผู้ขาย<br/>ประเภทตรงกัน · ยังไม่หมดอายุ
    end
    A->>D: INSERT operation LISTING_CREATE · PENDING
    A->>D: INSERT operation_step ×3 · approve, createListing, lock
    A->>D: INSERT reservation COUPON_UNIT ×5 + LISTING ×1
    Note right of D: uq_reservation_exclusive<br/>ใบที่ลงขายอยู่แล้ว → 409 ทันที
    A->>D: INSERT outbox · listing.create.v1
    A->>D: UPDATE idempotency_key SET response 202
    D-->>-A: COMMIT
    A-->>-C: 202 { listingId, stepCount 3 }
    end

    Note over W,N: SUBMIT · สาม tx ที่ต้องเรียงกัน
    W->>+D: claim outbox FOR UPDATE SKIP LOCKED
    D-->>-W: operation + step ที่ยัง PENDING
    W->>D: SELECT next_nonce FROM signer FOR UPDATE
    W->>W: build raw_tx · approveCoupon
    W->>D: UPDATE step 1 SET raw_tx nonce · COMMIT ก่อน broadcast
    W->>+N: eth_sendRawTransaction
    N-->>-W: tx_hash
    W->>D: UPDATE step 1 → SUBMITTED

    Note over I,N: indexer เห็น log แล้ว projector เลื่อน step
    I->>+N: eth_getLogs fromBlock = cursor
    N-->>-I: Approval
    I->>D: INSERT chain_event ON CONFLICT DO NOTHING
    P->>D: step 1 → FINALIZED เมื่อผ่าน N block

    Note over W,N: step 2 เริ่มได้ก็ต่อเมื่อ step 1 จบ
    W->>+N: createListing(couponTypeId, codeRef[], unitPrice)
    N-->>-W: tx_hash
    P->>D: step 2 → FINALIZED
    P->>D: INSERT listing_chain · chain_listing_id

    Note over W,N: step 3 ย้ายคูปองเข้า escrow
    W->>+N: lockInVault(chainListingId)
    N-->>-W: tx_hash
    alt ทั้งสาม step FINALIZED
        P->>D: listing → ACTIVE · active_at
        P->>D: operation → FINALIZED
        Note right of D: ยังไม่ปล่อย reservation<br/>คูปองต้องถูกกันไว้จนกว่าจะขายหรือถอด
    else step ใด step หนึ่งล้ม
        P->>D: operation → MANUAL_REVIEW
        Note right of D: คูปองยังถูกกันอยู่<br/>ต้องให้คนตัดสินก่อน
    end

    C->>+A: GET /v1/listings?couponTypeId
    A->>D: SELECT listing WHERE status ACTIVE ORDER BY unit_price
    A-->>-C: รายการที่ขายอยู่ เรียงจากถูกไปแพง
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    MERCHANT        ||--o{ COUPON_TYPE : "ออกประเภทคูปอง"
    COUPON_TYPE     ||--o{ COUPON_CODE : "มีหลายใบ"
    COUPON_TYPE     ||--o{ LISTING : "ลงขายได้หลายรายการ"
    LISTING         ||--o{ LISTING_ITEM : "ใบที่ขายเจาะจง"
    COUPON_CODE     ||--o{ LISTING_ITEM : "อยู่ในรายการขาย"
    LISTING         ||--o| LISTING_CHAIN : "มีได้เมื่อ createListing สำเร็จ"
    IDEMPOTENCY_KEY ||--o| OPERATION : "ชี้ไปที่"
    OPERATION       ||--o{ OPERATION_STEP : "สามขั้นเรียงกัน"
    OPERATION       ||--|| OUTBOX : "ปลุก worker"
    OPERATION       ||--o{ RESERVATION : "กันคูปองและรายการ"

    LISTING {
        text id PK
        enum seller_kind "MERCHANT CUSTOMER"
        text seller_id
        text coupon_type_id FK
        numeric unit_price "78,0 · ต้องมากกว่า 0"
        int quantity "1 ถึง 500"
        enum status "PENDING ACTIVE SOLD DELISTED FAILED"
        timestamptz active_at
    }
    LISTING_ITEM {
        text id PK
        text listing_id UK
        text coupon_code_id UK "ใบที่ระบุเจาะจง"
    }
    LISTING_CHAIN {
        text listing_id PK
        bytea contract_address UK "แก้ไม่ได้หลังเขียน"
        numeric chain_listing_id UK "78,0"
        bigint created_block
    }
    COUPON_CODE {
        text id PK
        text coupon_type_id FK
        bytea code_hash UK
        bytea code_ref UK
        enum state "ต้องเป็น HELD ถึงลงขายได้"
        enum holder_kind "ต้องตรงกับผู้ขาย"
        text holder_id
    }
    RESERVATION {
        text id PK
        text operation_id FK
        enum subject_type "COUPON_UNIT LISTING"
        text subject_id UK "ของชิ้นเดียวจองซ้อนไม่ได้"
        timestamptz released_at "ปล่อยได้เมื่องานจบเท่านั้น"
    }
    OPERATION {
        text id PK
        enum kind "LISTING_CREATE LISTING_DELETE"
        enum status "PENDING..FINALIZED"
        text subject_id UK "listing_id · กันสั่งงานซ้อน"
    }
    OPERATION_STEP {
        text id PK
        text operation_id FK
        int step_index UK "1 2 3"
        text name "approveCoupon createListing lockInVault"
        bigint nonce UK
        bytea raw_tx "COMMIT ก่อน broadcast"
        bytea tx_hash UK
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PENDING : COMMIT ของ ADMIT สำเร็จ · คูปองถูกกันแล้ว
    PENDING --> ACTIVE : ทั้งสาม step FINALIZED
    PENDING --> FAILED : step ใด step หนึ่งล้มถาวร
    ACTIVE --> SOLD : ขายหมด · ดู FEAT-10
    ACTIVE --> DELISTED : ผู้ขายถอดออก · ดู FEAT-09
    FAILED --> [*]
    SOLD --> [*]
    DELISTED --> [*]
    note right of PENDING
        สามขั้นต้องเรียงกัน
        approveCoupon
        createListing
        lockInVault
        ขั้นถัดไปเริ่มได้เมื่อขั้นก่อนจบ
    end note
    note right of ACTIVE
        คูปองยังถูกกันอยู่
        ปล่อยเมื่อขายหมดหรือถอดออกเท่านั้น
    end note
```

## feature นี้คือเหตุผลหลักที่ operation_step ต้องมีอยู่

การลงขายหนึ่งครั้งต้องยิงสาม tx ที่ต้องเรียงกัน

| step | ชื่อ | ทำอะไร |
|---|---|---|
| 1 | `approveCoupon` | ให้ marketplace ย้ายคูปองได้ |
| 2 | `createListing` | สร้างรายการขายบน chain |
| 3 | `lockInVault` | ย้ายคูปองเข้า escrow |

ถ้าเก็บ `tx_hash` `nonce` `raw_tx` ไว้บน `operation` แถวเดียว (ซึ่งเป็น design แรก
ที่ RFD 2 §4-F บอกว่าผิด) จะตอบคำถามแรกที่ทุกคนถามเวลามีปัญหาไม่ได้ —
**"ค้างอยู่ขั้นไหน"**

```
T11  ลงขายมี 3 step เรียง approveCoupon → createListing → lockInVault
T12  step_index ซ้ำในงานเดียวกัน → ถูกปฏิเสธ
```


## ของที่ลงขายคือใบที่ระบุเจาะจง ไม่ใช่จำนวน

```json
"couponCodeIds": ["cc_a1b2", "cc_c3d4", "cc_e5f6", "cc_g7h8", "cc_i9j0"]
```

ไม่ใช่ `"quantity": 5` แล้วให้ระบบเลือกเอง

ขาย 5 จาก 10 ใบจึงเป็นเรื่องธรรมดา ไม่ต้องมีกลไกพิเศษ
และ **จำเป็นสำหรับ FEAT-11** เพราะตอน redeem ต้องรู้ว่าเงินก้อนไหนเป็นของใคร
ถ้าลงขายเป็น "จำนวน" ระบบจะบอกไม่ได้ว่าใบที่ลูกค้าเพิ่ง redeem มาจากรายการขายไหน


## เงื่อนไขทุกข้ออยู่ในฐานข้อมูล ไม่ใช่ในโค้ด

ระบบเดิมเช็คความเป็นเจ้าของที่ api แล้วมีทางลัดที่ข้ามไปได้ — `delistMarketplaceListing`
เมื่อหา listing ไม่เจอ โค้ดเซ็ต `ownerId = merchantId` เองแล้วทำต่อ (F5)

ชุดนี้ย้ายเงื่อนไขทั้งหมดลง trigger

```sql
CREATE TRIGGER trg_listing_item_valid BEFORE INSERT ON listing_item ...
```

ตรวจทุกใบว่า

1. อยู่ในสถานะ `HELD`
2. อยู่ในมือผู้ขายจริง
3. เป็นประเภทเดียวกับที่ระบุใน listing
4. ยังไม่หมดอายุ

ไม่ว่าจะเรียกผ่าน API, ผ่าน script, หรือ `INSERT` ตรงใน psql ก็ทะลุไม่ได้

```
T4  ลงขายคูปองของร้านอื่น          → ถูกปฏิเสธที่ฐานข้อมูล
T5  ลงขายใบที่สถานะยังไม่ HELD      → ถูกปฏิเสธ
T6  ใส่คูปองคนละประเภท              → ถูกปฏิเสธ
T7  ลงขายคูปองที่หมดอายุ            → ถูกปฏิเสธ
T24 invariant · ทุกใบในรายการอยู่ในมือผู้ขายจริง
```

**`listing.service.ts` ไม่เช็คเงื่อนไขพวกนี้เองเลย** — เช็คที่โค้ดก่อนแล้วค่อย `INSERT`
จะมีช่องให้สถานะเปลี่ยนระหว่างทาง ปล่อยให้ trigger ตัดสินแล้วแปลงข้อความเป็น error code


## คูปองใบเดียวกันอยู่ในสองรายการขายพร้อมกันไม่ได้

```sql
CREATE UNIQUE INDEX uq_reservation_exclusive
  ON reservation (subject_type, subject_id)
  WHERE released_at IS NULL
    AND subject_type IN ('COUPON_UNIT','LISTING','ESCROW');
```

index เดียวกับที่ FEAT-05 แคบลงไว้ — ที่นั่นเอา `POINT_BALANCE` ออกเพราะยอดบวกกันได้
ที่นี่ `COUPON_UNIT` ยังอยู่ในนั้น เพราะคูปองใบหนึ่งมีได้เจ้าของเดียว

```
T9   จองคูปองใบเดียวกันในสองรายการ → ถูกปฏิเสธ
T10  จองรายการขายเดิมซ้อนกัน       → ถูกปฏิเสธ
T16  ปล่อยจองแล้วลงขายใหม่ได้
```


## คูปองถูกกันไว้นานกว่าชุดก่อนๆ

ใน FEAT-05 ยอดถูกปล่อยเมื่อ operation จบ · ที่นี่**ไม่ใช่**

```
operation FINALIZED  →  listing ACTIVE  →  คูปองยังถูกกันอยู่
                                             ปล่อยเมื่อขายหมด (FEAT-10)
                                             หรือถอดออก (FEAT-09)
```

เพราะรายการที่ `ACTIVE` คือรายการที่คนอื่นกดซื้อได้ — ถ้าปล่อยคูปองตอนนั้น
ผู้ขายจะเอาใบเดิมไปลงขายที่อื่นได้ทั้งที่ยังขายอยู่ที่นี่

trigger `trg_reservation_release_timing` ยังกันไม่ให้ปล่อยก่อน operation จบ (T15)
แต่การปล่อยจริงเกิดในชุดถัดไป ไม่ใช่ชุดนี้


## จำนวนที่ประกาศต้องตรงกับใบที่ใส่จริง

```sql
CREATE TRIGGER trg_listing_quantity_match AFTER INSERT ON listing_item ...
  IF v_n > v_q THEN RAISE ...
```

`quantity` ถูกเซ็ตจากความยาวของ `couponCodeIds` ในชั้น service อยู่แล้ว
trigger นี้เป็นชั้นที่สอง กันกรณีที่มีใครเขียนตารางตรงๆ (T3)


## บันทึกจากการเขียน test

T7 แดงตอนรันครั้งแรก เพราะ fixture ใช้ `pg_sleep(1.1)` รอให้คูปองหมดอายุ
แต่ **`now()` ใน PostgreSQL หยุดอยู่ที่เวลาเริ่ม transaction** — `pg_sleep` ไม่ทำให้มันเดิน

แก้ที่ fixture (ตั้ง `expires_at` ไว้ในอดีตตั้งแต่แรก) ไม่ใช่แก้ trigger ให้ใช้
`clock_timestamp()` เพราะ `now()` เป็นพฤติกรรมที่ถูกต้องสำหรับการตัดสินในหนึ่ง transaction


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

| กฎ | บังคับด้วย |
|---|---|
| ลงขายได้เฉพาะใบที่ `HELD` และอยู่ในมือตัวเอง | trigger `trg_listing_item_valid` |
| ใบที่หมดอายุหรือคนละประเภทลงขายไม่ได้ | trigger เดียวกัน |
| ใส่ใบเกิน `quantity` ที่ประกาศไม่ได้ | trigger `trg_listing_quantity_match` |
| คูปองใบเดียวอยู่ในสองรายการขายไม่ได้ | `uq_reservation_exclusive` |
| ปล่อยจองก่อนงานจบไม่ได้ | trigger `trg_reservation_release_timing` |
| ค่าที่มาจาก chain แก้ไม่ได้หลังเขียน | trigger `trg_listing_chain_immutable` |
| ราคาต้องมากกว่า 0 | `CHECK (unit_price > 0)` |
| `chain_listing_id` ผูกกับรายการเดียว | `uq_listing_chain` |
| รายการขายอันเดียวสั่งงานซ้อนไม่ได้ | `uq_listing_inflight` |
| broadcast ไม่ได้ถ้า `raw_tx` ยังไม่ลงตาราง | `ck_rawtx_before_broadcast` |
| `nonce` ของ signer ใช้ซ้ำไม่ได้ | `uq_signer_nonce` |


### ตารางที่ pack นี้สร้าง

`merchant` `signer` `coupon_type` `coupon_code` `listing` `listing_item` `listing_chain` `idempotency_key` `operation` `operation_step` `outbox` `reservation` `operation_event` `chain_event`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `POST` | `/v1/listings` | ลงขายคูปอง | ต้องมี |
| `GET` | `/v1/listings` | ดูรายการที่ขายอยู่ | — |
| `GET` | `/v1/listings/{listingId}` | ดูรายการขายหนึ่งอัน | — |
| `GET` | `/v1/operations/{operationId}` | ดูสถานะงานลงขาย | ต้องมี |

## Acceptance criteria · 25 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | ลงขายซ้ำด้วย key เดิม → แถวที่สองได้ 0 rows | PASS |
| `T2` | ขาย 5 จาก 10 ใบได้ · ระบุใบที่ขายเจาะจง | PASS |
| `T3` | ใส่ใบที่ 6 ทั้งที่ประกาศ quantity 5 → ถูกปฏิเสธ | PASS |
| `T4` | ลงขายคูปองของร้านอื่น → ถูกปฏิเสธที่ฐานข้อมูล | PASS |
| `T5` | ลงขายใบที่สถานะยังไม่ HELD → ถูกปฏิเสธ | PASS |
| `T6` | ใส่คูปองคนละประเภทกับรายการขาย → ถูกปฏิเสธ | PASS |
| `T7` | ลงขายคูปองที่หมดอายุไปแล้ว → ถูกปฏิเสธ | PASS |
| `T8` | ราคา 0 หรือติดลบ → ถูกปฏิเสธ | PASS |
| `T9` | จองคูปองใบเดียวกันในสองรายการขาย → ถูกปฏิเสธ | PASS |
| `T10` | จองรายการขายเดิมซ้อนกัน → ถูกปฏิเสธ | PASS |
| `T11` | ลงขายมี 3 step เรียง approveCoupon → createListing → lockInVault | PASS |
| `T12` | step_index ซ้ำในงานเดียวกัน → ถูกปฏิเสธ | PASS |
| `T13` | เปลี่ยน step เป็น SUBMITTED โดยไม่มี raw_tx → ถูกปฏิเสธ | PASS |
| `T14` | ใช้ nonce เดิมของ signer ตัวเดิมซ้ำ → ถูกปฏิเสธ | PASS |
| `T15` | ปล่อยจองก่อนงานจบไม่ได้ · พอ CHAIN_REVERTED แล้วปล่อยได้ | PASS |
| `T16` | ปล่อยจองแล้วคูปองใบเดิมลงขายใหม่ได้ | PASS |
| `T17` | แก้ chain_listing_id ของรายการที่อยู่บน chain แล้ว → ถูกปฏิเสธ | PASS |
| `T18` | contract + chain_listing_id ซ้ำ → ถูกปฏิเสธ | PASS |
| `T19` | สั่งงานกับรายการขายเดิมซ้อนกัน → ถูกปฏิเสธ | PASS |
| `T20` | เก็บราคาเป็น uint256 สูงสุดได้ครบทุกหลัก | PASS |
| `T21` | topic ที่ไม่มีเวอร์ชันต่อท้าย → ถูกปฏิเสธ | PASS |
| `T22` | ไม่มี operation ที่ไม่มีใครมาทำ (orphan = 0) | PASS |
| `T23` | ไม่มีรายการขายที่ ACTIVE แต่ยังไม่อยู่บน chain | PASS |
| `T24` | ทุกใบในรายการขายอยู่ในมือผู้ขายจริง | PASS |
| `T25` | อ่าน log ช่วงเดิมซ้ำ → chain_event ไม่เกิดแถวซ้ำ | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### ยังไม่ได้ทำในชุดนี้

1. **worker** — มีชั้น ADMIT · การเซ็นและ broadcast ยังไม่มีโค้ด
2. **ABI ของ contract** — `approveCoupon` `createListing` `lockInVault`
เป็นข้อกำหนดที่ contract ต้องมี ยังไม่มีของจริง
3. **การปล่อยคูปองที่กันไว้** — เกิดตอนถอด (FEAT-09) หรือขายหมด (FEAT-10)
4. **ค่าธรรมเนียม** — RFD 12 Q1 ยังไม่ตัดสิน
5. **การแก้ราคาของรายการที่ `ACTIVE`** — ยังไม่มี endpoint · ถ้าจะทำควรเป็น
ถอดแล้วลงใหม่ ไม่ใช่แก้ในที่ เพราะราคาอยู่บน chain
6. **unit test ฝั่ง TypeScript** — มีแต่ test ระดับ schema


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0701](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0701) | ยืนยัน schema และ acceptance ของ FEAT-08 บน schema รวม | [EP-07](Roadmap) | [10](Sprint-Plan) | 5 |
| [BE-0702](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0702) | POST /v1/listings ลงขายคูปอง | [EP-07](Roadmap) | [10](Sprint-Plan) | 8 |
| [BE-0703](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0703) | worker ลงขายบน chain | [EP-07](Roadmap) | [10](Sprint-Plan) | 5 |
| [BE-0704](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0704) | GET listings และรายละเอียดรายการขาย | [EP-07](Roadmap) | [10](Sprint-Plan) | 3 |
| [BE-0791](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0791) | ปิดช่องว่าง: ค่าธรรมเนียม | [EP-07](Roadmap) | [10](Sprint-Plan) | 3 |
| [BE-0792](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0792) | ตัดสินใจ: การแก้ราคาของรายการที่ ACTIVE | [EP-07](Roadmap) | [11](Sprint-Plan) | 2 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
# 1 · สร้างฐานข้อมูล
createdb feat08
psql -d feat08 -v ON_ERROR_STOP=1 -f db/migration.sql

# 2 · พิสูจน์ว่า schema ให้สิ่งที่ RFD สัญญาไว้จริง
psql -d feat08 -f tests/acceptance.sql
#    ทุกแถวต้อง PASS · รันซ้ำกี่รอบก็ได้ ไม่ทิ้งข้อมูลไว้

# 3 · entity
export DATABASE_URL="postgresql://localhost/feat08"
npx prisma generate --schema db/schema.prisma
rm -rf typings/                 # ลบ stub ทิ้งหลัง generate

# 4 · type check
npx tsc -p tsconfig.json
```


## อ้างอิง

| เอกสาร | ส่วนที่เกี่ยวข้อง |
|---|---|
| RFD 2 | Write Path · **§3.5 ตัวอย่างลงขาย 3 step** · D4 · §4-F ทางที่ร่างผิด |
| RFD 3 | Idempotency · D1 |
| RFD 12 | Marketplace · D3 การจองของชิ้นเดียว · F5 ปัญหาของ delist เดิม |
| RFD 14 | Money · ราคาเป็น base units |
| FEAT-07 | `coupon_code` ต้องอยู่สถานะ `HELD` ก่อน |
| FEAT-09 | ถอดรายการขาย · ปล่อยคูปองที่กันไว้ |
| FEAT-10 | ซื้อคูปอง · ปล่อยคูปองและย้ายเจ้าของ |
| `data-model-v1` | Group A · Group B · Group D |



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
