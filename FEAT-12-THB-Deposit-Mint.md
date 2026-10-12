# FEAT-12 · THB Deposit & Mint

> เงินและระบบ · 16 ตาราง · 34 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 16 | 38 | 9 | 12 | **34** ผ่านทั้งหมด | 4 | 2 |

### FEAT-12 · THB Deposit & Mint

เงินบาทจริงเข้ามา แล้ว THB บน chain ถูกสร้างขึ้นเท่ากันพอดี

```
pack12/
├── db/
│   ├── migration.sql       16 ตาราง · 38 index · 9 trigger (2 ตัว deferred)
│   └── schema.prisma       ตรวจแล้วตรงกัน 16/16 ตาราง 10/10 enum
├── api/
│   └── openapi.yaml        OpenAPI 3.1 · 4 path · 14 schema
├── src/
│   ├── types.ts            การแปลงหน่วยเงินและกฎทั้งหมด
│   └── deposit.service.ts  ฝาก · webhook · mint · ตีกลับ
├── tests/
│   ├── acceptance.sql      34 ข้อรับประกัน
│   └── last-run.txt         ผลรันจริง
└── diagrams/
    ├── sequence.{mmd,svg}  ตั้งแต่กดฝากถึง THB เข้าบัญชี และการตีกลับ
    ├── er.{mmd,svg}        ความสัมพันธ์ของ 16 ตาราง
    └── state.{mmd,svg}     วงจรชีวิตของการฝากหนึ่งรายการ
```

**34** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **16** ตารางที่รันจริง · **38** index · **9** trigger · **12** ฟังก์ชัน


## แผนภาพ

เขียนด้วย Mermaid · GitHub เรนเดอร์ให้เอง แก้ข้อความในนี้ได้ตรงๆ ไม่ต้องวาดใหม่

### เส้นทางของหนึ่งคำขอ

