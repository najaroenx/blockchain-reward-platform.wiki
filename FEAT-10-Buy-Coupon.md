# FEAT-10 · Buy Coupon

> Marketplace · 20 ตาราง · 36 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 20 | 47 | 10 | 13 | **36** ผ่านทั้งหมด | 5 | 3 |

### FEAT-10 · Buy Coupon

ลูกค้าซื้อคูปองจาก marketplace · เงินเปลี่ยนมือจริง

```
pack10/
├── db/
│   ├── migration.sql       20 ตาราง · 47 index · 10 trigger (2 ตัว deferred)
│   └── schema.prisma       ตรวจแล้วตรงกัน 20/20 ตาราง 13/13 enum
├── api/
│   └── openapi.yaml        OpenAPI 3.1 · 5 path · 5 operation · 15 schema
├── src/
│   ├── types.ts            การคิดเงินทั้งหมด · bigint ทั้งเส้น
│   └── purchase.service.ts ชั้น ADMIT และ settle · tsc --strict 0 error
├── tests/
│   ├── acceptance.sql      36 ข้อรับประกัน
│   └── last-run.txt         ผลรันจริง
└── diagrams/
    ├── sequence.{mmd,svg}  ตั้งแต่กดซื้อถึงเงินถึงผู้ขาย
    ├── er.{mmd,svg}        ความสัมพันธ์ของ 20 ตาราง
    └── state.{mmd,svg}     วงจรชีวิตของการซื้อหนึ่งครั้ง
```

**36** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **20** ตารางที่รันจริง · **47** index · **10** trigger · **13** ฟังก์ชัน


## แผนภาพ

เขียนด้วย Mermaid · GitHub เรนเดอร์ให้เอง แก้ข้อความในนี้ได้ตรงๆ ไม่ต้องวาดใหม่

### เส้นทางของหนึ่งคำขอ

