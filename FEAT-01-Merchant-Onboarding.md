# FEAT-01 · Merchant Onboarding

> ตัวตนและการเข้าสู่ระบบ · 11 ตาราง · 14 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 11 | 26 | 0 | 0 | **14** ผ่านทั้งหมด | 3 | 1 |

### FEAT-01 · Merchant Onboarding · dev pack

สมัครร้านค้า แล้ว provision wallet บน chain เป็นงานแยกที่ตามมาทีหลัง

```
pack01/
├── api/openapi.yaml            OpenAPI 3.1 · validate ผ่าน
├── db/migration.sql            DDL · รันบน PostgreSQL 16 จริงแล้ว
├── db/schema.prisma            entity · ตรงกับ DB ทุกคอลัมน์
├── src/types.ts                type ที่ใช้ร่วมกัน · tsc strict ผ่าน
├── src/onboarding.service.ts   ชั้น ADMIT · โครงที่ต่อได้ทันที
├── tests/acceptance.sql        14 ข้อรับประกัน · PASS 14 FAIL 0
└── diagrams/                   sequence · ER · state
```

**14** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **11** ตารางที่รันจริง · **26** index · **0** trigger · **0** ฟังก์ชัน


## แผนภาพ

เขียนด้วย Mermaid · GitHub เรนเดอร์ให้เอง แก้ข้อความในนี้ได้ตรงๆ ไม่ต้องวาดใหม่

### เส้นทางของหนึ่งคำขอ