```mermaid
sequenceDiagram
    autonumber
    actor Cus as ลูกค้า
    participant Api as api
    participant Psp as ผู้ให้บริการชำระเงิน
    participant Db as postgres
    participant Wrk as worker
    participant Ch as chain
    participant Idx as indexer

    Note over Cus,Idx: เงินบาทจริงเข้ามาก่อน · THB เกิดขึ้นทีหลัง

    Cus->>Api: POST /v1/deposits · amountSatang
    Api->>Db: BEGIN
    Note over Api,Db: R1 · INSERT idempotency_key ON CONFLICT DO NOTHING
    Api->>Db: INSERT thb_deposit · PENDING_PAYMENT
    Note right of Db: trg_deposit_amount_exact<br/>สตางค์ x 10^16 = base units<br/>ไม่เชื่อโค้ดฝ่ายเดียว
    Api->>Db: COMMIT
    Api-->>Cus: 201 paymentUrl · ยังไม่มี THB เกิดขึ้น

    Cus->>Psp: จ่ายเงินบาทจริง

    Note over Cus,Idx: ---- ผู้ให้บริการแจ้งผล ----

    Psp->>Api: POST /v1/webhooks/psp/omise<br/>X-Signature · body ดิบ

    rect rgb(252,246,232)
        Note over Api,Db: ลำดับนี้สำคัญ
        Note right of Api: 1 ตรวจ HMAC จาก body ดิบ ก่อน parse<br/>parse แล้ว serialize ใหม่ = byte คนละชุด<br/>เทียบด้วย timingSafeEqual
        Api->>Db: INSERT psp_webhook (เขียนทั้งที่ลายเซ็นไม่ผ่าน)
        Note right of Db: provider_event_id UNIQUE<br/>นี่คือ idempotency ตัวจริง<br/>ผู้ให้บริการเลือกคีย์ ไม่ใช่เรา<br/>ix_psp_unprocessed กรองแถวที่ไม่ผ่านออกจากคิว
    end

    alt ลายเซ็นผ่าน และยอดตรง
        Api->>Db: UPDATE thb_deposit CONFIRMED
        Api-->>Psp: 200 received
    else ยอดไม่ตรงกับที่บันทึกไว้
        Note right of Api: ไม่แก้ยอดตาม<br/>บันทึกว่าไม่ตรงแล้วรอคนตรวจ<br/>ยืนยันแล้วแก้ยอดไม่ได้อยู่แล้ว
        Api-->>Psp: 200 received
    else ลายเซ็นไม่ผ่าน
        Note right of Db: แถวยังถูกบันทึก<br/>ทิ้งเงียบๆ แปลว่ามีคนลองยิงแล้วไม่มีใครรู้
        Api-->>Psp: 401
    end

    Note over Cus,Idx: ---- สั่ง mint ----

    Wrk->>Db: หาการฝากที่ CONFIRMED แต่ยังไม่ mint
    Wrk->>Db: INSERT operation THB_MINT
    Wrk->>Db: INSERT thb_mint

    rect rgb(252,240,238)
        Note over Wrk,Db: F4 · จุดที่ระบบเดิมเสก THB ขึ้นมา
        Note right of Db: trg_mint_requires_confirmed_deposit<br/>1 การฝากต้อง CONFIRMED<br/>2 ยอดต้องตรงพอดี<br/>3 ปลายทางต้องเป็นเจ้าของการฝาก<br/><br/>primary key บน deposit_id<br/>mint ซ้ำไม่ได้
    end

    Wrk->>Db: UPDATE step 1 SET raw_tx · COMMIT
    Note right of Wrk: R2 · raw_tx commit ก่อน broadcast<br/>mint = หนึ่ง step ไม่ใช่สองหรือสาม
    Wrk->>Ch: mintTHB(to, amount)

    Ch-->>Idx: event Transfer จาก address ศูนย์
    Idx->>Db: INSERT chain_event

    rect rgb(238,248,240)
        Note over Idx,Db: ledger สองแถว รวมได้ศูนย์
        Idx->>Db: INSERT ledger_entry · ปลายทาง +amount
        Idx->>Db: INSERT ledger_entry · ISSUANCE −amount
        Note right of Db: trg_issuance_only_from_mint<br/>แถว ISSUANCE ต้องมาจาก kind = THB_MINT<br/>ที่อื่นแตะไม่ได้เลย
        Idx->>Db: UPDATE thb_balance ทั้งสองบัญชี
        Idx->>Db: UPDATE thb_deposit MINTED
        Idx->>Db: COMMIT
        Note right of Db: ตอน COMMIT<br/>trg_ledger_balanced · รวมได้ศูนย์ไหม<br/>trg_balance_matches_ledger · ยอดตรง ledger ไหม
    end

    Note over Cus,Idx: ---- ถูกตีกลับทีหลัง ----

    Psp->>Api: charge.reverse
    Api->>Db: อ่าน f_available_thb ของเจ้าของ

    alt ยอดที่ใช้ได้ยังพอ
        Api->>Db: INSERT deposit_reversal · BURNED
        Api->>Db: ledger สองแถว ทิศทางกลับกัน
        Note right of Db: เผา THB คืน · ledger ยังสมดุล
    else ยอดไม่พอ · ใช้ซื้อของไปแล้ว
        Api->>Db: INSERT deposit_reversal · MANUAL_REVIEW
        Note right of Db: ไม่แตะยอดเลย · ไม่แต่งตัวเลข<br/>trg_reversal_outcome_matches_balance<br/>ปฏิเสธถ้าอ้างผลลัพธ์ไม่ตรงกับยอดจริง<br/>ทั้งสองทิศทาง
    end
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    psp_webhook ||--o{ thb_deposit : "ยืนยันด้วย"
    psp_webhook ||--o{ deposit_reversal : "แจ้งตีกลับด้วย"
    thb_deposit ||--o| thb_mint : "mint ครั้งเดียว"
    thb_deposit ||--o| deposit_reversal : "ตีกลับครั้งเดียว"

    operation ||--o| thb_mint : "งานที่สร้าง THB"
    operation ||--o{ deposit_reversal : "งานที่เผาคืน"
    operation ||--o{ ledger_entry : "การเคลื่อนเงิน · รวมได้ศูนย์"
    operation ||--o{ operation_step : "หนึ่งขั้น"
    operation ||--o{ outbox : "commit พร้อมกัน"
    operation ||--o{ reservation : "เงินที่กันไว้"
    operation ||--o{ operation_event : "ทุก transition"
    operation ||--o| idempotency_key : "คำตอบที่เก็บไว้"
    operation ||--o{ chain_event : "event ที่ตรงกัน"
    chain_event ||--o{ thb_mint : "event ที่ยืนยันการ mint"
    signer ||--o{ operation_step : "เซ็น"

    merchant {
        text id PK
        merchant_status status
    }

    customer {
        text id PK
    }

    psp_webhook {
        text id PK
        text provider
        text provider_event_id "UNIQUE กับ provider · idempotency ตัวจริง"
        bytea raw_body "แก้ไม่ได้ · เป็นหลักฐาน"
        text signature "HMAC · ตรวจจาก body ดิบ"
        boolean signature_ok "ไม่ผ่านก็ยังบันทึก แต่ไม่เข้าคิวงาน"
        timestamptz processed_at "ช่องเดียวที่แก้ได้"
    }

    thb_deposit {
        text id PK
        holder_kind holder_kind
        text holder_id
        text provider_ref "UNIQUE กับ provider · ผู้ให้บริการเลือกค่านี้"
        bigint amount_satang "หน่วยเงินบาทจริง 1 ส่วน 100"
        numeric amount_base "หน่วยบน chain · สตางค์ คูณ 10 ยกกำลัง 16"
        deposit_status status "ข้ามขั้นไม่ได้"
        text webhook_id FK "ยืนยันแล้วต้องมี · ยืนยันเองลอยๆ ไม่ได้"
        timestamptz confirmed_at
        timestamptz minted_at
    }

    thb_mint {
        text deposit_id PK "คีย์เป็น deposit_id · mint ได้ครั้งเดียว"
        text operation_id FK "UNIQUE"
        numeric amount_base "ต้องเท่ากับยอดที่ฝากพอดี"
        ledger_account to_account "ต้องเป็นเจ้าของการฝาก"
        text to_account_id
        bytea tx_hash
        bigint minted_block
    }

    deposit_reversal {
        text id PK
        text deposit_id FK "UNIQUE · ตีกลับได้ครั้งเดียว"
        numeric amount_base
        numeric available_at_reversal "ยอดที่ใช้ได้ตอนนั้น · บันทึกไว้"
        reversal_outcome outcome "ต้องตรงกับยอดข้างบน · เลือกเองไม่ได้"
        text note
    }

    thb_balance {
        ledger_account account PK
        text account_id PK
        numeric amount "ติดลบได้เฉพาะ ISSUANCE"
    }

    ledger_entry {
        text id PK
        text operation_id FK "ผลรวมต่อ operation ต้องเป็นศูนย์"
        integer entry_seq "UNIQUE กับ operation_id"
        ledger_account account "ISSUANCE ได้จาก THB_MINT เท่านั้น"
        text account_id
        numeric amount "ลบคือออก บวกคือเข้า · ศูนย์ไม่ยอมรับ"
    }

    idempotency_key {
        text id PK
        text scope "UNIQUE กับ key"
        bytea fingerprint "hash ตรงๆ · ห้าม HMAC (IK-23)"
        jsonb response_body
    }

    operation {
        text id PK
        text actor_scope "system:minter หรือ system:psp"
        operation_kind kind "THB_MINT"
        operation_status status "uq_mint_inflight กันงานซ้อน"
        text subject_id "deposit ที่เกี่ยวข้อง"
    }

    operation_step {
        text id PK
        integer step_index "1 เท่านั้น"
        text name "mintTHB"
        bytea raw_tx "R2 · commit ก่อน broadcast"
        bytea tx_hash "UNIQUE"
        step_status status
    }

    reservation {
        text id PK
        reservation_subject subject_type "THB_BALANCE"
        text subject_id
        numeric amount "f_available_thb ใช้คำนวณยอดที่เผาได้"
        timestamptz released_at
    }

    outbox {
        text id PK
        text topic "thb.mint.v1"
        timestamptz sent_at
    }

    operation_event {
        text id PK
        operation_status to_status
        actor_type actor
    }

    signer {
        bytea address PK
        text key_ref "KMS · ไม่มี private key ในฐานข้อมูล"
    }

    chain_event {
        text id PK
        bytea tx_hash "UNIQUE กับ log_index"
        integer log_index
        bytea block_hash
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction TB

    [*] --> PENDING_PAYMENT : สร้างรายการฝาก

    note right of PENDING_PAYMENT
        ยังไม่มี THB เกิดขึ้น
        mint จากสถานะนี้ = F4
        ถูกปิดที่ trigger
    end note

    PENDING_PAYMENT --> FAILED : จ่ายไม่สำเร็จ
    PENDING_PAYMENT --> EXPIRED : หมดเวลารอจ่าย
    PENDING_PAYMENT --> CONFIRMED : webhook ยืนยัน · ลายเซ็นผ่าน · ยอดตรง

    note right of CONFIRMED
        เงินบาทเข้าแล้ว
        สถานะเดียวที่ mint ได้
        และต้องมี webhook_id อ้างอิง
    end note

    CONFIRMED --> MINTED : mintTHB FINALIZED
    MINTED --> REVERSED : ถูกตีกลับ

    note right of MINTED
        ledger สองแถว รวมได้ศูนย์
        ปลายทาง บวก · ISSUANCE ลบ
        กลับไป CONFIRMED ไม่ได้
    end note

    note left of REVERSED
        ยอดที่ใช้ได้พอ → เผาคืน
        ยอดไม่พอ → MANUAL_REVIEW
        ผลลัพธ์คำนวณจากยอดจริง
        เลือกเองไม่ได้ทั้งสองทาง
    end note

    FAILED --> [*]
    EXPIRED --> [*]
    REVERSED --> [*]
```