```mermaid
sequenceDiagram
    autonumber
    actor Buy as ลูกค้า
    participant Api as api
    participant Db as postgres
    participant Wrk as worker
    participant Ch as chain
    participant Idx as indexer

    Note over Buy,Idx: ซื้อคูปอง · ตอนรับคำขอ "กันเงิน" ไม่ใช่ "ย้ายเงิน"

    Buy->>Api: POST /v1/listings/lst_x/purchase<br/>expectedTotalPrice · Idempotency-Key
    Api->>Db: BEGIN

    rect rgb(238,244,252)
        Note over Api,Db: R1 · สเตตเมนต์แรกเสมอ · ห้าม try/catch
        Api->>Db: INSERT idempotency_key ON CONFLICT DO NOTHING
    end

    Api->>Db: SELECT listing · อ่านมาคิดเงิน ไม่ใช่มาตรวจสิทธิ์
    Api->>Db: SELECT f_fee_bps_at(now())
    Note right of Api: priceOf() · bigint ทั้งเส้น<br/>fee ปัดลง · เศษตกเป็นของผู้ขาย<br/>ยอดไม่ตรงที่หน้าจอถือ → 409

    rect rgb(252,240,238)
        Note over Api,Db: ฐานข้อมูลตัดสินสิทธิ์
        Api->>Db: INSERT operation (LISTING_BUY)
        Note right of Db: trg_buy_admissible<br/>รายการมีอยู่ · ACTIVE · ไม่ใช่ของตัวเอง<br/>uq_listing_inflight · ไม่มีงานค้าง
    end

    rect rgb(252,246,232)
        Note over Api,Db: F4 · จุดที่ระบบเดิมเสกเงินขึ้นมา
        Api->>Db: INSERT reservation (THB_BALANCE)
        Note right of Db: trg_thb_reservation_balance<br/>pg_advisory_xact_lock ต่อบัญชี<br/>แล้วเทียบกับ f_available_thb<br/>ไม่พอ = 409 ไม่มีทางอื่น
    end

    Api->>Db: INSERT purchase (ราคาคัดลอกมาตอนนี้)
    Note right of Db: trg_purchase_math ตรวจสามทาง<br/>total · fee+net · สูตร fee
    Api->>Db: INSERT step 1 approveTHB · step 2 executePurchase
    Api->>Db: INSERT outbox listing.buy.v1
    Api->>Db: COMMIT
    Api-->>Buy: 202 purchaseId · feeAmount · netToSeller

    Note over Buy,Idx: ---- ขั้นที่ 1 · อนุมัติเท่ายอดที่ต้องจ่ายพอดี ----

    Wrk->>Db: claim outbox FOR UPDATE SKIP LOCKED
    Wrk->>Db: UPDATE step 1 SET raw_tx · COMMIT
    Wrk->>Ch: approveTHB(marketplace, totalPrice)
    Ch-->>Idx: event Approval
    Idx->>Db: UPDATE step 1 FINALIZED

    Note over Buy,Idx: ---- ขั้นที่ 2 · เงินและของย้ายใน tx เดียว ----

    Wrk->>Db: UPDATE step 2 SET raw_tx · COMMIT
    Wrk->>Ch: executePurchase(listingId)
    Note right of Ch: atomic · THB ไปผู้ขายและ platform<br/>คูปองออกจาก escrow ไปผู้ซื้อ<br/>แยกเป็นสอง tx จะเกิด "จ่ายแล้วไม่ได้ของ"

    alt tx สำเร็จ
        Ch-->>Idx: event PurchaseSettled
        Idx->>Db: INSERT chain_event

        rect rgb(238,248,240)
            Note over Idx,Db: F8 · เงินถึงผู้ขายจริง และพิสูจน์ได้
            Idx->>Db: INSERT ledger_entry x3 (-total · +net · +fee)
            Idx->>Db: UPDATE thb_balance ทั้งสามบัญชี
            Idx->>Db: UPDATE purchase SETTLED · listing SOLD
            Idx->>Db: INSERT coupon_holding (อ้าง chain_event)
            Idx->>Db: UPDATE reservation SET released_at
            Idx->>Db: COMMIT
            Note right of Db: ตอน COMMIT เท่านั้น<br/>trg_ledger_balanced · รวมได้ศูนย์ไหม<br/>trg_balance_matches_ledger · ยอดตรง ledger ไหม<br/>ไม่ผ่าน = COMMIT ล้ม ทั้งก้อน
        end

    else tx revert
        Ch-->>Wrk: revert
        Wrk->>Db: UPDATE operation CHAIN_REVERTED
        Wrk->>Db: UPDATE reservation SET released_at
        Wrk->>Db: UPDATE purchase FAILED
        Note right of Db: ไม่มี ledger entry เลย<br/>เพราะเงินไม่เคยถูกย้าย<br/>ทางกู้คืนที่ว่างเปล่าคือทางที่ไม่พัง
    end
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    merchant ||--o{ coupon_type : "ออก"
    coupon_type ||--o{ coupon_code : "มีใบ"
    coupon_type ||--o{ listing : "ประเภทที่ขาย"

    listing ||--o{ listing_item : "ประกอบด้วย"
    coupon_code ||--o{ listing_item : "ถูกใส่ใน"
    listing ||--o| listing_chain : "ผลจาก chain"
    listing ||--o{ purchase : "ถูกซื้อ"

    coupon_code ||--o| coupon_holding : "ใครถืออยู่"
    chain_event ||--o{ coupon_holding : "event ที่ทำให้ย้าย"

    operation ||--o{ ledger_entry : "การเคลื่อนเงิน · รวมได้ศูนย์"
    operation ||--o{ purchase : "งานที่ทำให้เกิด"
    operation ||--o{ operation_step : "สองขั้น"
    operation ||--o{ outbox : "commit พร้อมกัน"
    operation ||--o{ reservation : "ของและเงินที่กันไว้"
    operation ||--o{ operation_event : "ทุก transition"
    operation ||--o| idempotency_key : "คำตอบที่เก็บไว้"
    operation ||--o{ chain_event : "event ที่ตรงกัน"
    signer ||--o{ operation_step : "เซ็น"

    merchant {
        text id PK
        merchant_status status
    }

    customer {
        text id PK
    }

    coupon_type {
        text id PK
        numeric face_value "78 0"
        timestamptz expires_at
    }

    coupon_code {
        text id PK
        coupon_code_state state
        holder_kind holder_kind "เปลี่ยนเมื่อขายสำเร็จ"
        text holder_id
    }

    listing {
        text id PK
        holder_kind seller_kind "trg_buy_admissible กันซื้อของตัวเอง"
        text seller_id
        numeric unit_price "แก้ไม่ได้หลังพ้น PENDING"
        integer quantity "ซื้อทั้งใบเท่านั้น"
        listing_status status "ซื้อได้เฉพาะ ACTIVE"
    }

    listing_item {
        text id PK
        text coupon_code_id FK "ใบที่ระบุเจาะจง"
    }

    listing_chain {
        text listing_id PK
        numeric chain_listing_id "แก้ไม่ได้"
        listing_close_reason close_reason "SOLD เมื่อขายไป"
    }

    fee_schedule {
        text id PK
        integer bps "0 ถึง 10000"
        timestamptz effective_from "UNIQUE · f_fee_bps_at หาตามเวลา"
    }

    purchase {
        text id PK
        text listing_id FK "UNIQUE เมื่อยังไม่ FAILED"
        holder_kind buyer_kind
        text buyer_id
        numeric unit_price "คัดลอกมาตอนรับคำขอ"
        numeric total_price "unit คูณ qty"
        integer fee_bps "อัตราที่ใช้จริง · ไม่เปลี่ยนย้อนหลัง"
        numeric fee_amount "ปัดลง"
        numeric net_to_seller "total ลบ fee · เศษตกเป็นของผู้ขาย"
        purchase_status status
    }

    thb_balance {
        ledger_account account PK
        text account_id PK "ACCOUNT:id · ตรงกับ subject_id ของการจอง"
        numeric amount "ติดลบได้เฉพาะ ISSUANCE"
    }

    ledger_entry {
        text id PK
        text operation_id FK "ผลรวมต่อ operation ต้องเป็นศูนย์"
        integer entry_seq "UNIQUE กับ operation_id"
        ledger_account account
        text account_id
        numeric amount "ลบคือออก บวกคือเข้า · ศูนย์ไม่ยอมรับ"
    }

    coupon_holding {
        text coupon_code_id PK
        holder_kind holder_kind
        text holder_id
        text chain_event_id FK "NOT NULL · ไม่มี event ไม่มีการย้าย"
    }

    idempotency_key {
        text id PK
        text scope "UNIQUE กับ key"
        bytea fingerprint "hash ตรงๆ · ห้าม HMAC"
        jsonb response_body
    }

    operation {
        text id PK
        text actor_scope "มาจาก token ไม่ใช่จาก body"
        operation_kind kind "LISTING_BUY"
        operation_status status "uq_listing_inflight กันงานซ้อน"
        text subject_id
    }

    operation_step {
        text id PK
        integer step_index "1 approveTHB · 2 executePurchase"
        bytea raw_tx "R2 · commit ก่อน broadcast"
        bytea tx_hash "UNIQUE"
        step_status status "trg_step_order_gate บังคับลำดับ"
    }

    reservation {
        text id PK
        reservation_subject subject_type "THB_BALANCE บวกกันได้"
        text subject_id "ACCOUNT:id"
        numeric amount "เทียบกับ f_available_thb"
        timestamptz released_at
    }

    outbox {
        text id PK
        text topic "listing.buy.v1"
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
        bytea block_hash "เทียบซ้ำ ไม่ใช่นับความลึก"
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction TB

    state "เงินถูกกันไว้ ไม่ได้ย้าย" as note_hold

    [*] --> PENDING : รับคำขอ · จอง THB สำเร็จ

    note right of PENDING
        เงินยังอยู่ในบัญชีผู้ซื้อ
        ยอดที่ใช้ได้ลดลงเท่านั้น
        ไม่มี ledger entry ใดๆ ในขั้นนี้
    end note

    PENDING --> SETTLED : executePurchase FINALIZED
    PENDING --> FAILED : tx revert

    note right of SETTLED
        ledger 3 แถว รวมได้ศูนย์
        ลบ total · บวก net · บวก fee
        ยอดทั้งสามบัญชีเปลี่ยนพร้อมกัน
        คูปองย้ายไปผู้ซื้อ · listing เป็น SOLD
    end note

    note left of FAILED
        ปล่อยการจองคืน จบ
        ไม่มี ledger entry เลย
        เพราะเงินไม่เคยถูกย้าย
        ทางกู้คืนที่ว่างเปล่าคือทางที่ไม่พัง
    end note

    SETTLED --> [*]
    FAILED --> [*]
```