```mermaid
sequenceDiagram
    autonumber
    participant C as client
    participant A as api
    participant K as KMS
    participant D as PostgreSQL
    participant W as worker
    participant N as chain
    participant I as indexer

    Note over C,K: เตรียมของ · ยังไม่เปิด transaction
    C->>+A: POST /v1/merchants · Idempotency-Key · { name, admin }
    A->>A: ไม่มี header → 400 · ไม่สร้างให้เอง
    A->>A: normalize email · NFC → trim → lowercase
    A->>A: scope = anon:sha256(email ที่ normalize แล้ว)
    A->>A: fingerprint = sha256(canonical DTO) · ไม่มี salt
    A->>A: argon2id hash password · กินเวลาหลักร้อย ms
    A->>+K: createKey merchant:<email>
    K-->>-A: { address, key_ref } · private key ไม่เคยออกจาก KMS

    rect rgb(248,249,250)
    Note over A,D: ADMIT · transaction เดียว · ทุกแถวหรือไม่มีเลย
    A->>+D: BEGIN
    A->>D: INSERT idempotency_key ON CONFLICT DO NOTHING
    alt 0 rows · เคยเห็น key นี้
        D-->>A: แถวเดิม
        A->>A: fingerprint ต่าง → 409 · ตรง → replay response เดิม
    else 1 row · ครั้งแรก
        A->>D: INSERT merchant · status PENDING
        A->>D: INSERT merchant_admin · argon2id hash
        Note right of D: uq_admin_email บน email_normalized<br/>อีเมลซ้ำชนตรงนี้ → 409
        A->>D: INSERT wallet · address + key_ref · ไม่มีคอลัมน์ private key
        A->>D: INSERT operation MERCHANT_PROVISION · PENDING
        A->>D: INSERT operation_step 1 whitelist · 2 setApprovalForAll
        A->>D: INSERT outbox · merchant.provision.v1
        A->>D: UPDATE idempotency_key SET response 201
        D-->>-A: COMMIT
    end
    end

    A-->>-C: 201 { merchantId, wallet.address, provisioning.operationId }
    Note over C,A: ร้านมีตัวตนแล้ว ล็อกอินได้ · แต่ยังออก point/coupon ไม่ได้

    Note over W,N: PROVISION · worker · เป็นงานแยกที่ตามมา
    W->>+D: claim outbox WHERE sent_at IS NULL FOR UPDATE SKIP LOCKED
    D-->>-W: operation
    W->>D: SELECT next_nonce FROM signer FOR UPDATE
    W->>W: build raw_tx · whitelistMerchant(address)
    W->>+K: sign ด้วย key_ref ของ signer
    K-->>-W: signed raw_tx
    W->>D: UPDATE step 1 SET raw_tx nonce · COMMIT ก่อน broadcast
    W->>+N: eth_sendRawTransaction
    N-->>-W: tx_hash
    W->>D: UPDATE step 1 → SUBMITTED

    Note over I,N: OBSERVE · indexer · instance เดียว
    I->>+N: eth_getLogs fromBlock = cursor
    N-->>-I: logs
    I->>D: INSERT chain_event ON CONFLICT (tx_hash, log_index) DO NOTHING
    I->>D: UPDATE indexer_cursor · transaction เดียวกัน

    Note over W,D: step 1 FINALIZED แล้วจึงเริ่ม step 2
    W->>D: step 1 → FINALIZED เมื่อผ่าน N block และ block_hash ยังอยู่
    W->>+N: setApprovalForAll
    N-->>-W: tx_hash
    alt ทั้งสอง step FINALIZED
        W->>D: merchant → ACTIVE · activated_at = now()
        W->>D: operation → FINALIZED · INSERT webhook_delivery
        Note right of W: ACTIVE เขียนได้จาก projector เท่านั้น
    else step ใด step หนึ่งล้ม
        W->>D: operation → CHAIN_REVERTED หรือ MANUAL_REVIEW
        Note right of W: ร้านยังอยู่ที่ PENDING<br/>ข้อมูลไม่หาย สั่ง provision ใหม่ได้
    end

    C->>+A: GET /v1/merchants/id
    A->>D: SELECT merchant · อ่าน projection ไม่อ่าน chain
    A-->>-C: { status ACTIVE, wallet.ready true }
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    MERCHANT        ||--o{ MERCHANT_ADMIN : "มีแอดมินหลายคน"
    MERCHANT        ||--|| WALLET : "ถือหนึ่งใบ"
    IDEMPOTENCY_KEY ||--o| OPERATION : "ชี้ไปที่"
    OPERATION       ||--o{ OPERATION_STEP : "2 ขั้น"
    OPERATION       ||--|| OUTBOX : "ปลุก worker"
    OPERATION       ||--o{ OPERATION_EVENT : "ทุกการเปลี่ยน"
    SIGNER          ||--o{ OPERATION_STEP : "เซ็นให้"
    CHAIN_EVENT     ||--o| OPERATION_STEP : "จับคู่ด้วย tx_hash"

    MERCHANT {
        text id PK
        text name
        enum status "PENDING ACTIVE SUSPENDED CLOSED"
        timestamptz created_at
        timestamptz activated_at "มีค่าก็ต่อเมื่อ ACTIVE"
    }
    MERCHANT_ADMIN {
        text id PK
        text merchant_id FK
        text email "ค่าที่ผู้ใช้พิมพ์"
        text email_normalized UK "NFC trim lowercase"
        text password_hash "argon2id เท่านั้น"
        text display_name
    }
    WALLET {
        text id PK
        bytea address UK
        text key_ref "ชี้ไป KMS"
        enum owner_kind UK "MERCHANT CUSTOMER PLATFORM"
        text owner_id UK
    }
    SIGNER {
        bytea address PK "ของระบบใหม่เท่านั้น"
        text key_ref
        bigint next_nonce
        boolean enabled
    }
    IDEMPOTENCY_KEY {
        text id PK
        text scope UK "anon:sha256(email)"
        text key UK "uuid จาก client"
        bytea fingerprint "sha256 ของ DTO"
        int response_status
        jsonb response_body
        timestamptz expires_at "72 ชม"
    }
    OPERATION {
        text id PK
        text actor_scope
        enum kind "MERCHANT_PROVISION"
        enum status "PENDING..FINALIZED"
        text subject_id UK "merchant_id · กันสั่งซ้อน"
        jsonb payload
    }
    OPERATION_STEP {
        text id PK
        text operation_id FK
        int step_index "1 whitelist · 2 approval"
        bytea signer_address FK
        bigint nonce UK
        bytea raw_tx "COMMIT ก่อน broadcast"
        bytea tx_hash UK
        enum status
    }
    OUTBOX {
        text id PK
        text operation_id FK
        text topic "merchant.provision.v1"
        timestamptz sent_at "null = ยังไม่มีใครหยิบ"
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PENDING : COMMIT ของการสมัครสำเร็จ · คืน 201
    PENDING --> ACTIVE : provision ทั้ง 2 step FINALIZED
    PENDING --> PENDING : provision ล้ม · สั่งใหม่ได้
    ACTIVE --> SUSPENDED : admin ระงับ
    SUSPENDED --> ACTIVE : ปลดระงับ
    ACTIVE --> CLOSED : ปิดร้าน
    SUSPENDED --> CLOSED : ปิดร้าน
    CLOSED --> [*]
    note right of PENDING
        ล็อกอินได้ แก้โปรไฟล์ได้
        ยังออก point หรือ coupon ไม่ได้
        endpoint ที่ต้องใช้ chain ตอบ 422
    end note
    note right of ACTIVE
        เขียนได้จาก projector เท่านั้น
        ไม่มี endpoint ไหนตั้งค่านี้เองได้
    end note
```