## คำถามของ feature นี้

ไม่ใช่ "mint อย่างไร" แต่เป็น **"อะไรทำให้การ mint ครั้งหนึ่งถูกต้อง"**

`F4` — `autoMintIfNeeded` ของระบบเดิมเสก THB ด้วย admin key เมื่อยอดไม่พอ
ไม่มีเงินบาทจริงอยู่เบื้องหลัง และไม่มีใครรู้ว่าเสกไปเท่าไร

คำตอบที่นี่คือ trigger หนึ่งตัวที่ตรวจสามข้อในสเตตเมนต์เดียว

```
trg_mint_requires_confirmed_deposit
  1  การฝากต้องอยู่สถานะ CONFIRMED          ← มีเงินบาทเข้ามาจริง
  2  ยอด mint ต้องเท่ากับยอดที่ฝากพอดี         ← ไม่มีส่วนต่างให้เสก
  3  ปลายทางต้องเป็นเจ้าของการฝากนั้น          ← เงินของใครก็ของคนนั้น
```

และ `thb_mint` มี primary key เป็น `deposit_id` — การฝากหนึ่งรายการ mint ได้ครั้งเดียว
ไม่ต้องเขียน trigger เพิ่ม ไม่ต้องสร้าง index เพิ่ม


## ISSUANCE ขยับได้ที่นี่เท่านั้น