## feature นี้ปิดสองช่องที่อยู่ตรงข้ามกันพอดี

ข้างหนึ่งเงินไม่ไปถึง อีกข้างเงินงอกขึ้นมาเอง

|  | ระบบเดิม | ที่นี่ |
|---|---|---|
| `F8` | `Vault.json` มี `lockFunds` `releaseFundsPartial` `returnFunds` ครบ · grep ทั้ง repo **ไม่เจอผู้เรียกเลย** | ทุกการเคลื่อนเงินเป็นแถวใน `ledger_entry` ที่ต้องรวมได้ศูนย์ |
| `F4` | `autoMintIfNeeded` เสก THB ด้วย admin key เมื่อยอดไม่พอ | ยอดไม่พอ = `409` · ยอดคงเหลือไม่มี setter |

ทั้งสองข้อแก้ด้วยกลไกเดียวกัน — **สมุดบัญชีคู่ที่ฐานข้อมูลบังคับให้สมดุล**


## สองกฎที่ตรวจตอน COMMIT

นี่คือส่วนที่ต่างจากทุก pack ก่อนหน้า

```sql
CREATE CONSTRAINT TRIGGER trg_ledger_balanced
  AFTER INSERT OR UPDATE ON ledger_entry
  DEFERRABLE INITIALLY DEFERRED ...     -- ผลรวมต่อ operation = 0

CREATE CONSTRAINT TRIGGER trg_balance_matches_ledger
  AFTER INSERT OR UPDATE ON thb_balance
  DEFERRABLE INITIALLY DEFERRED ...     -- ยอด = SUM(ledger ของบัญชีนั้น)
```