## การตัดสินใจที่สำคัญที่สุดของ feature นี้ · 201 ไม่ใช่ 202

ไล่ดูทีละอย่างว่าตอนสมัครมีอะไรต้องทำบน chain จริงบ้าง

| ขั้นตอน | เป็น tx บน chain ไหม |
|---|---|
| สร้าง key ที่ KMS | ไม่ · เป็น API call ธรรมดา |
| คำนวณ address จาก public key | ไม่ · คำนวณได้ทันที |
| `whitelistMerchant` | ใช่ |
| `setApprovalForAll` ให้ marketplace | ใช่ |

สองอย่างแรกจบใน request ได้ · สองอย่างหลัง **ไม่จำเป็นต้องเสร็จก่อนร้านมีตัวตน**

จึงคืน `201` พร้อม `merchantId` และ `wallet.address` ทันที แล้วแยก provision เป็น `operation`
ที่ commit พร้อมกันใน transaction เดียว · ร้านล็อกอินและแก้โปรไฟล์ได้เลยโดยไม่ต้องรอ chain

**เงื่อนไขสองข้อที่ทำให้ `201` ไม่เป็นคำโกหก**

1. `merchant.status` เป็น `PENDING` · `ACTIVE` เขียนได้จาก projector เท่านั้น
2. endpoint ที่ต้องใช้ chain ตอบ `422 MERCHANT_WALLET_NOT_READY` จนกว่า provision จะ `FINALIZED`


## ลำดับที่ห้ามสลับ

```
1  validate DTO
2  normalize email · NFC → trim → lowercase
3  fingerprint = sha256(canonical DTO)         ← ไม่มี salt ไม่มี HMAC
4  argon2id hash password                      ← หลักร้อย ms
5  KMS createKey                               ← network call
   ─────────────────── BEGIN ───────────────────
6  INSERT idempotency_key ON CONFLICT DO NOTHING   ← สเตตเมนต์แรกเสมอ
7  merchant → merchant_admin → wallet
8  operation → operation_step ×2 → outbox → operation_event
9  UPDATE idempotency_key SET response 201
   ─────────────────── COMMIT ──────────────────
10 ตอบ 201
```

**ข้อ 4 กับ 5 อยู่นอก transaction** เพราะ argon2id กินเวลา และ KMS เป็น external call
ถือ DB transaction ค้างระหว่างรอ network คือ outage ที่รอเวลาเกิด (RFD 4 D3)