`FEAT-10` ตั้งกฎว่าค่าติดลบของบัญชี `ISSUANCE` เท่ากับ THB ที่หมุนอยู่ในระบบทั้งหมด
กฎนั้นจะไม่มีความหมายเลยถ้า feature อื่นแตะ `ISSUANCE` ได้

```sql
CREATE TRIGGER trg_issuance_only_from_mint
  BEFORE INSERT OR UPDATE ON ledger_entry ...
  -- แถวที่ account = ISSUANCE ต้องมาจาก operation ที่ kind = THB_MINT
```

ผลคือเส้นแบ่งที่ชัด

| งาน | ทำอะไรกับเงิน |
|---|---|
| ซื้อขาย โอน (FEAT-05 · FEAT-10) | **เคลื่อนย้าย** ระหว่างบัญชี · ผลรวมไม่เปลี่ยน |
| FEAT-12 | **สร้างและทำลาย** · และต้องมีเงินบาทจริงรองรับทุกครั้ง |

T16 ทดสอบตรงๆ — `LISTING_BUY` เขียนแถวที่แตะ `ISSUANCE` แล้วถูกปฏิเสธ


## เงินเข้าธนาคาร กับ THB ปรากฏบน chain เป็นสองเรื่อง

ระบบเดิมรวมสองเรื่องเป็นเรื่องเดียว — ต้องใช้เงินก็ mint เลย
ที่นี่เป็นสองตาราง สองสถานะ และข้ามขั้นไม่ได้

```
PENDING_PAYMENT → CONFIRMED → MINTED → REVERSED
                ↘ FAILED
                ↘ EXPIRED
```

`CONFIRMED` ต้องมี `webhook_id` อ้างอิง (`ck_dep_needs_webhook`) — ยืนยันเองลอยๆ ไม่ได้
ต้องมีคำพูดของผู้ให้บริการรองรับ


## Idempotency ของ feature นี้มาจากข้างนอก

ต่างจากทุก pack ที่ผ่านมา — ที่นี่เราไม่ได้เลือกคีย์ ผู้ให้บริการเลือก