ต้อง deferred เพราะ **ชุดของ ledger ที่สมดุลมีความหมายเป็นชุด ไม่ใช่เป็นแถว**
แถวแรกที่เขียนลงไปจะไม่สมดุลเสมอ · ตรวจทีละแถวจึงเป็นไปไม่ได้

ผลที่ได้ตรงไปตรงมา — `INSERT` ผ่าน แต่ `COMMIT` ล้ม

```
INSERT 0 1
ERROR:  ledger ของ operation op_v รวมได้ -500 ไม่ใช่ศูนย์
HINT:  เงินออกจากที่หนึ่งต้องเข้าอีกที่หนึ่งเสมอ

INSERT 0 1
ERROR:  ยอดของบัญชี CUSTOMER_THB:c1 เป็น 777 แต่ ledger รวมได้ 0
HINT:  ยอดคงเหลือเป็น projection ของ ledger ไม่ใช่ค่าที่ตั้งเองได้
```

ข้อความที่สองคือ `autoMintIfNeeded` ในรูปของ SQL · มันเขียนลงไปได้ แต่ commit ไม่ผ่าน

##### บัญชี ISSUANCE

`ISSUANCE` เป็นบัญชีคู่ของการนำ THB เข้าระบบ · ยอดติดลบเป็นเรื่องปกติ
และเป็นบัญชีเดียวที่ `ck_balance_sign` อนุญาตให้ติดลบ

