# FEAT-07 · Coupon Type + Issue

> แต้มและคูปอง · 12 ตาราง · 23 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 12 | 28 | 4 | 4 | **23** ผ่านทั้งหมด | 4 | 2 |

### FEAT-07 · Create Coupon Type + Issue Codes · dev pack

ร้านสร้างประเภทคูปอง แล้วออกรหัสเป็นชุด

```
pack07/
├── api/openapi.yaml         OpenAPI 3.1 · validate ผ่าน
├── db/migration.sql         DDL · รันบน PostgreSQL 16 จริงแล้ว
├── db/schema.prisma         entity · ตรงกับ DB ทุกคอลัมน์
├── src/types.ts             type + การสร้างรหัส · tsc strict ผ่าน
├── src/coupon.service.ts    ชั้น ADMIT ของทั้งสอง endpoint
├── tests/acceptance.sql     23 ข้อรับประกัน · PASS 23 FAIL 0
└── diagrams/                sequence · ER · state
```

**23** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **12** ตารางที่รันจริง · **28** index · **4** trigger · **4** ฟังก์ชัน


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
    participant P as projector

    rect rgb(248,249,250)
    Note over C,D: สร้างประเภทคูปอง
    C->>+A: POST /v1/coupon-types · { name, faceValue, totalSupply, expiresAt }
    A->>+D: BEGIN
    A->>D: INSERT idempotency_key ON CONFLICT DO NOTHING
    A->>D: INSERT coupon_type · status REQUESTED
    Note right of D: trigger เช็คว่าร้าน ACTIVE<br/>uq_coupon_type_name ชนแล้ว 409
    A->>D: INSERT operation COUPON_TYPE_CREATE + step + outbox
    D-->>-A: COMMIT
    A-->>-C: 202 { couponTypeId, status REQUESTED }
    end

    W->>+N: factory.createCouponType(faceValue, totalSupply, expiresAt)
    N-->>-W: tx_hash
    P->>D: INSERT coupon_type_chain · UPDATE coupon_type → LIVE

    rect rgb(248,249,250)
    Note over C,D: ออกรหัสเป็นชุด · plaintext ออกจากระบบครั้งเดียว
    C->>+A: POST /v1/coupon-types/id/codes · { quantity: 3 }
    A->>+D: BEGIN
    A->>D: INSERT idempotency_key
    A->>D: SELECT coupon_type · ต้อง LIVE และยังไม่หมดอายุ
    A->>D: INSERT operation COUPON_ISSUE + issue_batch
    A->>D: INSERT operation_step ตามจำนวน · step ละไม่เกิน 500 ใบ
    loop ทีละใบ
        A->>A: plaintext = generateCode() จาก CSPRNG
        A->>A: code_hash = sha256(plaintext)
        A->>A: code_ref = sha256(id) · ไม่ใช่ของ plaintext
        A->>D: INSERT coupon_code (code_hash, code_ref)
        Note right of D: trigger ตรวจว่า code_ref = sha256(id)<br/>และตรวจโควตาใต้ advisory lock
    end
    A->>D: INSERT outbox · payload ไม่มีรหัส
    A->>D: UPDATE idempotency_key · response_body ไม่มีรหัส
    D-->>-A: COMMIT
    A-->>-C: 202 { codes[] } + คำเตือนว่าจะไม่ส่งอีก
    Note right of A: plaintext อยู่ในหน่วยความจำ<br/>ของ request นี้เท่านั้น
    end

    Note over W,N: mint บน chain · ใช้ code_ref ที่คำนวณจาก id ได้เอง
    W->>+D: claim outbox FOR UPDATE SKIP LOCKED
    D-->>-W: operation + batch
    W->>D: SELECT coupon_code.id ของ batch นี้
    W->>W: code_ref = sha256(id) · ไม่ต้องรู้ plaintext
    W->>D: UPDATE step SET raw_tx nonce · COMMIT ก่อน broadcast
    W->>+N: mintCoupon(chainTypeId, code_ref[])
    N-->>-W: tx_hash

    Note over P,D: PROJECT
    P->>+D: chain_event WHERE applied_at IS NULL
    D-->>-P: CouponMinted · code_ref
    P->>D: จับคู่ code_ref กลับไปหา coupon_code
    Note right of P: จับคู่ได้เพราะ code_ref มาจาก id<br/>ถ้ามาจาก plaintext จะจับคู่ไม่ได้เลย
    P->>D: operation → FINALIZED

    Note over C,A: ลูกค้ายื่นรหัสมาใช้
    C->>+A: ยื่น plaintext
    A->>D: SELECT coupon_code WHERE code_hash = sha256(plaintext)
    A-->>-C: เจอใบไหน สถานะอะไร
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    MERCHANT        ||--o{ COUPON_TYPE : "สร้างประเภทคูปอง"
    COUPON_TYPE     ||--o| COUPON_TYPE_CHAIN : "มีได้เมื่อ deploy เสร็จ"
    COUPON_TYPE     ||--o{ COUPON_CODE : "ออกได้ไม่เกิน total_supply"
    COUPON_TYPE     ||--o{ ISSUE_BATCH : "ออกเป็นชุด"
    ISSUE_BATCH     ||--o{ COUPON_CODE : "ชุดละหลายใบ"
    IDEMPOTENCY_KEY ||--o| OPERATION : "ชี้ไปที่"
    OPERATION       ||--o{ OPERATION_STEP : "step ละไม่เกิน 500 ใบ"
    OPERATION       ||--|| OUTBOX : "ปลุก worker"
    OPERATION       ||--o| ISSUE_BATCH : "งานที่ทำให้ชุดนี้"
    SIGNER          ||--o{ OPERATION_STEP : "เซ็นให้"

    COUPON_TYPE {
        text id PK
        text merchant_id FK
        text name UK "ซ้ำในร้านไม่ได้ ถ้ายังไม่ FAILED"
        numeric face_value "78,0 · base units"
        int total_supply "ประกาศแล้วเปลี่ยนไม่ได้"
        enum status "REQUESTED LIVE FAILED RETIRED"
        timestamptz expires_at "ต้องหลัง created_at"
    }
    COUPON_TYPE_CHAIN {
        text coupon_type_id PK
        bytea contract_address UK "แก้ไม่ได้หลังเขียน"
        numeric chain_type_id UK "78,0"
        bigint deployed_block
    }
    COUPON_CODE {
        text id PK
        text coupon_type_id FK
        bytea code_hash UK "sha256(plaintext) · ใช้ค้นหา"
        bytea code_ref UK "sha256(id) · ส่งขึ้น chain"
        enum state "ISSUED HELD REDEEMED EXPIRED VOIDED"
        enum holder_kind "ต้องมาคู่กับ holder_id"
        text holder_id
        text issue_batch_id FK
    }
    ISSUE_BATCH {
        text id PK
        text coupon_type_id FK
        text operation_id FK
        int quantity "1 ถึง 10000"
    }
    OPERATION {
        text id PK
        enum kind "COUPON_TYPE_CREATE COUPON_ISSUE"
        enum status "PENDING..FINALIZED"
        text subject_id UK "coupon_type_id · กัน deploy ซ้อน"
        jsonb payload "ไม่มีรหัสอยู่ในนี้"
    }
    OPERATION_STEP {
        text id PK
        text operation_id FK
        int step_index UK
        int mint_count "ไม่เกิน 500"
        bigint nonce UK
        bytea raw_tx "COMMIT ก่อน broadcast"
        bytea tx_hash UK
    }
    OUTBOX {
        text id PK
        text operation_id FK
        text topic "coupon.issue.v1"
        timestamptz sent_at
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction LR
    [*] --> ISSUED : ออกรหัส · plaintext ส่งออกครั้งเดียว
    ISSUED --> HELD : แจกหรือขายให้ผู้ถือ
    ISSUED --> VOIDED : ร้านยกเลิกก่อนแจก
    HELD --> REDEEMED : ใช้แล้ว · ดู FEAT-11
    ISSUED --> EXPIRED : เลยวันหมดอายุของประเภท
    HELD --> EXPIRED : เลยวันหมดอายุของประเภท
    VOIDED --> [*]
    REDEEMED --> [*]
    EXPIRED --> [*]
    note right of VOIDED
        ปล่อยโควตาคืน
        ร้านออกใบใหม่แทนได้
        trigger นับเฉพาะใบที่ไม่ใช่ VOIDED
    end note
    note right of HELD
        ต้องมีทั้ง holder_kind และ holder_id
        CHECK บังคับว่าใส่อย่างเดียวไม่ได้
    end note
```

## เรื่องสำคัญที่สุด · รหัสคูปองไม่เคยถูกเก็บลงฐานข้อมูล

| สิ่งที่เก็บ | คืออะไร | ใช้ทำอะไร |
|---|---|---|
| `code_hash` | `sha256(plaintext)` | ค้นหาตอนลูกค้ายื่นรหัสมา |
| `code_ref` | `sha256(id)` | ส่งขึ้น chain |
| plaintext | **ไม่เก็บ** | คืนครั้งเดียวตอนออก |

plaintext อยู่ในตัวแปรของ request นั้นแล้วออกไปกับ response ครั้งเดียว
ไม่มีที่ไหนในระบบเก็บไว้ — ไม่ใช่แค่ไม่ใส่ตาราง แต่รวมถึง

```ts
payload: { couponTypeId, quantity }     // operation · ไม่มีรหัส
payload: { batchId, couponTypeId }      // outbox · ไม่มีรหัส
responseBody: { ..., codes: [] }        // idempotency replay · ไม่มีรหัส
```

ถ้าใส่ลง `operation.payload` มันจะไปโผล่ใน log · ถ้าใส่ลง `responseBody`
การ retry ด้วย Idempotency-Key เดิมจะส่งรหัสออกไปอีกครั้ง ซึ่งขัดกับ "ส่งครั้งเดียว"

**T10 ตรวจโครงสร้างตาราง** ว่าไม่มีคอลัมน์ไหนใน `coupon_code` ที่ชื่อสื่อถึงรหัส
นอกจาก `code_hash` กับ `code_ref`


## ทำไม code_ref ไม่ใช่ hash ของ plaintext

เหตุผลไม่ใช่เรื่องความลับ (plaintext มี entropy 60 บิต brute force ไม่คุ้มอยู่แล้ว)
เหตุผลคือ **ใครคำนวณค่านี้ได้บ้าง**

```
api        เห็น plaintext       ตอนออกรหัสเท่านั้น
worker     ไม่เคยเห็น plaintext
indexer    ไม่เคยเห็น plaintext
projector  ไม่เคยเห็น plaintext
```

ถ้า `code_ref` มาจาก plaintext · worker จะสร้าง tx ไม่ได้ และ projector
จะจับคู่ event บน chain กลับมาหาแถวในฐานข้อมูลไม่ได้

ใช้ `sha256(id)` แทน → ทุกฝ่ายคำนวณค่าเดียวกันได้จาก `id` ที่ทุกคนเห็นอยู่แล้ว

```sql
CREATE TRIGGER trg_code_ref_derived BEFORE INSERT OR UPDATE ON coupon_code ...
  IF NEW.code_ref <> sha256(convert_to(NEW.id, 'UTF8')) THEN RAISE ...
```

**ตรวจข้ามภาษาแล้ว** — `codeRefOf()` ใน TypeScript ให้ผลตรงกับ
`sha256(convert_to(id,'UTF8'))` ใน SQL ทุกกรณีที่ทดสอบ รวมถึง id ที่มีอักษรไทย

```
cc_a1b2c3d4e5f6   ตรงกัน
cc_ทดสอบ          ตรงกัน
cc_zzz            ตรงกัน
```


## โควตาตัดสินด้วย trigger ไม่ใช่ SELECT มานับก่อน

```sql
PERFORM pg_advisory_xact_lock(hashtextextended(NEW.coupon_type_id, 1));
SELECT count(*) INTO v_issued FROM coupon_code
 WHERE coupon_type_id = NEW.coupon_type_id AND state <> 'VOIDED';
IF v_issued >= v_supply THEN RAISE ...
```

`SELECT count(*)` แล้วค่อย `INSERT` ในโค้ด จะมีช่องให้คำขออื่นแทรกเสมอ
trigger ล็อกเฉพาะประเภทนั้นจนจบ transaction จึงนับได้ถูกต้องโดยไม่กันประเภทอื่น

**`VOIDED` ปล่อยโควตาคืน** — `state <> 'VOIDED'` ใน trigger ทำให้ร้านที่ยกเลิก
ใบหนึ่งออกใบใหม่แทนได้ โดยไม่ต้องลบแถว ประวัติยังอยู่ครบ

```
T7  ออกครบ 3 ใบตาม supply · ใบที่ 4 → ถูกปฏิเสธ
T8  ยกเลิกใบหนึ่งแล้วออกใบใหม่ได้
T21 invariant · ไม่มีประเภทไหนที่ออกเกิน supply
```


## การสร้างรหัส

```ts
const ALPHABET = '0123456789ABCDEFGHJKMNPQRSTVWXYZ'   // ไม่มี I L O U
```

Crockford base32 · ตัด `I` `L` `O` `U` ออกเพราะคนอ่านสับสนกับ `1` `0`
12 ตัวอักษร = 60 บิตของ entropy ต่อหนึ่งรหัส

ใช้ rejection sampling แทน `% 32` ตรงๆ เพื่อไม่ให้ตัวอักษรบางตัวมีโอกาสออกมากกว่าตัวอื่น
(กรณีนี้ 256 หารด้วย 32 ลงตัวพอดี แต่เขียนให้ชัดไว้ ถ้าวันหนึ่งเปลี่ยน alphabet จะไม่พลาด)

รหัสชนกันถูกจับด้วย `uq_code_hash` ที่ unique **ทั้งระบบ** ไม่ใช่แค่ในประเภทเดียวกัน
— ลูกค้ายื่นรหัสมาโดยไม่บอกว่าเป็นของประเภทไหน ระบบต้องหาเจอจากรหัสอย่างเดียว


## ทำไม 202 ไม่ใช่ 201

ทั้งสอง endpoint คืน `202` เพราะทั้งคู่ต้องจบบน chain

แต่ **การออกรหัสคืนข้อมูลที่มีค่าจริงมาแล้วใน `202`** นั่นคือตัวรหัส
ซึ่งใช้ได้ทันทีในระดับฐานข้อมูล · ส่วน `mintCoupon` บน chain คือการทำให้
คูปองพวกนั้นมีตัวตนบน chain เพื่อซื้อขายต่อได้ (FEAT-12)


## สิ่งที่ feature นี้แก้จากระบบเดิม

| ปัญหาเดิม | แก้ด้วย |
|---|---|
| F3 · `contract.redeem(typeId, amount)` burn ตามประเภทและจำนวน chain ไม่รู้ว่าใบไหนถูกใช้ | `code_ref` ต่อใบ ส่งขึ้น chain ตั้งแต่ตอน mint · projector จับคู่กลับได้ |

ข้อนี้คือสิ่งที่ทำให้ FEAT-11 (redeem) มี projection ที่ replay ได้
ถ้าไม่มี `code_ref` ต่อใบ การ rebuild จะบอกไม่ได้ว่าใบไหนถูกใช้ไปแล้ว


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

| กฎ | บังคับด้วย |
|---|---|
| `code_ref` ต้องเท่ากับ `sha256(id)` เสมอ | trigger `trg_code_ref_derived` |
| ออกรหัสเกิน `total_supply` ไม่ได้ | trigger `trg_issue_within_supply` + advisory lock |
| ร้านที่ยังไม่ `ACTIVE` สร้างประเภทไม่ได้ | trigger `trg_coupon_type_merchant_active` |
| ค่าที่มาจาก chain แก้ไม่ได้หลังเขียน | trigger `trg_coupon_chain_immutable` |
| รหัสซ้ำกันทั้งระบบไม่ได้ | `uq_code_hash` · `uq_code_ref` |
| ชื่อประเภทซ้ำในร้านเดียวไม่ได้ | `uq_coupon_type_name` (ยกเว้น `FAILED`) |
| `HELD` ต้องมีผู้ถือ | `CHECK (state <> 'HELD' OR holder_id IS NOT NULL)` |
| ผู้ถือต้องระบุทั้งชนิดและรหัส | `CHECK ((holder_kind IS NULL) = (holder_id IS NULL))` |
| `REDEEMED` ต้องมีเวลาที่ใช้ | `CHECK ((state = 'REDEEMED') = (redeemed_at IS NOT NULL))` |
| วันหมดอายุต้องหลังวันสร้าง | `ck_coupon_type_expiry` |
| step ละไม่เกิน 500 ใบ | `CHECK (mint_count BETWEEN 1 AND 500)` |


### ตารางที่ pack นี้สร้าง

`merchant` `signer` `coupon_type` `coupon_type_chain` `coupon_code` `issue_batch` `idempotency_key` `operation` `operation_step` `outbox` `operation_event` `chain_event`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `POST` | `/v1/coupon-types` | สร้างประเภทคูปอง | ต้องมี |
| `GET` | `/v1/coupon-types` | ดูประเภทคูปองทั้งหมดของร้าน | — |
| `POST` | `/v1/coupon-types/{couponTypeId}/codes` | ออกรหัสคูปองเป็นชุด | ต้องมี |
| `GET` | `/v1/operations/{operationId}` | ดูสถานะงาน | ต้องมี |

## Acceptance criteria · 23 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | ออกคูปองซ้ำด้วย key เดิม → แถวที่สองได้ 0 rows | PASS |
| `T2` | ร้านที่ status ยังไม่ ACTIVE สร้างประเภทคูปองไม่ได้ | PASS |
| `T3` | ชื่อประเภทคูปองซ้ำในร้านเดียว → ถูกปฏิเสธ | PASS |
| `T4` | deploy ล้มแล้วใช้ชื่อเดิมสร้างใหม่ได้ | PASS |
| `T5` | วันหมดอายุก่อนวันสร้าง หรือ supply เป็น 0 → ถูกปฏิเสธ | PASS |
| `T6` | code_ref ที่ไม่ใช่ sha256(id) → ถูกปฏิเสธ | PASS |
| `T7` | ออกครบ 3 ใบตาม supply · ใบที่ 4 → ถูกปฏิเสธ | PASS |
| `T8` | ยกเลิกใบหนึ่งแล้วออกใบใหม่ได้ · VOIDED ปล่อยโควตาคืน | PASS |
| `T9` | รหัสชนกันข้ามประเภทคูปอง (code_hash ซ้ำทั้งระบบ) → ถูกปฏิเสธ | PASS |
| `T10` | coupon_code ไม่มีคอลัมน์เก็บรหัสแบบ plaintext เลย | PASS |
| `T11` | HELD โดยไม่มีผู้ถือ หรือ REDEEMED โดยไม่มีเวลา → ถูกปฏิเสธ | PASS |
| `T12` | ใส่ holder_kind โดยไม่ใส่ holder_id → ถูกปฏิเสธ | PASS |
| `T13` | แก้ chain_type_id ของประเภทที่ deploy แล้ว → ถูกปฏิเสธ | PASS |
| `T14` | contract address + chain_type_id ซ้ำ → ถูกปฏิเสธ | PASS |
| `T15` | สั่ง deploy ประเภทคูปองเดิมซ้อนกัน → ถูกปฏิเสธ | PASS |
| `T16` | mint 1200 ใบ = 3 step · step ที่เกิน 500 → ถูกปฏิเสธ | PASS |
| `T17` | เปลี่ยน step เป็น SUBMITTED โดยไม่มี raw_tx → ถูกปฏิเสธ | PASS |
| `T18` | ใช้ nonce เดิมของ signer ตัวเดิมซ้ำ → ถูกปฏิเสธ | PASS |
| `T19` | เก็บ face_value เป็น uint256 สูงสุดได้ครบทุกหลัก | PASS |
| `T20` | ไม่มีประเภทคูปองที่ LIVE แต่ยังไม่มี contract | PASS |
| `T21` | ไม่มีประเภทไหนที่ออกรหัสเกิน supply ที่ประกาศไว้ | PASS |
| `T22` | ไม่มี operation ที่ไม่มีใครมาทำ (orphan = 0) | PASS |
| `T23` | อ่าน log ช่วงเดิมซ้ำ → chain_event ไม่เกิดแถวซ้ำ | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### ยังไม่ได้ทำในชุดนี้

1. **worker** — มีชั้น ADMIT · การเซ็นและ broadcast ยังไม่มีโค้ด
2. **ABI ของ contract** — `createCouponType(...)` และ `mintCoupon(chainTypeId, codeRef[])`
เป็นข้อกำหนดที่ contract ต้องมี ยังไม่มีของจริง (RFD 11 Q2)
3. **การแจกคูปองให้ลูกค้า** — `ISSUED → HELD` ยังไม่มี endpoint
4. **`RETIRED`** — enum มีแล้ว ยังไม่มี endpoint
5. **การหมดอายุอัตโนมัติ** — `EXPIRED` ควรเป็นค่าที่คำนวณตอน query เหมือน FEAT-06
ไม่ใช่สถานะที่ต้องมีใครไปเขียน · ยังไม่ได้ทำให้เป็นแบบนั้น
6. **unit test ฝั่ง TypeScript** — มีแต่ test ระดับ schema


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0601](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0601) | ยืนยัน schema และ acceptance ของ FEAT-07 บน schema รวม | [EP-06](Roadmap) | [8](Sprint-Plan) | 5 |
| [BE-0602](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0602) | POST /v1/coupon-types สร้างประเภทคูปอง | [EP-06](Roadmap) | [8](Sprint-Plan) | 3 |
| [BE-0603](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0603) | POST codes ออกรหัสคูปองเป็นชุด | [EP-06](Roadmap) | [9](Sprint-Plan) | 8 |
| [BE-0604](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0604) | worker และ projector ของคูปอง | [EP-06](Roadmap) | [9](Sprint-Plan) | 5 |
| [BE-0605](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0605) | แจกคูปองให้ลูกค้า ISSUED ไปเป็น HELD | [EP-06](Roadmap) | [9](Sprint-Plan) | 5 |
| [BE-0606](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0606) | ทำให้ EXPIRED เป็นค่าที่คำนวณตอน query | [EP-06](Roadmap) | [9](Sprint-Plan) | 5 |
| [BE-0691](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0691) | ปิดช่องว่าง: RETIRED | [EP-06](Roadmap) | [9](Sprint-Plan) | 3 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
# 1 · สร้างฐานข้อมูล
createdb feat07
psql -d feat07 -v ON_ERROR_STOP=1 -f db/migration.sql

# 2 · พิสูจน์ว่า schema ให้สิ่งที่ RFD สัญญาไว้จริง
psql -d feat07 -f tests/acceptance.sql
#    ทุกแถวต้อง PASS · รันซ้ำกี่รอบก็ได้ ไม่ทิ้งข้อมูลไว้

# 3 · entity
export DATABASE_URL="postgresql://localhost/feat07"
npx prisma generate --schema db/schema.prisma
rm -rf typings/                 # ลบ stub ทิ้งหลัง generate

# 4 · type check
npx tsc -p tsconfig.json
```


## อ้างอิง

| เอกสาร | ส่วนที่เกี่ยวข้อง |
|---|---|
| RFD 2 | Write Path · R1 R2 D1 D4 D9 |
| RFD 3 | Idempotency · D1 |
| RFD 11 | Coupon Lifecycle · §3.2 state machine · **§3.3 `code_hash` กับ `code_ref`** |
| RFD 14 | Money · `face_value` เป็น base units |
| FEAT-01 | ร้านต้อง `ACTIVE` ก่อน |
| FEAT-11 | redeem ใช้ `code_hash` ค้นหา และ `code_ref` จับคู่ event |
| `data-model-v1` | Group A · Group B |



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