| คีย์ | ใครเลือก | กันอะไร |
|---|---|---|
| `provider_event_id` | ผู้ให้บริการ | webhook ที่เขา retry |
| `provider_ref` | เรา ส่งให้เขา เขาส่งกลับ | การฝากซ้ำ |
| `Idempotency-Key` | client | `POST /v1/deposits` ที่ลูกค้าเรียก |

webhook ของผู้ให้บริการจะมาซ้ำแน่นอน — นั่นเป็นพฤติกรรมปกติของเขา ไม่ใช่ความผิดพลาด
`UNIQUE (provider, provider_event_id)` ทำให้มาซ้ำกี่รอบก็ประมวลผลครั้งเดียว


## ลายเซ็น webhook ใช้ HMAC และนั่นถูกต้อง

จุดที่อ่านผิดกันได้ง่าย — `L7` / `SPEC-001 [IK-23]` เขียนว่าห้ามใช้ salt / secret / HMAC

แต่ข้อนั้นพูดถึง **fingerprint ของ idempotency key** เท่านั้น
เพราะ fingerprint ต้องคำนวณซ้ำได้จากคำขอเดียวกัน โดยไม่ต้องรู้ความลับใด

ลายเซ็น webhook เป็นงานตรงกันข้าม — ต้องพิสูจน์ว่าผู้ส่งรู้ความลับ
HMAC คือเครื่องมือที่ถูกต้องสำหรับงานนั้น

**อ่าน `[IK-23]` กว้างเกินจะได้ webhook ที่ไม่ตรวจอะไรเลย** ซึ่งแย่กว่าเดิมมาก

สองรายละเอียดที่ตามมา

- ตรวจลายเซ็นจาก **body ดิบ** ก่อน parse · parse แล้ว serialize ใหม่ได้ byte คนละชุด และลายเซ็นจะไม่ตรง
- เทียบด้วย `timingSafeEqual` · การเทียบ string ธรรมดารั่วข้อมูลผ่านเวลา

##### webhook ที่ลายเซ็นไม่ผ่านก็ยังบันทึก

ทิ้งไปเงียบๆ แปลว่ามีคนลองยิงเข้ามาแล้วไม่มีใครรู้ — นั่นคือข้อมูลด้านความปลอดภัยที่หายไป

แถวถูกเขียนพร้อม `signature_ok = false` และ `ix_psp_unprocessed` กรองออกจากคิวงาน
ที่ระดับ schema ไม่ใช่ที่ระดับโค้ด

```sql
CREATE INDEX ix_psp_unprocessed ON psp_webhook (received_at)
  WHERE processed_at IS NULL AND signature_ok;
```


## รอยต่อระหว่างเงินบาทกับ chain

สองหน่วย ตัวคูณคงที่ `10^16`

```
1 สตางค์ = 10^16 base units
1 บาท    = 100 สตางค์ = 10^18 base units
```

นี่คือที่ที่บั๊กผิดหลักสิบยกกำลังอยู่ จึงไม่ปล่อยให้โค้ดคำนวณฝ่ายเดียว
`trg_deposit_amount_exact` คำนวณเองแล้วเทียบกับที่ส่งมา ทุกแถว ทุกครั้ง

`baseToSatang()` **โยน error เมื่อหารไม่ลงตัว** ไม่ปัดเศษ — ตัวเลขที่แปลงกลับไม่ได้
แปลว่ามันไม่ได้มาจากการฝากเงินบาท ซึ่งเป็นเรื่องผิดปกติที่ต้องรู้

##### ตรวจข้ามภาษาแล้ว

```
สตางค์      base units                   แสดงผล       ในช่วง
2000        20000000000000000000         20.00        ok
10050       100500000000000000000        100.50       ok
1           10000000000000000            0.01         out
99          990000000000000000           0.99         out
100         1000000000000000000          1.00         out
5000000     50000000000000000000000      50000.00     ok
123456789   1234567890000000000000000    1234567.89   out
```

TypeScript กับ `f_satang_to_base` ให้ผลเท่ากัน 7/7 เคส


## การตีกลับ · ส่วนที่ตอบยากที่สุด

เงินบาทถูกตีกลับ แต่ THB ถูก mint ไปแล้ว และอาจถูกใช้ซื้อของไปแล้ว
"ยกเลิก" ย้อนหลังไม่ได้ — ของที่ซื้อไปแล้วอยู่ในมือคนอื่น