ค่าติดลบของมันเท่ากับ **THB ที่หมุนอยู่ในระบบทั้งหมด** — T17 ตรวจข้อนี้
ถ้ามีการเสกเงินสำเร็จที่ไหนก็ตาม สองข้างนี้จะไม่เท่ากัน


## กันเงิน ไม่ใช่ย้ายเงิน

ตอนรับคำขอ ระบบสร้าง `reservation` ของ `THB_BALANCE` เท่ายอดที่ต้องจ่าย
เงินยังอยู่ในบัญชีผู้ซื้อ · ยอดที่ใช้ได้ลดลงเท่านั้น · **ไม่มี ledger entry ใดๆ**

ผลคือทางกู้คืนว่างเปล่า — tx revert ก็แค่ปล่อยการจอง ไม่ต้องย้ายเงินกลับ
**ทางกู้คืนที่ว่างเปล่าคือทางกู้คืนที่ไม่พัง** และทางกู้คืนที่พังคือที่ที่ `F8` ตายไป

THB เป็นของบวกกันได้ ต่างจากคูปอง · `uq_reservation_exclusive` ใช้ไม่ได้
จึงล็อกด้วย `pg_advisory_xact_lock` ต่อบัญชี แล้วเทียบกับ `f_available_thb`
สองคำขอพร้อมกันเข้าคิวกัน ไม่ใช่ทั้งคู่อ่านยอดเดิมแล้วผ่านทั้งคู่ (`F1`)

| ของ | กลไก | เพราะ |
|---|---|---|
| คูปอง · listing · escrow | partial unique index | ของชิ้นเดียว จองซ้อนไม่ได้เลย |
| THB · point | advisory lock + คำนวณยอด | บวกกันได้ หลายคำขอแบ่งกันใช้ได้ |


## ขั้นที่สองเป็น tx เดียวโดยตั้งใจ

```
1  approveTHB        อนุมัติเท่า totalPrice พอดี ไม่ใช่ไม่จำกัด
2  executePurchase   ย้ายทั้งเงินและคูปองใน tx เดียว · atomic
```

ถ้าแยกเงินกับของเป็นสอง tx จะเกิดสถานะ "จ่ายแล้วแต่ไม่ได้ของ"
ที่ต้องเขียนทางกู้คืน — และทางกู้คืนนั้นคือที่ที่ `F8` ตายไป
มีฟังก์ชัน `returnFunds` ครบ แต่ไม่มีใครเรียก

atomic บน chain จึงถูกกว่าทุกทาง · ไม่ต้องเขียนโค้ดที่ไม่มีใครรัน


## ค่าธรรมเนียม · ปัดลง และเศษตกเป็นของผู้ขาย

อัตราอยู่ในตาราง `fee_schedule` ที่มี `effective_from` ไม่ใช่ค่าคงที่ในโค้ด
`purchase.fee_bps` บันทึกอัตราที่ใช้จริงไว้กับแถวนั้น — เปลี่ยนอัตราวันนี้
ไม่ทำให้ยอดของการซื้อเมื่อวานเปลี่ยนตาม (T23)

`net` คำนวณจาก `total − fee` ไม่ใช่คำนวณแยกสองเส้น
ถ้าคำนวณแยกกัน ผลรวมจะขาดได้หนึ่งหน่วย และหน่วยนั้นจะหายไปจากระบบ
ซึ่ง `trg_ledger_balanced` จะไม่ยอม commit ให้ · กฎข้อหนึ่งบังคับอีกข้อ

ฐานข้อมูลตรวจเลขสามทาง ไม่ใช่สองทาง

```
total = unit_price x quantity
fee + net = total                      ไม่ขาดไม่เกินแม้หนึ่งหน่วย
fee = div(total x fee_bps, 10000)      สูตรต้องตรงด้วย
```

