# FEAT-04 · Create Point Type

> แต้มและคูปอง · 12 ตาราง · 17 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 12 | 26 | 2 | 2 | **17** ผ่านทั้งหมด | 4 | 2 |

### FEAT-04 · Create Point Type · dev pack

ร้านประกาศ point ของตัวเอง แล้วระบบ deploy token ผ่าน factory บน chain

```
pack04/
├── api/openapi.yaml             OpenAPI 3.1 · validate ผ่าน
├── db/migration.sql             DDL · รันบน PostgreSQL 16 จริงแล้ว
├── db/schema.prisma             entity · ตรงกับ DB ทุกคอลัมน์
├── src/types.ts                 type ที่ใช้ร่วมกัน · tsc strict ผ่าน
├── src/point-type.service.ts    ชั้น ADMIT + projector
├── tests/acceptance.sql         17 ข้อรับประกัน · PASS 17 FAIL 0
└── diagrams/                    sequence · ER · state
```

**17** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **12** ตารางที่รันจริง · **26** index · **2** trigger · **2** ฟังก์ชัน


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
    Note over C,D: ADMIT · api · transaction เดียว ไม่มี external call
    C->>+A: POST /v1/point-types · Idempotency-Key · { name, symbol, decimals }
    A->>A: validate · symbol ตัวใหญ่ 2-11 · decimals 0-30
    A->>+D: BEGIN
    A->>D: INSERT idempotency_key ON CONFLICT DO NOTHING
    alt 0 rows · เคยเห็น key นี้
        D-->>A: แถวเดิม → 409 หรือ replay
    else 1 row · ครั้งแรก
        A->>D: INSERT point_type · status REQUESTED
        Note right of D: trigger เช็คว่าร้าน ACTIVE<br/>ไม่ใช่แค่ guard ใน api
        Note right of D: uq_point_symbol · uq_point_name<br/>ชนตรงนี้ → 409 ไม่ต้อง SELECT ก่อน
        A->>D: INSERT operation POINT_TYPE_CREATE · PENDING
        A->>D: INSERT operation_step 1 createPointToken
        A->>D: INSERT outbox · point.type.create.v1
        A->>D: UPDATE idempotency_key SET response 202
        D-->>-A: COMMIT
    end
    end
    A-->>-C: 202 { pointTypeId, status REQUESTED, operationId }
    Note over C,A: ชื่อและ symbol ถูกจองแล้ว แม้ chain ยังไม่ทำอะไร

    Note over W,N: DEPLOY · worker · หนึ่ง tx
    W->>+D: claim outbox WHERE sent_at IS NULL FOR UPDATE SKIP LOCKED
    D-->>-W: operation
    W->>D: SELECT next_nonce FROM signer FOR UPDATE
    W->>W: build raw_tx · factory.createPointToken(name, symbol, decimals)
    W->>D: UPDATE step 1 SET raw_tx nonce · COMMIT ก่อน broadcast
    W->>+N: eth_sendRawTransaction
    N-->>-W: tx_hash
    W->>D: UPDATE step 1 → SUBMITTED

    Note over I,N: OBSERVE · indexer · instance เดียว
    I->>+N: eth_getLogs fromBlock = cursor
    N-->>-I: PointTokenCreated · address, genesis, epoch
    I->>D: INSERT chain_event ON CONFLICT (tx_hash, log_index) DO NOTHING
    I->>D: UPDATE indexer_cursor · transaction เดียวกัน

    Note over P,D: PROJECT · เขียนสองตารางคนละความหมาย
    P->>+D: chain_event WHERE applied_at IS NULL
    D-->>-P: event
    alt step FINALIZED · ผ่าน N block และ block_hash ยังอยู่
        P->>D: INSERT point_type_chain · address, genesis_at, epoch_seconds
        Note right of D: ค่าทั้งหมด derive จาก event<br/>ห้ามอ่านจาก point_type มาใส่
        P->>D: UPDATE point_type → LIVE · live_at
        P->>D: operation → FINALIZED
    else deploy ล้ม
        P->>D: UPDATE point_type → FAILED
        Note right of D: partial index ปล่อยชื่อคืน<br/>ร้านใช้ชื่อเดิมสร้างใหม่ได้
        P->>D: operation → CHAIN_REVERTED
    end

    C->>+A: GET /v1/point-types/id
    A->>D: SELECT point_type LEFT JOIN point_type_chain
    A-->>-C: { status LIVE, chain: { contractAddress, genesisAt, epochSeconds } }
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    MERCHANT        ||--o{ POINT_TYPE : "ออก point ของตัวเอง"
    POINT_TYPE      ||--o| POINT_TYPE_CHAIN : "มีได้เมื่อ deploy เสร็จ"
    IDEMPOTENCY_KEY ||--o| OPERATION : "ชี้ไปที่"
    OPERATION       ||--|| OPERATION_STEP : "หนึ่ง tx"
    OPERATION       ||--|| OUTBOX : "ปลุก worker"
    OPERATION       ||--o{ OPERATION_EVENT : "ทุกการเปลี่ยน"
    SIGNER          ||--o{ OPERATION_STEP : "เซ็นให้"
    CHAIN_EVENT     ||--o| OPERATION_STEP : "จับคู่ด้วย tx_hash"

    POINT_TYPE {
        text id PK
        text merchant_id FK
        text name UK "ซ้ำในร้านไม่ได้ ถ้ายังไม่ FAILED"
        text symbol UK "ตัวใหญ่ 2-11 ตัว"
        smallint decimals "0-30 · ใช้ตอนแสดงผล"
        enum status "REQUESTED LIVE FAILED RETIRED"
        timestamptz live_at
    }
    POINT_TYPE_CHAIN {
        text point_type_id PK
        bytea contract_address UK "แก้ไม่ได้หลังเขียน"
        bigint deployed_block
        bytea deployed_tx_hash
        timestamptz genesis_at "จุดเริ่มนับ epoch"
        int epoch_seconds "ความยาวหนึ่ง epoch"
        int validity_epochs "ใช้ได้กี่ epoch"
    }
    OPERATION {
        text id PK
        text actor_scope "merchant:mch_xxx"
        enum kind "POINT_TYPE_CREATE"
        enum status "PENDING..FINALIZED"
        text subject_id UK "point_type_id · กันสั่งซ้อน"
    }
    OPERATION_STEP {
        text id PK
        text operation_id FK
        int step_index "1 createPointToken"
        bytea signer_address FK
        bigint nonce UK
        bytea raw_tx "COMMIT ก่อน broadcast"
        bytea tx_hash UK
    }
    OUTBOX {
        text id PK
        text operation_id FK
        text topic "point.type.create.v1"
        timestamptz sent_at "null = ยังไม่มีใครหยิบ"
    }
    CHAIN_EVENT {
        text id PK
        bytea tx_hash UK
        int log_index UK
        bytea block_hash
        timestamptz applied_at
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction LR
    [*] --> REQUESTED : COMMIT ของ ADMIT สำเร็จ · คืน 202
    REQUESTED --> LIVE : deploy FINALIZED · มีแถวใน point_type_chain
    REQUESTED --> FAILED : deploy ล้ม หรือ MANUAL_REVIEW
    FAILED --> [*]
    LIVE --> RETIRED : ร้านเลิกใช้
    RETIRED --> [*]
    note right of REQUESTED
        ชื่อและ symbol ถูกจองแล้ว
        แต่ยังออก point ไม่ได้
        ยังไม่มี contract address
    end note
    note right of FAILED
        partial unique index ปล่อยชื่อคืน
        ร้านใช้ชื่อเดิมสร้างใหม่ได้
    end note
    note right of RETIRED
        ยอดที่ลูกค้าถืออยู่ไม่หาย
        แค่ออกเพิ่มไม่ได้
    end note
```

## การตัดสินใจหลัก · แยกเป็นสองตาราง

| ตาราง | ค่ามาจากไหน | เขียนโดย | ลบทิ้งแล้ว replay ได้ไหม |
|---|---|---|---|
| `point_type` | ร้านเป็นคนพิมพ์ | api ตอน ADMIT | **ไม่ได้** |
| `point_type_chain` | chain | projector | ได้เสมอ |

ถ้ารวมเป็นตารางเดียว ตารางนั้นจะ rebuild ไม่ได้ เพราะชื่อ `"แต้มสะสมสุขใจ"` ไม่ได้อยู่บน chain
ซึ่งผิดกฎของ Group D ที่ว่า *ลบทิ้งทั้งตาราง แล้ว replay `chain_event` ใหม่ ต้องได้ค่าเดิมเป๊ะ* (RFD 6 §3.2)

แยกแล้วแต่ละตารางมีเจ้าของคนเดียวและกฎการกู้คืนที่ชัดเจน

```
rebuild projection:
  TRUNCATE point_type_chain          ← ทำได้
  TRUNCATE point_type                ← ห้ามทำ · ชื่อหาย
  replay chain_event
  → point_type_chain กลับมาครบ
```

**T17 บังคับข้อนี้ที่ระดับโครงสร้าง** — ตรวจว่า `point_type_chain` ไม่มีคอลัมน์ `name`
`symbol` `decimals` `status` หรือ `merchant_id` เลย ถ้าวันหนึ่งมีคนย้ายคอลัมน์มาใส่ test แดงทันที


## ทำไมคืน 202 ไม่ใช่ 201

ต่างจาก FEAT-01 ที่คืน `201` ได้ เพราะร้านมีตัวตนและล็อกอินได้โดยไม่ต้องรอ chain

point type ที่ยังไม่มี contract คือ point type ที่ **ใช้ไม่ได้** ไม่มีอะไรจะส่งคืนก่อน
จึงคืน `202` พร้อม `operationId` และ `status: REQUESTED`

แต่ **ชื่อและ symbol ถูกจองทันทีที่ ADMIT** ไม่ต้องรอ chain — ร้านจะได้ไม่เสียชื่อ
ให้คนอื่นระหว่างรอ และถ้า deploy ล้ม ชื่อถูกปล่อยคืนโดยอัตโนมัติ

```sql
CREATE UNIQUE INDEX uq_point_symbol
  ON point_type (merchant_id, symbol) WHERE status <> 'FAILED';
```

`WHERE status <> 'FAILED'` คือสิ่งที่ทำให้การปล่อยคืนเกิดขึ้นเอง
ไม่ต้องมี job ไปลบแถว และประวัติว่าเคยพยายามสร้างแล้วล้มยังอยู่ครบ


## ไม่ SELECT มาเช็คชื่อซ้ำก่อน

```ts
// ไม่ทำแบบนี้
const exists = await tx.pointType.findFirst({ where: { merchantId, symbol } })
if (exists) throw new Conflict('SYMBOL_TAKEN')
await tx.pointType.create({ ... })        // ← ช่องว่างตรงนี้
```

ระหว่าง `findFirst` กับ `create` มีช่องให้ request อื่นแทรกเข้ามาได้เสมอ
ชุดนี้ปล่อยให้ unique index เป็นตัวตัดสิน แล้วแปลง error เป็น `409`
โดยดูชื่อ constraint ว่าชนที่ `uq_point_symbol` หรือ `uq_point_name`

เป็นรูปแบบเดียวกับที่ใช้กับ `idempotency_key` ใน RFD 3 — **ให้ฐานข้อมูลตัดสิน
ไม่ใช่โค้ดเช็คแล้วหวังว่าไม่มีใครแทรก**


## ร้านต้อง ACTIVE ก่อน · บังคับด้วย trigger

```sql
CREATE TRIGGER trg_point_type_merchant_active
  BEFORE INSERT ON point_type
  FOR EACH ROW EXECUTE FUNCTION f_merchant_must_be_active();
```

`CHECK` อ้างตารางอื่นไม่ได้ จึงใช้ trigger แทน
ผลคือร้านที่ยังอยู่ `PENDING` จาก FEAT-01 สร้าง point type ไม่ได้
ไม่ว่าจะเรียกผ่าน API, ผ่าน script, หรือ `INSERT` ตรงใน psql


## ค่า epoch กับการหมดอายุ (RFD 10)

`point_type_chain` เก็บสามค่าที่อ่านจาก contract ตอน deploy

```
genesis_at       จุดเริ่มนับ epoch
epoch_seconds    ความยาวหนึ่ง epoch
validity_epochs  point ที่ได้รับใช้ได้กี่ epoch
```

วันหมดอายุของ point ก้อนหนึ่งคำนวณจากสามค่านี้ **ไม่ใช่จากเวลาที่รัน**

```ts
expiryOf(p, receivedAt) = genesis_at + (epochOf(receivedAt) + validity_epochs) × epoch_seconds
```

นี่คือเหตุผลที่ ERC-7818 ซึ่งหมดอายุโดยไม่มี event บน chain ยังไม่ทำลายกฎ replay
`expires_at` เป็นฟังก์ชันบริสุทธิ์ของ (event, ค่าคงที่) — rebuild กี่ครั้งก็ได้ค่าเดิม

**trigger `trg_point_chain_immutable` กันไม่ให้แก้สามค่านี้หลังถูกเขียน**
ถ้าแก้ได้ ยอดที่คำนวณไว้แล้วทั้งหมดจะเปลี่ยนความหมายย้อนหลัง


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

| กฎ | บังคับด้วย |
|---|---|
| ร้านที่ยังไม่ `ACTIVE` สร้าง point type ไม่ได้ | trigger `trg_point_type_merchant_active` |
| ค่าที่มาจาก chain แก้ไม่ได้หลังเขียน | trigger `trg_point_chain_immutable` |
| symbol ต้องเป็นตัวใหญ่ล้วน 2–11 ตัว | `CHECK (symbol ~ '^[A-Z][A-Z0-9]{1,10}$')` |
| `decimals` อยู่ในช่วง 0–30 | `CHECK (decimals BETWEEN 0 AND 30)` |
| ชื่อและ symbol ซ้ำในร้านเดียวไม่ได้ | `uq_point_symbol` · `uq_point_name` |
| deploy ล้มแล้วชื่อถูกปล่อยคืน | `WHERE status <> 'FAILED'` ใน partial index |
| contract address ผูกกับ point type เดียว | `uq_point_chain_address` |
| point type อันเดียวสั่ง deploy ซ้อนไม่ได้ | `uq_point_deploy_inflight` |
| ค่า epoch ต้องเป็นบวก | `CHECK (epoch_seconds > 0)` |


### ตารางที่ pack นี้สร้าง

`merchant` `wallet` `signer` `point_type` `point_type_chain` `idempotency_key` `operation` `operation_step` `outbox` `operation_event` `chain_event` `indexer_cursor`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `POST` | `/v1/point-types` | ประกาศ point type ใหม่ | ต้องมี |
| `GET` | `/v1/point-types` | ดู point type ทั้งหมดของร้าน | — |
| `GET` | `/v1/point-types/{pointTypeId}` | ดู point type หนึ่งอัน | — |
| `GET` | `/v1/operations/{operationId}` | ดูสถานะงาน deploy | ต้องมี |

## Acceptance criteria · 17 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | สร้าง point type ซ้ำด้วย key เดิม → แถวที่สองได้ 0 rows | PASS |
| `T2` | ร้านที่ status ยังไม่ ACTIVE สร้าง point type ไม่ได้ | PASS |
| `T3` | symbol ที่เป็นตัวเล็ก สั้นไป หรือมีช่องว่าง → ถูกปฏิเสธ | PASS |
| `T4` | decimals เกิน 30 หรือติดลบ → ถูกปฏิเสธ | PASS |
| `T5` | ร้านเดียวกันใช้ symbol ซ้ำ → ถูกปฏิเสธ | PASS |
| `T6` | ชื่อเดียวกันที่มีช่องว่างหน้าหลัง → ถูกปฏิเสธ | PASS |
| `T7` | deploy ล้มแล้วใช้ชื่อและ symbol เดิมสร้างใหม่ได้ | PASS |
| `T8` | สั่ง deploy point type เดิมซ้อนกัน → ถูกปฏิเสธ | PASS |
| `T9` | แก้ contract_address ของ point type ที่ deploy แล้ว → ถูกปฏิเสธ | PASS |
| `T10` | contract address เดียวกันผูกกับสอง point type → ถูกปฏิเสธ | PASS |
| `T11` | epoch_seconds หรือ validity_epochs เป็น 0 → ถูกปฏิเสธ | PASS |
| `T12` | เปลี่ยน step เป็น SUBMITTED โดยไม่มี raw_tx → ถูกปฏิเสธ | PASS |
| `T13` | topic ที่ไม่มีเวอร์ชันต่อท้าย → ถูกปฏิเสธ | PASS |
| `T14` | อ่าน log ช่วงเดิมซ้ำ → chain_event ไม่เกิดแถวซ้ำ | PASS |
| `T15` | ไม่มี point type ที่ LIVE แต่ยังไม่มี contract | PASS |
| `T16` | ไม่มี operation ที่ไม่มีใครมาทำ (orphan = 0) | PASS |
| `T17` | point_type_chain ไม่มีคอลัมน์ที่มาจากร้าน · replay ได้ทั้งตาราง | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### ยังไม่ได้ทำในชุดนี้

1. **worker** — ชุดนี้มีชั้น ADMIT และโครง projector · การเซ็นและ broadcast ยังไม่มีโค้ด
2. **ABI ของ factory** — `createPointToken(name, symbol, decimals)` เป็นข้อกำหนดที่ contract ต้องมี
ยังไม่มีของจริง และยังไม่ยืนยันว่า event ปล่อย `genesis_at` `epoch_seconds` ออกมาด้วยหรือไม่
ถ้าไม่ปล่อย ต้องอ่านด้วย `eth_call` ซึ่งทำให้ projector ไม่ pure (RFD 10 Q2)
3. **`RETIRED`** — enum มีแล้ว แต่ยังไม่มี endpoint
4. **การออก point** — อยู่ใน FEAT-05
5. **unit test ฝั่ง TypeScript** — มีแต่ test ระดับ schema


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0501](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0501) | ยืนยัน schema และ acceptance ของ FEAT-04 บน schema รวม | [EP-05](Roadmap) | [6](Sprint-Plan) | 3 |
| [BE-0502](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0502) | POST /v1/point-types สร้างสกุลแต้ม | [EP-05](Roadmap) | [6](Sprint-Plan) | 5 |
| [BE-0503](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0503) | worker และ projector ของ point type | [EP-05](Roadmap) | [6](Sprint-Plan) | 5 |
| [BE-0504](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0504) | GET point types และสถานะงาน | [EP-05](Roadmap) | [7](Sprint-Plan) | 2 |
| [BE-0591](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0591) | ปิดช่องว่าง: RETIRED | [EP-05](Roadmap) | [7](Sprint-Plan) | 3 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
# 1 · สร้างฐานข้อมูล
createdb feat04
psql -d feat04 -v ON_ERROR_STOP=1 -f db/migration.sql

# 2 · พิสูจน์ว่า schema ให้สิ่งที่ RFD สัญญาไว้จริง
psql -d feat04 -f tests/acceptance.sql
#    ทุกแถวต้อง PASS · รันซ้ำกี่รอบก็ได้ ไม่ทิ้งข้อมูลไว้

# 3 · entity
export DATABASE_URL="postgresql://localhost/feat04"
npx prisma generate --schema db/schema.prisma
rm -rf typings/                 # ลบ stub ทิ้งหลัง generate
#    แล้วเอา "paths" ออกจาก tsconfig.json

# 4 · type check
npx tsc -p tsconfig.json
```


## อ้างอิง

| เอกสาร | ส่วนที่เกี่ยวข้อง |
|---|---|
| RFD 2 | Write Path · R1 R2 D1 D4 D9 |
| RFD 3 | Idempotency · D1 · scope `merchant:<id>` |
| RFD 6 | Projections · §3.2 กฎ replay · การแยกตาราง |
| RFD 9 | Point Issuance · การสร้าง point type |
| RFD 10 | Expirable Points · `genesis_at` `epoch_seconds` `validity_epochs` |
| RFD 14 | Money · `decimals` ใช้ที่ชั้นแสดงผลเท่านั้น |
| FEAT-01 | `merchant` ต้อง `ACTIVE` ก่อน |
| `data-model-v1` | Group A · Group B · Group D |



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