| ยอดที่ใช้ได้ | ผล |
|---|---|
| ยังพอ | `BURNED` · เผา THB คืน · ledger สมดุล · จบ |
| ไม่พอ | `MANUAL_REVIEW` · ไม่แตะยอดเลย ไม่แต่งตัวเลข |

ทางที่ไม่เลือก และเหตุผล

| ทาง | ทำไมไม่เอา |
|---|---|
| ปล่อยยอดติดลบ | `ck_balance_sign` ไม่ยอม และยอดติดลบจะไหลไปทุกที่ที่อ่านยอด |
| เผาเท่าที่มี | ledger จะไม่สมดุล · ส่วนต่างหายไปเงียบๆ แบบ `F8` |
| เสกเงินมาเผา | คือ `F4` กลับหัว |

**ผลลัพธ์ไม่ใช่สิ่งที่โค้ดเลือก** — `available_at_reversal` บันทึกยอดที่ใช้ได้ตอนนั้นไว้
และ `trg_reversal_outcome_matches_balance` ปฏิเสธถ้า `outcome` ไม่ตรงกับยอดนั้น
**ทั้งสองทิศทาง**

- อ้าง `BURNED` ตอนยอดไม่พอ → `23514` (T22)
- อ้าง `MANUAL_REVIEW` ตอนยอดพอ → `23514` (T24)

ทิศทางที่สองสำคัญไม่น้อยกว่าทิศทางแรก · กันการเลี่ยงไปโยนให้คนตรวจทั้งที่เผาคืนได้

การยอมรับว่าบางกรณีต้องมีคนตัดสิน ถูกกว่าการแกล้งว่าแก้ได้อัตโนมัติ


## mint = หนึ่ง step และนั่นถูกแล้ว

| feature | ขั้น |
|---|---|
| FEAT-08 ลงขาย | 3 · `approveCoupon` → `createListing` → `lockInVault` |
| FEAT-09 ถอด | 2 · `cancelListing` → `releaseFromVault` |
| FEAT-10 ซื้อ | 2 · `approveTHB` → `executePurchase` |
| FEAT-12 mint | **1** · `mintTHB` |

pack ก่อนๆ มีหลายขั้นเพราะงานนั้นต้องการจริง การ mint ต้องการ tx เดียว
เติมขั้นให้ดูเข้าชุดกับ pack อื่นคือการทำผิด


## บั๊กที่การทดสอบจับได้ · และบั๊กนี้เป็นของจริง

T15 FAIL รอบแรก — "ยืนยันแล้วแก้ยอด → ถูกปฏิเสธ" กลับแก้ได้ฉลุย

สาเหตุอยู่ในลำดับของโค้ดใน trigger เอง

```sql
CREATE FUNCTION f_deposit_status_transition() ...
  IF OLD.status = NEW.status THEN RETURN NEW; END IF;   -- ← คืนค่าตรงนี้
  ...
  -- การตรวจว่าแก้ยอดไม่ได้ เขียนอยู่ตรงนี้ ใต้บรรทัดข้างบน
```

`UPDATE` ที่แก้แต่ยอดโดยไม่แตะสถานะ ทำให้ `OLD.status = NEW.status` เป็นจริง
ฟังก์ชันคืนค่าทันที และ **ข้ามการตรวจยอดไปทั้งหมด**

ยืนยัน 100 บาทแล้วแก้เป็น 1000 บาทได้ แล้ว mint 1000 — ซึ่งก็คือ `F4` อีกแบบ
เข้ามาทางประตูหลังที่ trigger เปิดไว้เอง

แก้โดยย้ายการตรวจยอดขึ้นไป **ก่อน** บรรทัดคืนค่า

บทเรียน — ใน trigger ที่มีการคืนค่าก่อนกำหนด ลำดับของกฎไม่ใช่เรื่องสไตล์
กฎที่ต้องใช้กับทุก `UPDATE` ต้องอยู่เหนือทุก early return และถ้ากฎนั้นไม่เกี่ยวกับ
สถานะเลย มันก็ไม่ควรอยู่ในฟังก์ชันชื่อ `..._status_transition` ตั้งแต่แรก

##### อีกเรื่องที่ชัดขึ้นระหว่างเขียนเทสต์

T12 เดิมคาด `unique_violation` แต่ได้ `check_violation` — เพราะการ mint ซ้ำ
**ถูกกันสองชั้น** และชั้นสถานะยิงก่อน