T21 คือข้อที่พิสูจน์ว่าสามทางจำเป็น — ยอดรวมลงตัวแต่สูตรผิด ก็ยังถูกปฏิเสธ


## บั๊กที่เจอระหว่างทาง · ควรบันทึกไว้

รอบแรก T15 FAIL ด้วยข้อความ

```
ยอดของ CUSTOMER_THB:cus_rich เป็น 1000e18 แต่ ledger รวมได้ 840e18
```

สาเหตุไม่ใช่ตัวเลขผิด แต่เป็นเรื่องที่ไม่ชัดเจนของ Postgres

> **`NEW` ของ constraint trigger ที่ DEFERRED คือค่าของแถว ณ ตอนที่สเตตเมนต์นั้นรัน ไม่ใช่ตอน COMMIT**

แถว `cus_rich` ถูกแก้สองครั้งใน transaction เดียว — ฝากเงิน แล้วจ่ายเงิน
จึงมี event สองตัวเข้าคิว · ตัวแรกถือ `NEW.amount` เป็นยอดหลังฝาก (1000)
พอถึง COMMIT มันเทียบ 1000 กับ ledger สุดท้าย (840) แล้ว raise
ทั้งที่สถานะจริงตอน COMMIT ถูกต้องสมบูรณ์

แก้โดย **ไม่ใช้ `NEW.amount` เลย** · อ่านค่าปัจจุบันจากตารางใหม่ใน trigger
ทำให้การตรวจเป็น "แถวตอนนี้ตรงกับ ledger ตอนนี้ไหม" ซึ่งเป็นสิ่งที่ต้องการจริง
และให้ผลเหมือนกันไม่ว่าจะมี event เข้าคิวกี่ตัว

บทเรียน — `NEW` ใน deferred trigger ใช้ได้เฉพาะกับช่องที่ไม่เปลี่ยน
(`account` `account_id` `operation_id`) ส่วนค่าที่สะสมต้องอ่านสดทุกครั้ง


## ข้อที่ต่างจาก data-model-v1

`data-model-v1` Group D มี `merchant_balance` · pack นี้ใช้ `thb_balance`
ที่คีย์ด้วย `(account, account_id)` แทน

เหตุผล — ใน marketplace **ลูกค้าก็ถือ THB** ไม่ใช่แค่ร้าน
และ platform ก็ต้องมีบัญชีรับค่าธรรมเนียม · สามบัญชีที่ทำงานเหมือนกันเป๊ะ
แยกเป็นสามตารางจะได้กฎที่ต้องเขียนซ้ำสามรอบ และ ledger ที่อ้างสามตาราง

ข้อนี้ควรแก้ใน `data-model-v1` · ยังไม่ได้แก้


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

ดูในหัวข้อด้านบน · กฎของ pack นี้อธิบายไว้ในส่วนการตัดสินใจ

### ตารางที่ pack นี้สร้าง

`merchant` `customer` `signer` `coupon_type` `coupon_code` `listing` `listing_item` `listing_chain` `fee_schedule` `thb_balance` `ledger_entry` `purchase` `coupon_holding` `idempotency_key` `operation` `operation_step` `outbox` `reservation` `operation_event` `chain_event`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `GET` | `/v1/listings` | รายการที่ขายอยู่ | — |
| `POST` | `/v1/listings/{listingId}/purchase` | ซื้อรายการขายทั้งใบ | — |
| `GET` | `/v1/purchases/{purchaseId}` | รายละเอียดการซื้อหนึ่งครั้ง | — |
| `GET` | `/v1/balance` | ยอด THB ของผู้เรียก | — |
| `GET` | `/v1/operations/{operationId}` | สถานะงานและขั้นของมัน | ต้องมี |