ราคาที่จ่ายคือ ถ้าพังหลังข้อ 5 จะเหลือ key กำพร้าใน KMS — ยอมรับได้
key ที่ไม่มีใครใช้ไม่ทำให้ระบบผิด ตรงข้ามกับร้านที่ไม่มี key


## สิ่งที่ feature นี้แก้จากระบบเดิม

| ปัญหาเดิม | แก้ด้วย |
|---|---|
| F12 · เก็บ private key ที่เข้ารหัส AES ไว้ใน DB | `wallet` มีแค่ `address` + `key_ref` · key อยู่ใน KMS |
| F12 · `bcrypt(10)` | argon2id · บังคับด้วย `CHECK` ไม่ใช่ convention |
| F2 · ไม่มี idempotency เลยทั้ง repo | `uq_idem` บน `(scope, key)` · scope ตอนสมัครเป็น `anon:<hash>` |
| F13 · `wallet` เก็บ key ที่เข้ารหัสไว้ในฐานข้อมูล | T3 ทำให้คอลัมน์แบบนั้นเพิ่มเข้ามาไม่ได้โดยไม่มีใครรู้ |


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

| กฎ | บังคับด้วย | ที่มา |
|---|---|---|
| `wallet` ไม่มีคอลัมน์ private key | ไม่มีคอลัมน์นั้นอยู่จริง · T3 ตรวจโครงสร้างตาราง | RFD 4 L6 |
| password ต้องเป็น argon2id | `CHECK (password_hash LIKE '$argon2id$%')` | RFD 8 D7 |
| อีเมลเดียวกันที่พิมพ์ต่างกัน สมัครซ้ำไม่ได้ | `uq_admin_email` บน `email_normalized` | RFD 8 §3.3 |
| ร้าน `ACTIVE` ต้องมี `activated_at` | `ck_merchant_active` | RFD 8 §3.4 |
| ร้านหนึ่งมีงาน provision ค้างทีละงานเดียว | `uq_provision_inflight` partial unique index | — |
| `topic` ต้องมีเวอร์ชันต่อท้าย | `CHECK (topic ~ '\.v[0-9]+$')` | RFD 7 D9 |
| `nonce` ของ signer ตัวหนึ่งใช้ซ้ำไม่ได้ | `uq_signer_nonce` | RFD 4 §3.6 |
| broadcast ไม่ได้ถ้า `raw_tx` ยังไม่ลงตาราง | `ck_rawtx_before_broadcast` | RFD 2 R2 |

**T3 น่าสนใจเป็นพิเศษ** — มันไม่ได้ตรวจข้อมูล แต่ query `information_schema` เพื่อยืนยันว่า
ตาราง `wallet` ไม่มีคอลัมน์ชื่อไหนเลยที่สื่อถึง private key, secret, mnemonic, seed หรือ cipher
ถ้าวันหนึ่งมีคนเผลอเพิ่มคอลัมน์แบบนั้น test จะแดงทันที


### ตารางที่ pack นี้สร้าง

`merchant` `merchant_admin` `wallet` `signer` `idempotency_key` `operation` `operation_step` `outbox` `operation_event` `chain_event` `indexer_cursor`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `POST` | `/v1/merchants` | สมัครร้านค้า | ต้องมี |
| `GET` | `/v1/merchants/{merchantId}` | ดูข้อมูลร้าน | — |
| `GET` | `/v1/operations/{operationId}` | ดูสถานะงาน provision | ต้องมี |