| ชั้น | กลไก | กันกรณีไหน |
|---|---|---|
| 1 | สถานะ · mint แล้วเป็น `MINTED` ไม่ใช่ `CONFIRMED` | เส้นทางปกติ |
| 2 | primary key บน `deposit_id` | ยัดสองแถวใน transaction เดียวก่อนอัปเดตสถานะ |

จึงแยกเป็น T12 และ T12b เพื่อพิสูจน์ทั้งสองชั้นแยกกัน
ถ้าเขียนเทสต์เดียวที่รับทั้งสอง error จะไม่รู้ว่าชั้นที่สองทำงานจริงไหม


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

ดูในหัวข้อด้านบน · กฎของ pack นี้อธิบายไว้ในส่วนการตัดสินใจ

### ตารางที่ pack นี้สร้าง

`merchant` `customer` `signer` `psp_webhook` `thb_deposit` `idempotency_key` `operation` `operation_step` `outbox` `operation_event` `chain_event` `thb_mint` `thb_balance` `ledger_entry` `reservation` `deposit_reversal`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `POST` | `/v1/deposits` | สร้างรายการฝากเงิน | — |
| `GET` | `/v1/deposits/{depositId}` | สถานะของการฝากหนึ่งรายการ | — |
| `POST` | `/v1/webhooks/psp/{provider}` | ผู้ให้บริการชำระเงินแจ้งผล | — |
| `GET` | `/v1/balance` | ยอด THB ของผู้เรียก | ต้องมี |

## Acceptance criteria · 34 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | webhook เดิมส่งซ้ำ → แถวที่สองได้ 0 rows | PASS |
| `T2` | แก้ raw_body ของ webhook → ถูกปฏิเสธ | PASS |
| `T3` | เขียน processed_at ได้ · ช่องอื่นแก้ไม่ได้ | PASS |
| `T4` | 100.50 บาท = 10050 สตางค์ = 100.5e18 base units | PASS |
| `T5` | ยอด base ผิดหลักสิบยกกำลัง → ถูกปฏิเสธ | PASS |
| `T6` | provider_ref ซ้ำ → ชน uq_deposit_provider_ref | PASS |
| `T7` | ยืนยันการฝากโดยไม่มี webhook → ถูกปฏิเสธ | PASS |
| `T8` | F4 · mint จากการฝากที่ยังไม่จ่าย → ถูกปฏิเสธ | PASS |
| `T9` | F4 · mint ยอดมากกว่าที่ฝาก → ถูกปฏิเสธ | PASS |
| `T10` | mint ไปบัญชีคนอื่น → ถูกปฏิเสธ | PASS |
| `T11` | mint ถูกต้อง · ยอดเข้า 100 บาท · ISSUANCE ติดลบเท่ากัน | PASS |
| `T12` | mint การฝากที่ MINTED แล้ว → ถูกปฏิเสธด้วยสถานะ | PASS |
| `T13` | MINTED กลับไป CONFIRMED → ถูกปฏิเสธ | PASS |
| `T14` | PENDING_PAYMENT ข้ามไป MINTED → ถูกปฏิเสธ | PASS |
| `T15` | ยืนยันแล้วแก้ยอด → ถูกปฏิเสธ | PASS |
| `T16` | F4 · LISTING_BUY แตะ ISSUANCE → ถูกปฏิเสธ | PASS |
| `T17` | F4 · ลบ ISSUANCE = ผลรวมบัญชีอื่น | PASS |
| `T18` | mint ที่ไม่ลด ISSUANCE → ไม่ผ่าน | PASS |
| `T19` | mint = 1 step · mintTHB | PASS |
| `T20` | R2 · SUBMITTED โดยไม่มี raw_tx → ถูกปฏิเสธ | PASS |
| `T21` | ตีกลับขณะยอดพอ → เผาคืนครบ · ยอดเหลือศูนย์ | PASS |
| `T22` | ยอดไม่พอแต่อ้างว่า BURNED → ถูกปฏิเสธ | PASS |
| `T23` | ยอดไม่พอ → MANUAL_REVIEW · ยอดไม่ถูกแตะเลย | PASS |
| `T24` | ยอดพอแต่อ้าง MANUAL_REVIEW → ถูกปฏิเสธ | PASS |
| `T25` | ตีกลับการฝากที่ยังไม่ mint → ถูกปฏิเสธ | PASS |
| `T26` | ตีกลับการฝากเดิมซ้ำ → ชน uq_reversal_deposit | PASS |
| `T27` | สองงาน mint บนการฝากเดียว → ชน uq_mint_inflight | PASS |
| `T28` | ยอดลูกค้าติดลบ → ถูกปฏิเสธ | PASS |
| `T29` | ledger amount = 0 → ถูกปฏิเสธ | PASS |
| `T30` | outbox topic ไม่มี .vN → ถูกปฏิเสธ | PASS |
| `T31` | อ่าน log ช่วงเดิมซ้ำ → chain_event ไม่เกิดแถวซ้ำ | PASS |
| `T32` | webhook ที่ลายเซ็นไม่ผ่าน ไม่เข้าคิวงาน | PASS |
| `T33` | ปิดท้าย · ledger รวม 0 · ยอดตรง · ISSUANCE มาจาก THB_MINT ทั้งหมด | PASS |
| `T12b` | สอง mint บนการฝากเดียวใน tx เดียว → ชน primary key | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### สิ่งที่ยังไม่ได้ตัดสิน