## Acceptance criteria · 36 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | ซื้อซ้ำด้วย key เดิม → แถวที่สองได้ 0 rows | PASS |
| `T2` | ซื้อรายการ ACTIVE ของคนอื่น → ยอมรับ | PASS |
| `T3` | ซื้อรายการขายของตัวเอง → ถูกปฏิเสธ | PASS |
| `T4` | ซื้อรายการที่ไม่มีอยู่ → ถูกปฏิเสธ | PASS |
| `T5` | ซื้อรายการที่ DELISTED แล้ว → ถูกปฏิเสธ | PASS |
| `T6` | F4 · ยอด THB ไม่พอ → ถูกปฏิเสธ ไม่เสกเงินให้ | PASS |
| `T7` | F4 · ปฏิเสธแล้วไม่มีแถวยอดและไม่มี ledger งอกขึ้น | PASS |
| `T8` | สองคนซื้อใบเดียวกัน → คนที่สองถูกปฏิเสธ | PASS |
| `T9` | ซื้อขณะมีคำขอถอดค้าง → ถูกปฏิเสธ | PASS |
| `T10` | THB บวกกันได้ · จองสองครั้งไม่เกินยอด → ผ่านทั้งคู่ | PASS |
| `T11` | จองรวมกันเกินยอด → ครั้งที่เกินถูกปฏิเสธ | PASS |
| `T12` | subject_id ของ THB ไม่มีรูปแบบ → ถูกปฏิเสธด้วย 23514 | PASS |
| `T13` | F8 · ledger รวมไม่ได้ศูนย์ → ไม่ผ่าน | PASS |
| `T14` | F4 · ตั้งยอดเองโดยไม่มี ledger → ไม่ผ่าน | PASS |
| `T15` | F8 · ซื้อสำเร็จ · เงินถึงผู้ขายและ platform จริง | PASS |
| `T16` | ผลรวม ledger ทั้งตาราง = ศูนย์ | PASS |
| `T17` | F4 · ลบ ISSUANCE = ผลรวมบัญชีอื่นทั้งหมด | PASS |
| `T18` | ledger amount = 0 → ถูกปฏิเสธ | PASS |
| `T19` | fee บวก net ขาดไปหนึ่งหน่วย → ถูกปฏิเสธ | PASS |
| `T20` | total ไม่เท่ากับ unit คูณ qty → ถูกปฏิเสธ | PASS |
| `T21` | fee ไม่ตรงกับ bps → ถูกปฏิเสธ แม้ยอดรวมจะลงตัว | PASS |
| `T22` | ปัดเศษลง · เศษตกเป็นของผู้ขาย (fee 83 · net 3250) | PASS |
| `T23` | อัตรา fee อิงเวลา · การซื้อเก่าเก็บอัตราของตัวเองไว้ | PASS |
| `T24` | แก้ราคารายการที่ ACTIVE → ถูกปฏิเสธ | PASS |
| `T25` | ซื้อ = 2 step เรียงกัน approveTHB → executePurchase | PASS |
| `T26` | ยิง executePurchase ก่อน approveTHB จบ → ถูกปฏิเสธ | PASS |
| `T27` | R2 · SUBMITTED โดยไม่มี raw_tx → ถูกปฏิเสธ | PASS |
| `T28` | ย้ายคูปองโดยอ้าง event ที่ไม่มี → ถูกปฏิเสธ | PASS |
| `T29` | ซื้อสำเร็จ · คูปอง 2 ใบอยู่กับคนซื้อ · listing SOLD | PASS |
| `T30` | ขายรายการเดิมซ้ำ → ชน uq_purchase_listing | PASS |
| `T31` | tx revert · ปล่อยจองคืน · ยอดไม่เปลี่ยน ยอดใช้ได้เพิ่ม | PASS |
| `T32` | ปล่อยจองขณะ operation ยัง PENDING → ถูกปฏิเสธ | PASS |
| `T33` | ยอดลูกค้าติดลบ → ถูกปฏิเสธ | PASS |
| `T34` | outbox topic ไม่มี .vN → ถูกปฏิเสธ | PASS |
| `T35` | อ่าน log ช่วงเดิมซ้ำ → chain_event ไม่เกิดแถวซ้ำ | PASS |
| `T36` | ปิดท้าย · ledger รวม 0 และทุกยอดตรงกับ ledger ของตัวเอง | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### สิ่งที่ยังไม่ได้ตัดสิน