## Acceptance criteria · 14 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | กดสมัครซ้ำด้วย key เดิม → แถวที่สองได้ 0 rows ไม่ throw | PASS |
| `T2` | อีเมลเดียวกันที่พิมพ์ตัวใหญ่/มีช่องว่าง → ถูกปฏิเสธ | PASS |
| `T3` | ตาราง wallet ไม่มีคอลัมน์ที่เก็บ private key เลย | PASS |
| `T4` | password ที่เป็น bcrypt หรือ plaintext เข้าฐานข้อมูลไม่ได้ | PASS |
| `T5` | ตั้งร้านเป็น ACTIVE โดยไม่มี activated_at → ถูกปฏิเสธ | PASS |
| `T6` | สั่ง provision ร้านเดิมซ้อนกัน → ถูกปฏิเสธ | PASS |
| `T7` | topic ที่ไม่มีเวอร์ชันต่อท้าย → ถูกปฏิเสธ | PASS |
| `T8` | เปลี่ยน step เป็น SUBMITTED โดยไม่มี raw_tx → ถูกปฏิเสธ | PASS |
| `T9` | ใช้ nonce เดิมของ signer ตัวเดิมซ้ำ → ถูกปฏิเสธ | PASS |
| `T10` | ส่ง raw_tx ไบต์เดิมซ้ำ → tx_hash ซ้ำถูกปฏิเสธ | PASS |
| `T11` | ร้านเดิมมี wallet ใบที่สองไม่ได้ · address ซ้ำไม่ได้ | PASS |
| `T12` | ไม่มี operation ที่ไม่มีใครมาทำ (orphan = 0) | PASS |
| `T13` | ไม่มีร้านที่ ACTIVE แต่ยังไม่มี wallet | PASS |
| `T14` | อ่าน log ช่วงเดิมซ้ำ → chain_event ไม่เกิดแถวซ้ำ | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### ยังไม่ได้ทำในชุดนี้

1. **worker** — ชุดนี้มีแค่ชั้น ADMIT ของ api · การเซ็น broadcast และ projector ยังไม่มีโค้ด
2. **ABI ของ contract ใหม่** — `whitelistMerchant` เป็นข้อกำหนดที่ contract ต้องมี ยังไม่มีของจริง
3. **การยืนยันอีเมล** — สมัครแล้วใช้ได้เลย ยังไม่มีขั้นยืนยัน
4. **`N` block ที่ถือว่า final** — ยังไม่มีใครตัดสิน (RFD 1 Q1)
5. **unit test ฝั่ง TypeScript** — มีแต่ test ระดับ schema


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0301](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0301) | ยืนยัน schema และ acceptance ของ FEAT-01 บน schema รวม | [EP-03](Roadmap) | [4](Sprint-Plan) | 3 |
| [BE-0302](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0302) | POST /v1/merchants สมัครร้านและตั้งคิว provision | [EP-03](Roadmap) | [4](Sprint-Plan) | 5 |
| [BE-0303](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0303) | worker ทำ step provision wallet ผ่าน KMS | [EP-03](Roadmap) | [4](Sprint-Plan) | 8 |
| [BE-0304](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0304) | GET ร้านและ GET สถานะงาน | [EP-03](Roadmap) | [4](Sprint-Plan) | 2 |
| [BE-0391](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0391) | ปิดช่องว่าง: การยืนยันอีเมล | [EP-03](Roadmap) | [5](Sprint-Plan) | 3 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
# 1 · สร้างฐานข้อมูล
createdb feat01
psql -d feat01 -v ON_ERROR_STOP=1 -f db/migration.sql

# 2 · พิสูจน์ว่า schema ให้สิ่งที่ RFD สัญญาไว้จริง
psql -d feat01 -f tests/acceptance.sql
#    ทุกแถวต้อง PASS · ทั้งไฟล์รันใน transaction เดียวแล้ว ROLLBACK
#    รันซ้ำกี่รอบก็ได้ ไม่ทิ้งข้อมูลไว้

# 3 · entity
export DATABASE_URL="postgresql://localhost/feat01"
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
| RFD 3 | Idempotency · D1 D6 · scope แบบ anon |
| RFD 4 | Key Management · L5 L6 D3 · §3.5 §3.6 |
| RFD 7 | Deployment · D9 topic versioning |
| RFD 8 | Identity & Onboarding · §3.2 §3.3 §3.4 · D7 |
| `api-spec-v1` | §1 conventions · §2 Identity |
| `data-model-v1` | Group A · Group B |



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