- **ค่าธรรมเนียมของผู้ให้บริการ** · ตอนนี้ลูกค้าได้ THB เท่ายอดที่จ่าย
และ platform รับภาระค่าธรรมเนียม PSP เอง นอก ledger นี้
ถ้าจะหักจากลูกค้า ต้องตอบว่ายอดที่ mint คือยอดก่อนหรือหลังหัก
และ `trg_mint_requires_confirmed_deposit` ข้อ 2 จะต้องเปลี่ยนตาม
- **`MANUAL_REVIEW` แล้วอย่างไรต่อ** · ตอนนี้บันทึกไว้แล้วรอคน
ยังไม่มีเครื่องมือให้แอดมินตัดสิน และยังไม่ได้ตอบว่าใครรับภาระ
- **เพดานการฝาก** 20 ถึง 50,000 บาท เป็นค่าที่ตั้งไว้ก่อน ยังไม่ผ่านฝ่าย compliance
และยังไม่มีเพดานรวมต่อวันต่อคน ซึ่งน่าจะต้องมี
- **`charge.complete` ที่ยอดไม่ตรง** · ตอนนี้บันทึกไว้แล้วไม่ยืนยัน
ซึ่งทำให้การฝากค้างที่ `PENDING_PAYMENT` จนหมดอายุ ทั้งที่เงินเข้าแล้ว
ต้องมีทางให้แอดมินเห็นและจัดการ


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0801](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0801) | ยืนยัน schema และ acceptance ของ FEAT-12 บน schema รวม | [EP-08](Roadmap) | [8](Sprint-Plan) | 5 |
| [BE-0802](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0802) | POST /v1/deposits เริ่มการฝากเงิน | [EP-08](Roadmap) | [8](Sprint-Plan) | 5 |
| [BE-0803](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0803) | POST webhook ของ PSP และการตรวจลายเซ็น | [EP-08](Roadmap) | [8](Sprint-Plan) | 8 |
| [BE-0804](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0804) | worker mint THB | [EP-08](Roadmap) | [8](Sprint-Plan) | 8 |
| [BE-0805](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0805) | การตีกลับและยอดที่ไม่ตรง | [EP-08](Roadmap) | [13](Sprint-Plan) | 5 |
| [BE-0891](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0891) | ตัดสินใจ: ค่าธรรมเนียมของผู้ให้บริการ | [EP-08](Roadmap) | [13](Sprint-Plan) | 2 |
| [BE-0892](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0892) | ตัดสินใจ: เพดานการฝาก 20 ถึง 50,000 บาท เป็นค่าที่ตั้งไว้ก่อน ยังไม่ผ่ | [EP-08](Roadmap) | [13](Sprint-Plan) | 2 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
createdb feat12
psql -d feat12 -f db/migration.sql
psql -d feat12 -f tests/acceptance.sql     # ต้องได้ ผ่าน 34 · ไม่ผ่าน 0

npm i -D prisma typescript @types/node
export DATABASE_URL=postgres://localhost/feat12
npx prisma db pull
npx prisma generate
rm -rf typings/
npx tsc --noEmit
```

`DepositService` ต้องได้ secret ของผู้ให้บริการตอนสร้าง
และโยน error ถ้าได้ webhook จากผู้ให้บริการที่ไม่มี secret — โดยตั้งใจ
การข้ามการตรวจลายเซ็นเพราะหา secret ไม่เจอ คือการเปิดประตูไว้



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