- ซื้อบางส่วนของรายการ · ตอนนี้ซื้อทั้งใบเท่านั้น
ถ้าจะให้ซื้อบางส่วน ต้องตอบว่า `uq_purchase_listing` จะเปลี่ยนเป็นอะไร
และคูปองที่เหลือยังอยู่ใน listing เดิมหรือแตกเป็นใบใหม่
- `PLATFORM_THB` ถอนออกจากระบบอย่างไร · ตอนนี้ยอดสะสมอยู่เฉยๆ
การถอนต้องมีคู่บัญชีที่ไม่ใช่ `ISSUANCE` ไม่งั้น THB ในระบบจะไม่ตรง
- ค่าธรรมเนียมควรหักจากผู้ซื้อหรือผู้ขาย · ตอนนี้หักจากยอดที่ผู้ขายได้รับ
ผู้ซื้อจ่ายเท่าราคาที่เห็น ซึ่งน่าจะถูก แต่ยังไม่ได้ยืนยันกับฝั่ง business
- `expectedTotalPrice` ควรเป็น required ไหม · ตอนนี้ required
ทำให้ client ต้องอ่านราคาก่อนซื้อเสมอ ซึ่งเป็นภาระแต่กันความผิดพลาดได้


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0708](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0708) | ยืนยัน schema และ acceptance ของ FEAT-10 บน schema รวม | [EP-07](Roadmap) | [10](Sprint-Plan) | 5 |
| [BE-0709](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0709) | POST purchase กันเงินและกันของ | [EP-07](Roadmap) | [11](Sprint-Plan) | 8 |
| [BE-0710](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0710) | ledger ค่าธรรมเนียมและการปัดเศษ | [EP-07](Roadmap) | [11](Sprint-Plan) | 8 |
| [BE-0711](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0711) | worker ชำระเงินและส่งมอบใน tx เดียว | [EP-07](Roadmap) | [11](Sprint-Plan) | 5 |
| [BE-0712](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0712) | GET purchases และ GET balance | [EP-07](Roadmap) | [11](Sprint-Plan) | 3 |
| [BE-0795](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0795) | ตัดสินใจ: ซื้อบางส่วนของรายการ | [EP-07](Roadmap) | [11](Sprint-Plan) | 2 |
| [BE-0796](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0796) | ปิดช่องว่าง: PLATFORM_THB ถอนออกจากระบบอย่างไร | [EP-07](Roadmap) | [11](Sprint-Plan) | 3 |
| [BE-0797](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0797) | ตัดสินใจ: ค่าธรรมเนียมควรหักจากผู้ซื้อหรือผู้ขาย | [EP-07](Roadmap) | [11](Sprint-Plan) | 2 |
| [BE-0798](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0798) | ตัดสินใจ: expectedTotalPrice ควรเป็น required ไหม | [EP-07](Roadmap) | [11](Sprint-Plan) | 2 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
createdb feat10
psql -d feat10 -f db/migration.sql
psql -d feat10 -f tests/acceptance.sql     # ต้องได้ ผ่าน 36 · ไม่ผ่าน 0

npm i -D prisma typescript @types/node
export DATABASE_URL=postgres://localhost/feat10
npx prisma db pull                          # ตรวจว่า schema ตรงกัน
npx prisma generate
rm -rf typings/                             # แล้วเอา paths ออกจาก tsconfig.json
npx tsc --noEmit
```

`fee_schedule` ต้องมีแถวที่ `effective_from <= now()` อย่างน้อยหนึ่งแถว
ไม่งั้น `feeBpsNow()` โยน error — โดยตั้งใจ · ไม่มีอัตราแล้วคิดเงินไม่ได้
ค่าตั้งต้นที่เงียบๆ เป็นศูนย์คือการยอมให้ระบบทำงานผิดแบบไม่มีใครรู้



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
