# FEAT-05 · Transfer Point

> แต้มและคูปอง · 15 ตาราง · 20 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 15 | 32 | 2 | 3 | **20** ผ่านทั้งหมด | 3 | 3 |

### FEAT-05 · Transfer Point · dev pack

ร้านโอน point ให้ลูกค้า · ทีละคนหรือเป็นชุดถึง 1000 คน

```
pack05/
├── api/openapi.yaml           OpenAPI 3.1 · validate ผ่าน
├── db/migration.sql           DDL · รันบน PostgreSQL 16 จริงแล้ว
├── db/schema.prisma           entity · ตรงกับ DB ทุกคอลัมน์
├── src/types.ts               type ที่ใช้ร่วมกัน · tsc strict ผ่าน
├── src/transfer.service.ts    ชั้น ADMIT + projector
├── tests/acceptance.sql       20 ข้อรับประกัน · PASS 20 FAIL 0
└── diagrams/                  sequence · ER · state
```

**20** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **15** ตารางที่รันจริง · **32** index · **2** trigger · **3** ฟังก์ชัน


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
    C->>+A: POST /v1/point-transfers · { pointTypeId, recipients[243] }
    A->>A: ผู้รับซ้ำกันไหม · amount เป็น string ไหม
    A->>A: total = ผลรวมผ่าน bigint · ไม่แปลงเป็น number
    A->>+D: BEGIN
    A->>D: INSERT idempotency_key ON CONFLICT DO NOTHING
    A->>D: SELECT point_type WHERE id AND merchant_id · ต้อง LIVE
    A->>D: INSERT operation POINT_TRANSFER · PENDING
    A->>D: INSERT operation_step ×3 · 100 + 100 + 43 คน
    A->>D: INSERT reservation POINT_BALANCE · total
    Note right of D: trigger ล็อก subject นี้<br/>แล้วตรวจ ผลรวม bucket ที่ยังไม่หมดอายุ<br/>ลบ reservation ที่ยังไม่ปล่อย
    alt ยอดไม่พอ
        D-->>A: check_violation
        A-->>C: 422 INSUFFICIENT_POINTS + ยอดที่ใช้ได้จริง
    else พอ
        A->>D: INSERT outbox · point.transfer.v1
        A->>D: UPDATE idempotency_key SET response 202
        D-->>-A: COMMIT
        A-->>-C: 202 { operationId, stepCount 3 }
    end
    end

    Note over W,N: SUBMIT · worker · ยิงทีละ step
    loop step 1 ถึง 3
        W->>+D: claim outbox FOR UPDATE SKIP LOCKED
        D-->>-W: operation + step ที่ยัง PENDING
        W->>D: SELECT next_nonce FROM signer FOR UPDATE
        W->>W: build raw_tx · batchTransfer(ผู้รับ 100 คน)
        W->>D: UPDATE step SET raw_tx nonce · COMMIT ก่อน broadcast
        W->>+N: eth_sendRawTransaction
        N-->>-W: tx_hash
        W->>D: UPDATE step → SUBMITTED
    end

    Note over I,N: OBSERVE · indexer · instance เดียว
    I->>+N: eth_getLogs fromBlock = cursor
    N-->>-I: Transfer × 243
    I->>D: INSERT chain_event ON CONFLICT (tx_hash, log_index) DO NOTHING

    Note over P,D: PROJECT · bucket และ ledger
    P->>+D: chain_event WHERE applied_at IS NULL
    D-->>-P: events
    P->>P: epoch_index และ expires_at จาก genesis_at + epoch_seconds
    Note right of P: คำนวณจากค่าคงที่ ไม่ใช่เวลาที่รัน<br/>replay แล้วได้ค่าเดิมเสมอ
    P->>D: UPSERT bucket ของผู้รับ · amount += ที่ได้
    P->>D: หัก bucket ของผู้ส่งแบบ FIFO · ใกล้หมดอายุก่อน
    P->>D: INSERT ledger_entry DEBIT + CREDIT · ยอดต้องเท่ากัน

    alt ทุก step FINALIZED
        P->>D: operation → FINALIZED
        P->>D: UPDATE reservation SET released_at
        Note right of D: trigger เช็คว่า operation จบแล้วจริง<br/>ปล่อยตอน SUBMITTED ไม่ได้
    else บาง step ล้ม
        P->>D: operation → MANUAL_REVIEW
        Note right of D: ยอดที่จองไว้ยังถูกกัน<br/>ต้องให้คนตัดสินก่อน
    end

    C->>+A: GET /v1/point-balances?pointTypeId&holderId
    A->>D: f_available_points(...) + รายการ bucket
    A-->>-C: { available, reserved, buckets[] }
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    MERCHANT        ||--o{ POINT_TYPE : "ออก point"
    POINT_TYPE      ||--|| POINT_TYPE_CHAIN : "ค่าคงที่ของ contract"
    POINT_TYPE      ||--o{ POINT_BALANCE_BUCKET : "ยอดแยกตาม epoch"
    POINT_TYPE      ||--o{ LEDGER_ENTRY : "บัญชีคู่"
    CUSTOMER        ||--o{ POINT_BALANCE_BUCKET : "ถือยอด"
    IDEMPOTENCY_KEY ||--o| OPERATION : "ชี้ไปที่"
    OPERATION       ||--o{ OPERATION_STEP : "ชุดละ 100 คน"
    OPERATION       ||--|| OUTBOX : "ปลุก worker"
    OPERATION       ||--|| RESERVATION : "กันยอดไว้"
    OPERATION       ||--o{ LEDGER_ENTRY : "ลงบัญชี"

    POINT_TYPE_CHAIN {
        text point_type_id PK
        bytea contract_address UK
        timestamptz genesis_at "จุดเริ่มนับ epoch"
        int epoch_seconds
        int validity_epochs
    }
    POINT_BALANCE_BUCKET {
        text id PK
        text point_type_id UK
        enum holder_kind UK "MERCHANT CUSTOMER"
        text holder_id UK
        int epoch_index UK "หนึ่งก้อนต่อ epoch"
        numeric amount "78,0 · base units"
        timestamptz received_at
        timestamptz expires_at "ต้องหลัง received_at"
    }
    RESERVATION {
        text id PK
        text operation_id FK
        enum subject_type "POINT_BALANCE คือยอด ไม่ใช่ของชิ้นเดียว"
        text subject_id "pointTypeId|kind|holderId"
        numeric amount "78,0"
        timestamptz released_at "ปล่อยได้เมื่องานจบเท่านั้น"
    }
    LEDGER_ENTRY {
        text id PK
        text operation_id FK
        text point_type_id FK
        enum direction "DEBIT CREDIT"
        numeric amount "78,0"
        text chain_event_id "ที่มาจาก chain"
    }
    OPERATION {
        text id PK
        enum kind "POINT_TRANSFER"
        enum status "PENDING..FINALIZED"
        text subject_id "point_type_id"
        jsonb payload "รายชื่อผู้รับ"
    }
    OPERATION_STEP {
        text id PK
        text operation_id FK
        int step_index UK "1 2 3"
        int recipient_count "ไม่เกิน 100"
        bigint nonce UK
        bytea raw_tx "COMMIT ก่อน broadcast"
        bytea tx_hash UK
    }
    OUTBOX {
        text id PK
        text operation_id FK
        text topic "point.transfer.v1"
        timestamptz sent_at
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction LR
    state "ยอดถูกกันไว้" as HELD
    state "ปล่อยคืน · ยอดกลับมาใช้ได้" as BACK
    state "ปล่อย · ยอดถูกหักจริงแล้ว" as SPENT
    state "ยังกันไว้ · รอคนตัดสิน" as STUCK

    [*] --> HELD : COMMIT ของ ADMIT สำเร็จ
    HELD --> HELD : step ทยอย SUBMITTED และ CONFIRMED
    HELD --> SPENT : ทุก step FINALIZED
    HELD --> BACK : CHAIN_REVERTED
    HELD --> STUCK : บาง step สำเร็จ บาง step ล้ม
    STUCK --> SPENT : คนตัดสินว่าจบ
    STUCK --> BACK : คนตัดสินว่ายกเลิก
    SPENT --> [*]
    BACK --> [*]
    note right of HELD
        ยอดที่ใช้ได้ลดลงทันทีที่ ADMIT
        ไม่ต้องรอ chain
        คำขออื่นจึงจองเกินไม่ได้
    end note
    note right of STUCK
        trigger กันไม่ให้ปล่อยยอด
        ตอนที่งานยังไม่จบ
        MANUAL_REVIEW ก็ปล่อยไม่ได้
    end note
```

## เรื่องใหญ่ที่สุดของ feature นี้ · ยอดบวกกันได้

ชุดก่อนๆ กันของซ้ำด้วย partial unique index

```sql
CREATE UNIQUE INDEX uq_reservation_exclusive
  ON reservation (subject_type, subject_id) WHERE released_at IS NULL;
```

ใช้กับ coupon หนึ่งใบได้ เพราะใบหนึ่งมีคนจองได้คนเดียว
แต่ใช้กับยอด point **ไม่ได้** — ร้านที่มี 1000 point ต้องโอนให้ลูกค้าหลายคนพร้อมกันได้

ถ้าคง `POINT_BALANCE` ไว้ใน index นั้น ร้านจะโอนได้ครั้งละหนึ่งรายการเท่านั้น
ชุดนี้จึง **แคบ index ลงเหลือเฉพาะชนิดที่เป็นของชิ้นเดียว** ตามที่ RFD 9 Q4 เสนอไว้

```sql
CREATE UNIQUE INDEX uq_reservation_exclusive
  ON reservation (subject_type, subject_id)
  WHERE released_at IS NULL
    AND subject_type IN ('COUPON_UNIT','LISTING','ESCROW');
```

**T4 กับ T8 คือคู่ที่พิสูจน์ว่าการแคบนี้ถูกต้อง** — T4 ยืนยันว่าจองยอด point พร้อมกันได้
T8 ยืนยันว่า coupon ยังจองซ้อนไม่ได้เหมือนเดิม ถ้าแคบเกินไป T8 จะแดง


## แล้วอะไรกันไม่ให้จองเกินยอด

trigger ที่ล็อกเฉพาะ subject นั้น แล้วตรวจผลรวม

```sql
PERFORM pg_advisory_xact_lock(hashtextextended(NEW.subject_id, 0));

v_avail := f_available_points(v_pt, v_kind, v_holder, now());
IF NEW.amount > v_avail THEN RAISE EXCEPTION ...
```

`pg_advisory_xact_lock` ครอบแค่ key เดียว จึงไม่กันการโอนของ point type อื่นหรือร้านอื่น
ต่างจาก `LOCK TABLE` ที่จะทำให้ทั้งระบบรอกัน

**และโค้ดฝั่ง service ไม่เช็คเองว่ายอดพอไหม** — ถ้าเช็คด้วย `SELECT` ก่อนแล้วค่อย `INSERT`
จะมีช่องให้คำขออื่นแทรกระหว่างทาง · ปล่อยให้ trigger เป็นตัวตัดสิน แล้วแปลง error เป็น `422`

```
T3  จอง 1001 ทั้งที่ใช้ได้ 1000        → ถูกปฏิเสธ
T4  จอง 400 แล้ว 300 พร้อมกัน         → ได้ · เหลือ 300
T5  จองเพิ่ม 301 ทั้งที่เหลือ 300        → ถูกปฏิเสธ
```


## ยอด point ไม่มีคอลัมน์ "ยอดคงเหลือ" ที่ไหนเลย

point หมดอายุได้ และหมดอายุโดยไม่มี event บน chain (RFD 10)
ยอดจึงเก็บแยกเป็น bucket ตาม epoch ที่ได้รับ

```
ยอดที่ใช้ได้ = Σ bucket ที่ expires_at ยังไม่ถึง − Σ reservation ที่ยังไม่ปล่อย
```

คำนวณตอน query ทุกครั้ง · ถ้าเก็บผลลัพธ์ไว้ ค่าจะผิดทันทีที่เวลาเดินผ่านวันหมดอายุ
โดยไม่มีอะไรมากระตุ้นให้อัปเดต

**T20 บังคับข้อนี้ที่โครงสร้าง** — ตรวจว่าตาราง `point_balance_bucket`
ไม่มีคอลัมน์ชื่อไหนที่สื่อถึงยอดสำเร็จรูป (`available` `balance` `total` `remaining`)
ใครเผลอเพิ่มเข้ามา test แดงทันที

`expires_at` เป็นฟังก์ชันบริสุทธิ์ของ (เวลาที่ได้รับ, ค่าคงที่ของ contract)
จึง rebuild projection กี่ครั้งก็ได้ค่าเดิม


## ปล่อยยอดที่จองไว้เมื่อไหร่

| operation status | ยอดที่จองไว้ |
|---|---|
| `PENDING` `SUBMITTED` `CONFIRMED` | ยังถูกกันอยู่ |
| `FINALIZED` | ปล่อย · ยอดถูกหักจริงแล้ว |
| `CHAIN_REVERTED` | ปล่อย · ยอดกลับมาใช้ได้ |
| `MANUAL_REVIEW` | **ยังถูกกันอยู่** · ต้องให้คนตัดสินก่อน |

ข้อนี้เดิมเป็นแค่ข้อตกลงใน RFD 9 · ชุดนี้ทำให้เป็นกฎที่ฐานข้อมูลบังคับ

```sql
CREATE TRIGGER trg_reservation_release_timing
  BEFORE UPDATE ON reservation
  FOR EACH ROW EXECUTE FUNCTION f_check_release_timing();
```

> trigger ตัวนี้เกิดจากการที่ **T18 แดงตอนรันครั้งแรก** — fixture ของ test เอง
> ปล่อยยอดตอน operation ยัง `PENDING` ซึ่งไม่มีอะไรห้ามไว้
> แทนที่จะแก้ test ให้ผ่าน จึงเติมกฎที่หายไปลงใน schema


## โอนเป็นชุด · หนึ่ง operation หลาย step

```
ผู้รับ 243 คน
  → operation 1 อัน      ← ผู้เรียกติดตามด้วย operationId เดียว
  → operation_step 3 อัน  ← 100 + 100 + 43
  → chain tx 3 ใบ
```

`recipient_count` จำกัดที่ 100 ต่อ step เพราะเกินกว่านั้น gas ต่อ tx เกิน block limit
บังคับด้วย `CHECK (recipient_count BETWEEN 1 AND 100)` ไม่ใช่แค่ค่าคงที่ในโค้ด

ถ้าบาง step สำเร็จแต่บาง step ล้ม → `MANUAL_REVIEW` · ยอดที่จองไว้ยังถูกกัน


## การหักยอดแบบ FIFO

ผู้ส่งถูกหักจาก bucket ที่ใกล้หมดอายุที่สุดก่อน (`ORDER BY expires_at`)

**ลำดับนี้ต้องตรงกับที่ contract ทำ** ไม่งั้นยอดในระบบกับบน chain จะเพี้ยนแบบสืบย้อนยาก
ยังไม่ได้ยืนยันกับ contract จริง — บันทึกไว้ที่ RFD 10 Q1


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

| กฎ | บังคับด้วย |
|---|---|
| จองเกินยอดที่ใช้ได้ไม่ได้ | trigger `trg_point_reservation_balance` + advisory lock |
| ปล่อยยอดก่อนงานจบไม่ได้ | trigger `trg_reservation_release_timing` |
| ยอด point จองพร้อมกันหลายรายการได้ | `uq_reservation_exclusive` ไม่ครอบ `POINT_BALANCE` |
| ของชิ้นเดียวยังจองซ้อนไม่ได้ | `uq_reservation_exclusive` ครอบ `COUPON_UNIT` `LISTING` `ESCROW` |
| bucket หมดอายุก่อนได้รับไม่ได้ | `CHECK (expires_at > received_at)` |
| หนึ่ง bucket ต่อ (ผู้ถือ, point type, epoch) | `uq_bucket` |
| step ละไม่เกิน 100 ผู้รับ | `CHECK (recipient_count BETWEEN 1 AND 100)` |
| ไม่มีคอลัมน์ยอดคงเหลือสำเร็จรูป | ตรวจโครงสร้างด้วย T20 |
| broadcast ไม่ได้ถ้า `raw_tx` ยังไม่ลงตาราง | `ck_rawtx_before_broadcast` |
| `nonce` ของ signer ใช้ซ้ำไม่ได้ | `uq_signer_nonce` |


### ตารางที่ pack นี้สร้าง

`merchant` `customer` `wallet` `signer` `point_type` `point_type_chain` `point_balance_bucket` `ledger_entry` `idempotency_key` `operation` `operation_step` `outbox` `reservation` `operation_event` `chain_event`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `POST` | `/v1/point-transfers` | โอน point ให้ลูกค้า | ต้องมี |
| `GET` | `/v1/point-balances` | ดูยอด point ของผู้ถือคนหนึ่ง | — |
| `GET` | `/v1/operations/{operationId}` | ดูสถานะงานโอน | ต้องมี |

## Acceptance criteria · 20 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | โอน point ซ้ำด้วย key เดิม → แถวที่สองได้ 0 rows | PASS |
| `T2` | bucket ที่หมดอายุไม่นับในยอดที่ใช้ได้ (รวม 1500 · ใช้ได้ 1000) | PASS |
| `T3` | จอง 1001 ทั้งที่ใช้ได้ 1000 → ถูกปฏิเสธ | PASS |
| `T4` | ร้านโอนให้หลายคนพร้อมกันได้ · จอง 400+300 เหลือ 300 | PASS |
| `T5` | จองเพิ่ม 301 ทั้งที่เหลือ 300 → ถูกปฏิเสธ | PASS |
| `T6` | ปล่อยจองก่อนงานจบไม่ได้ · พอ CHAIN_REVERTED แล้วคืน 400 → เหลือ 700 | PASS |
| `T7` | subject_id ที่ไม่ใช่รูปแบบ pt | kind |
| `T8` | จอง coupon ใบเดียวกันซ้อน → ยังถูกปฏิเสธเหมือนเดิม | PASS |
| `T9` | bucket ที่ expires_at อยู่ก่อน received_at → ถูกปฏิเสธ | PASS |
| `T10` | สร้าง bucket ซ้ำใน epoch เดิมของผู้ถือเดิม → ถูกปฏิเสธ | PASS |
| `T11` | ยอดติดลบหรือศูนย์เข้าไม่ได้ | PASS |
| `T12` | เก็บ uint256 สูงสุด (2^256-1) ได้ครบทุกหลัก | PASS |
| `T13` | โอน 243 คน = 3 step · step ที่เกิน 100 คน → ถูกปฏิเสธ | PASS |
| `T14` | เปลี่ยน step เป็น SUBMITTED โดยไม่มี raw_tx → ถูกปฏิเสธ | PASS |
| `T15` | ใช้ nonce เดิมของ signer ตัวเดิมซ้ำ → ถูกปฏิเสธ | PASS |
| `T16` | ทุก operation มียอด DEBIT เท่ากับ CREDIT (บัญชีคู่สมดุล) | PASS |
| `T17` | query เลือก bucket ที่ใกล้หมดอายุที่สุดก่อน | PASS |
| `T18` | ไม่มีการปล่อยจองของงานที่ยังไม่จบ (บังคับด้วย trigger) | PASS |
| `T19` | ไม่มี operation ที่ไม่มีใครมาทำ (orphan = 0) | PASS |
| `T20` | bucket ไม่มีคอลัมน์ยอดคงเหลือสำเร็จรูป · คิดตอน query เท่านั้น | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### ยังไม่ได้ทำในชุดนี้

1. **worker** — มีชั้น ADMIT และ projector · การเซ็นและ broadcast ยังไม่มีโค้ด
2. **ลำดับ FIFO ต้องยืนยันกับ contract** — ถ้า contract หัก bucket คนละลำดับ
ยอดในระบบกับบน chain จะเพี้ยน (RFD 10 Q1)
3. **ลูกค้าโอนต่อให้กันเอง** — RFD 9 ตัดสินว่า v1 ยังไม่ให้ และต้องบังคับที่ contract
ไม่ใช่ที่ API · ชุดนี้ยังไม่มีการบังคับนั้น
4. **การแจ้งเตือนก่อน point หมดอายุ** — เป็น query บน `expires_at` ตรงๆ ยังไม่มี endpoint
5. **unit test ฝั่ง TypeScript** — มีแต่ test ระดับ schema


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0505](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0505) | ยืนยัน schema และ acceptance ของ FEAT-05 บน schema รวม | [EP-05](Roadmap) | [7](Sprint-Plan) | 5 |
| [BE-0506](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0506) | POST /v1/point-transfers โอนแต้มเป็นชุด | [EP-05](Roadmap) | [7](Sprint-Plan) | 8 |
| [BE-0507](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0507) | worker และ projector ของการโอนแต้ม | [EP-05](Roadmap) | [7](Sprint-Plan) | 5 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
# 1 · สร้างฐานข้อมูล
createdb feat05
psql -d feat05 -v ON_ERROR_STOP=1 -f db/migration.sql

# 2 · พิสูจน์ว่า schema ให้สิ่งที่ RFD สัญญาไว้จริง
psql -d feat05 -f tests/acceptance.sql
#    ทุกแถวต้อง PASS · รันซ้ำกี่รอบก็ได้ ไม่ทิ้งข้อมูลไว้

# 3 · entity
export DATABASE_URL="postgresql://localhost/feat05"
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
| RFD 9 | Point Issuance & Transfer · การจอง · batch · **Q4 การแคบ index** |
| RFD 10 | Expirable Points · bucket · FIFO · Q1 |
| RFD 14 | Money · base units · string บน wire |
| FEAT-04 | `point_type` ต้อง `LIVE` ก่อน · `point_type_chain` ให้ค่า epoch |
| `data-model-v1` | Group A · Group B · Group D |



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
