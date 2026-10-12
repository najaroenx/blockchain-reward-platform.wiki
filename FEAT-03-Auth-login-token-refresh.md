# FEAT-03 · Auth · login, token, refresh

> ตัวตนและการเข้าสู่ระบบ · 7 ตาราง · 15 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 7 | 18 | 0 | 0 | **15** ผ่านทั้งหมด | 5 | 1 |

### FEAT-03 · Auth · dev pack

ล็อกอิน · access token อายุสั้น · refresh token ที่หมุนทุกครั้งและจับการขโมยได้

```
pack03/
├── api/openapi.yaml          OpenAPI 3.1 · validate ผ่าน
├── db/migration.sql          DDL · รันบน PostgreSQL 16 จริงแล้ว
├── db/schema.prisma          entity · ตรงกับ DB ทุกคอลัมน์
├── src/types.ts              type ที่ใช้ร่วมกัน · tsc strict ผ่าน
├── src/auth.service.ts       login · refresh · logout
├── tests/acceptance.sql      15 ข้อรับประกัน · PASS 15 FAIL 0
└── diagrams/                 sequence · ER · state
```

**15** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **7** ตารางที่รันจริง · **18** index · **0** trigger · **0** ฟังก์ชัน


## แผนภาพ

เขียนด้วย Mermaid · GitHub เรนเดอร์ให้เอง แก้ข้อความในนี้ได้ตรงๆ ไม่ต้องวาดใหม่

### เส้นทางของหนึ่งคำขอ

```mermaid
sequenceDiagram
    autonumber
    participant B as browser
    participant A as api
    participant H as argon2id
    participant D as PostgreSQL

    rect rgb(248,249,250)
    Note over B,D: LOGIN
    B->>+A: POST /v1/auth/login { email, password }
    A->>A: normalize email · NFC → trim → lowercase
    A->>+D: SELECT login_lockout WHERE identifier_hash
    D-->>-A: ล็อกอยู่ → 423 Retry-After
    A->>+D: SELECT merchant_admin WHERE email_normalized
    D-->>-A: แถว หรือ null
    A->>+H: verify(hash, password)
    Note right of H: หาอีเมลไม่เจอก็ยังต้อง verify<br/>ด้วย hash ปลอมที่ cost เท่ากัน<br/>ไม่งั้นเวลาตอบบอกคำตอบแทน
    H-->>-A: true หรือ false
    alt ล้มเหลว
        A->>D: INSERT login_attempt succeeded = false
        A->>D: นับครั้งที่พลาดใน 15 นาที · ถึงเกณฑ์ → upsert login_lockout
        A-->>B: 401 INVALID_CREDENTIALS
        Note right of A: รหัสผิด บัญชีถูกปิด ไม่มีอีเมลนี้<br/>ตอบข้อความเดียวกันหมด
    else สำเร็จ
        A->>+D: BEGIN
        A->>D: INSERT auth_session · family ใหม่ · เก็บ sha256 ของ token
        A->>D: INSERT login_attempt succeeded = true
        A->>D: DELETE login_lockout
        A->>D: INSERT auth_event LOGIN_OK
        D-->>-A: COMMIT
        A->>A: เซ็น JWT อายุ 15 นาที · ไม่มี role ใน payload
        A-->>-B: 200 { accessToken } + Set-Cookie refresh HttpOnly
    end
    end

    Note over B,D: REFRESH · หมุนทุกครั้ง
    B->>+A: POST /v1/auth/refresh · cookie refresh token
    A->>+D: BEGIN
    A->>D: SELECT auth_session WHERE refresh_token_hash = sha256(token)
    alt ไม่พบ
        A-->>B: 401 REFRESH_TOKEN_INVALID
    else used_at ไม่ว่าง · มีคนใช้ใบนี้ไปแล้ว
        Note right of D: สองเครื่องถือใบเดียวกัน<br/>เกิดขึ้นได้ทางเดียวคือถูกขโมย
        A->>D: UPDATE ทั้ง family SET revoked_reason = REUSE_DETECTED
        A->>D: INSERT auth_event REUSE_DETECTED
        A-->>B: 401 SESSION_COMPROMISED · ทุกเครื่องหลุดพร้อมกัน
    else ปกติ
        A->>D: UPDATE ใบปัจจุบัน SET used_at, revoked_reason = ROTATED
        A->>D: INSERT ใบใหม่ · parent_id = ใบเดิม
        Note right of D: uq_session_parent<br/>ใบหนึ่งมีลูกได้ใบเดียว<br/>หมุนซ้ำชนตรงนี้
        A->>D: INSERT auth_event REFRESH
        D-->>-A: COMMIT
        A-->>-B: 200 { accessToken ใหม่ } + Set-Cookie refresh ใหม่
    end

    Note over B,D: LOGOUT
    B->>+A: POST /v1/auth/logout
    A->>D: UPDATE auth_session SET revoked_reason = LOGOUT WHERE id = sid
    A-->>-B: 204 · เรียกซ้ำก็ได้ 204 เหมือนเดิม
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    MERCHANT       ||--o{ MERCHANT_ADMIN : "มีแอดมินหลายคน"
    MERCHANT_ADMIN ||--o{ AUTH_SESSION : "ล็อกอินจากหลายเครื่อง"
    CUSTOMER       ||--o{ AUTH_SESSION : "ล็อกอินจากหลายเครื่อง"
    AUTH_SESSION   ||--o| AUTH_SESSION : "หมุนเป็นใบถัดไป"
    AUTH_SESSION   ||--o{ AUTH_EVENT : "บันทึกทุกเหตุการณ์"

    MERCHANT_ADMIN {
        text id PK
        text merchant_id FK
        text email_normalized UK "NFC trim lowercase"
        text password_hash "argon2id เท่านั้น"
        timestamptz disabled_at "ปิดแล้วต้องเพิกถอน session"
        timestamptz last_login_at
    }
    CUSTOMER {
        text id PK
        bytea tel_hash UK
        timestamptz disabled_at
    }
    AUTH_SESSION {
        text id PK
        enum subject_kind "MERCHANT_ADMIN CUSTOMER"
        text merchant_admin_id FK "คนใดคนหนึ่งเท่านั้น"
        text customer_id FK "คนใดคนหนึ่งเท่านั้น"
        text family_id "สายของการหมุน"
        bytea refresh_token_hash UK "sha256 · ไม่เก็บ plaintext"
        text parent_id UK "ใบหนึ่งมีลูกได้ใบเดียว"
        timestamptz expires_at "ต้องหลัง created_at"
        timestamptz used_at "ใช้หมุนแล้ว"
        timestamptz revoked_at
        enum revoked_reason "ว่างไม่ได้ถ้า revoked_at มีค่า"
    }
    LOGIN_ATTEMPT {
        text id PK
        bytea identifier_hash "ไม่เก็บอีเมลตรงๆ"
        bytea ip_hash "ไม่เก็บ IP ตรงๆ"
        boolean succeeded
        text failure_code "ว่างเมื่อสำเร็จ"
        timestamptz created_at
    }
    LOGIN_LOCKOUT {
        bytea identifier_hash PK
        timestamptz locked_until
        int attempt_count
    }
    AUTH_EVENT {
        text id PK
        enum subject_kind
        text subject_id
        text kind "LOGIN_OK LOGIN_FAIL REFRESH LOGOUT REUSE_DETECTED"
        text session_id FK
        jsonb metadata
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction LR
    [*] --> ACTIVE : login สำเร็จ · ออก refresh token
    ACTIVE --> ROTATED : refresh สำเร็จ · ออกใบลูก
    ACTIVE --> LOGGED_OUT : ผู้ใช้กดออกจากระบบ
    ACTIVE --> EXPIRED : เกิน 30 วัน
    ACTIVE --> ADMIN_REVOKED : ปิดบัญชี หรือเปลี่ยนรหัสผ่าน
    ROTATED --> COMPROMISED : มีคนเอาใบที่หมุนแล้วมาใช้อีก
    COMPROMISED --> [*]
    ROTATED --> [*]
    LOGGED_OUT --> [*]
    EXPIRED --> [*]
    ADMIN_REVOKED --> [*]
    note right of ROTATED
        ใบนี้หมดหน้าที่แล้ว
        แต่ยังเก็บไว้เพื่อจับการขโมย
        ลบทิ้งเมื่อไหร่ ก็จับไม่ได้อีก
    end note
    note right of COMPROMISED
        ไม่ได้ปฏิเสธแค่ request นี้
        ทั้ง family ถูกเพิกถอนพร้อมกัน
        ทุกเครื่องต้องล็อกอินใหม่
    end note
```

## การตัดสินใจหลัก · JWT อายุสั้น + session ในฐานข้อมูล

|  | access token | refresh token |
|---|---|---|
| รูปแบบ | JWT เซ็นด้วย key ของระบบ | ค่าสุ่ม 256 บิต |
| อายุ | 15 นาที | 30 วัน |
| เก็บในฐานข้อมูลไหม | **ไม่** | เก็บเป็น `sha256` |
| เพิกถอนทันทีได้ไหม | ไม่ | ได้ |

**ทำไมไม่เก็บ access token** — ถ้าเก็บเพื่อให้เพิกถอนได้ทันที ทุก request จะต้อง query ฐานข้อมูล
ซึ่งทำให้ JWT ไม่เหลือข้อดีอะไรเลย ควรใช้ session ล้วนไปตั้งแต่แรก
การเพิกถอนจึงเกิดที่ชั้น refresh แทน

**ราคาที่ยอมจ่าย** — ผู้ใช้ที่เพิ่งถูกแบนยังใช้ access token ใบเดิมได้อีกไม่เกิน 15 นาที
งานที่รับช่องนี้ไม่ได้ (การโอนเงิน การ redeem) ต้องเช็คสถานะบัญชีสดที่ชั้น service
ไม่ใช่เชื่อ token อย่างเดียว

**payload ของ JWT ไม่มี role ไม่มี permission** (RFD 16 D6) — ถ้าสิทธิ์เปลี่ยนระหว่างทาง
token ใบเดิมจะถือสิทธิ์เก่าไปอีก 15 นาที ซึ่งเป็นช่องที่ไม่คุ้มเปิด


## หัวใจของ feature นี้ · การหมุนและการจับการขโมย

```
login      → tok-1                            family F
refresh    → tok-1 ใช้แล้ว  ออก tok-2          family F
refresh    → tok-2 ใช้แล้ว  ออก tok-3          family F

มีคนเอา tok-1 มาใช้อีก
           → เป็นไปได้ทางเดียวคือถูกขโมย
           → เพิกถอนทั้ง family F
           → ทุกเครื่องหลุดพร้อมกัน ต้องล็อกอินใหม่
```

ผู้ใช้จะรู้สึกว่า "อยู่ดีๆ ก็หลุด" ซึ่งถูกต้อง เพราะ token ของเขาอยู่ในมือคนอื่นแล้ว

**สิ่งที่ทำให้กลไกนี้เชื่อถือได้คือ index ไม่ใช่โค้ด**

```sql
CREATE UNIQUE INDEX uq_session_parent
  ON auth_session (parent_id) WHERE parent_id IS NOT NULL;
```

token หนึ่งใบมีลูกได้ใบเดียว · สอง request ที่หมุน token ใบเดียวกันพร้อมกัน
ตัวที่สองชน unique ตรงนี้ โดยไม่ต้อง `SELECT ... FOR UPDATE` มาล็อกไว้ก่อน

**ผลข้างเคียงที่ต้องรู้** — แถวที่ `ROTATED` แล้วห้ามลบทิ้งเร็ว
ถ้าลบ การจับการใช้ซ้ำจะกลายเป็น "ไม่พบ token" ซึ่งแยกไม่ออกจาก token มั่ว
เก็บไว้อย่างน้อยเท่าอายุของ refresh token


## login ที่ล้มเหลวต้องเหมือนกันทุกกรณี

```
อีเมลไม่มีในระบบ  ┐
รหัสผ่านผิด        ├─→  401 INVALID_CREDENTIALS · ข้อความเดียวกัน · เวลาเท่ากัน
บัญชีถูกปิด        ┘
```

สองอย่างที่ต้องทำให้ครบ

1. **ข้อความเดียวกัน** — ถ้าแยก ผู้โจมตีจะใช้ endpoint นี้ไล่หาว่าอีเมลไหนมีในระบบ
2. **เวลาเท่ากัน** — ต้องรัน argon2id verify แม้หาอีเมลไม่เจอ ด้วย hash ปลอมที่ cost เท่ากัน
ไม่งั้นเวลาตอบกลับจะบอกคำตอบแทนข้อความ (ดู `DUMMY_ARGON2ID` ใน `auth.service.ts`)


## สิ่งที่ feature นี้แก้จากระบบเดิม

| ปัญหาเดิม | แก้ด้วย |
|---|---|
| F9 · endpoint สำคัญเป็น `@Public()` ไม่มี guard | ทุก endpoint ต้องมี `bearerAuth` ยกเว้น login |
| F12 · `bcrypt(10)` | argon2id · บังคับด้วย `CHECK` ไม่ใช่ convention |
| F12 · register คืน 201 โดยไม่มี token | ถูกแล้ว · ล็อกอินเป็นขั้นแยก (ยืนยันใน RFD 16) |


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

| กฎ | บังคับด้วย |
|---|---|
| token ใบหนึ่งหมุนได้ครั้งเดียว | `uq_session_parent` partial unique index |
| refresh token ค่าเดียวกันเกิดสองแถวไม่ได้ | `uq_session_token` |
| session ต้องมีเจ้าของคนเดียว | `CHECK (num_nonnulls(merchant_admin_id, customer_id) = 1)` |
| `subject_kind` ต้องตรงกับคอลัมน์ที่มีค่า | `ck_subject_matches` |
| เพิกถอนต้องบอกเหตุผลเสมอ | `ck_revoke_has_reason` |
| วันหมดอายุต้องอยู่หลังวันสร้าง | `ck_expiry_after_create` |
| password ต้องเป็น argon2id | `CHECK (password_hash LIKE '$argon2id$%')` |
| บันทึก login สำเร็จต้องไม่มีรหัสความล้มเหลว | `ck_failure_code` |

**T7 กับ T8 ตรวจโครงสร้างตาราง ไม่ใช่ข้อมูล** — ยืนยันว่าไม่มีคอลัมน์ไหนในระบบ
เก็บ token แบบ plaintext และไม่มีตารางไหนเก็บ access token เลย
ถ้าวันหนึ่งมีคนเผลอเพิ่มเข้ามา test จะแดงทันที


### ตารางที่ pack นี้สร้าง

`merchant` `merchant_admin` `customer` `auth_session` `login_attempt` `login_lockout` `auth_event`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `POST` | `/v1/auth/login` | ล็อกอินด้วยอีเมลและรหัสผ่าน | — |
| `POST` | `/v1/auth/refresh` | ขอ access token ใบใหม่ | — |
| `POST` | `/v1/auth/logout` | ออกจากระบบเครื่องนี้ | — |
| `GET` | `/v1/auth/sessions` | ดูเครื่องที่ล็อกอินอยู่ | — |
| `DELETE` | `/v1/auth/sessions` | ออกจากระบบทุกเครื่อง | — |

## Acceptance criteria · 15 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | refresh token ค่าเดียวกันเกิดสองแถวไม่ได้ | PASS |
| `T2` | หมุน refresh token ใบเดิมซ้ำ → ถูกฐานข้อมูลปฏิเสธ | PASS |
| `T3` | เพิกถอนทั้ง family → ไม่เหลือ session ที่ยังใช้ได้เลย | PASS |
| `T4` | ตั้ง revoked_at โดยไม่ใส่ revoked_reason → ถูกปฏิเสธ | PASS |
| `T5` | session ที่มีเจ้าของสองคน หรือไม่มีเจ้าของเลย → ถูกปฏิเสธ | PASS |
| `T6` | subject_kind ไม่ตรงกับคอลัมน์ที่มีค่า → ถูกปฏิเสธ | PASS |
| `T7` | auth_session ไม่มีคอลัมน์เก็บ token แบบ plaintext เลย | PASS |
| `T8` | ไม่มีตารางไหนเก็บ access token | PASS |
| `T9` | session ที่หมดอายุก่อนถูกสร้าง → ถูกปฏิเสธ | PASS |
| `T10` | password ที่เป็น bcrypt หรือ plaintext เข้าฐานข้อมูลไม่ได้ | PASS |
| `T11` | บันทึก login สำเร็จพร้อมรหัสความล้มเหลว → ถูกปฏิเสธ | PASS |
| `T12` | login_attempt เก็บแต่ hash ไม่เก็บอีเมลหรือ IP ตรงๆ | PASS |
| `T13` | นับครั้งที่พลาดใน 15 นาทีแล้วล็อกบัญชีได้ (นับได้ 5) | PASS |
| `T14` | ไม่มี session ที่ยังใช้ได้ของบัญชีที่ถูกปิด | PASS |
| `T15` | สายที่เจอการใช้ซ้ำ ไม่มีใบลูกที่ยังใช้ได้เหลืออยู่ | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### ยังไม่ได้ทำในชุดนี้

1. **ฝั่ง customer** — schema รองรับแล้ว (`customer_id` ใน `auth_session`) แต่ `auth.service.ts`
เขียนเฉพาะเส้นทางของ `merchant_admin` · ลูกค้าล็อกอินด้วย OTP ซึ่งอยู่ใน FEAT-02
2. **การเซ็น JWT จริง** — `TokenSigner` เป็น interface ยังไม่มี implementation
และยังไม่ได้ตัดสินว่าใช้ ES256 หรือ EdDSA และเก็บ key ที่ไหน
3. **`PLATFORM_ADMIN`** — enum มีแล้ว แต่ยังไม่มี flow
4. **การหมุน signing key ของ JWT** — ต้องมี `kid` และรองรับสอง key พร้อมกันช่วง rotate
5. **unit test ฝั่ง TypeScript** — มีแต่ test ระดับ schema


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0305](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0305) | ยืนยัน schema และ acceptance ของ FEAT-03 บน schema รวม | [EP-03](Roadmap) | [4](Sprint-Plan) | 3 |
| [BE-0306](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0306) | POST /v1/auth/login และการกันเดารหัสผ่าน | [EP-03](Roadmap) | [5](Sprint-Plan) | 5 |
| [BE-0307](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0307) | refresh token แบบหมุน และการจับการขโมย | [EP-03](Roadmap) | [5](Sprint-Plan) | 5 |
| [BE-0308](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0308) | จัดการ session ดูและเพิกถอน | [EP-03](Roadmap) | [5](Sprint-Plan) | 3 |
| [BE-0392](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0392) | ปิดช่องว่าง: ฝั่ง customer | [EP-03](Roadmap) | [5](Sprint-Plan) | 3 |
| [BE-0393](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0393) | ปิดช่องว่าง: การเซ็น JWT จริง | [EP-03](Roadmap) | [5](Sprint-Plan) | 3 |
| [BE-0394](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0394) | ปิดช่องว่าง: PLATFORM_ADMIN | [EP-03](Roadmap) | [5](Sprint-Plan) | 3 |
| [BE-0395](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0395) | ปิดช่องว่าง: การหมุน signing key ของ JWT | [EP-03](Roadmap) | [5](Sprint-Plan) | 3 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
# 1 · สร้างฐานข้อมูล
createdb feat03
psql -d feat03 -v ON_ERROR_STOP=1 -f db/migration.sql

# 2 · พิสูจน์ว่า schema ให้สิ่งที่ RFD สัญญาไว้จริง
psql -d feat03 -f tests/acceptance.sql
#    ทุกแถวต้อง PASS · ทั้งไฟล์รันใน transaction เดียวแล้ว ROLLBACK
#    รันซ้ำกี่รอบก็ได้ ไม่ทิ้งข้อมูลไว้

# 3 · entity
export DATABASE_URL="postgresql://localhost/feat03"
npx prisma generate --schema db/schema.prisma
rm -rf typings/                 # ลบ stub ทิ้งหลัง generate
#    แล้วเอา "paths" ออกจาก tsconfig.json

# 4 · type check
npx tsc -p tsconfig.json
```


## อ้างอิง

| เอกสาร | ส่วนที่เกี่ยวข้อง |
|---|---|
| RFD 16 | Auth & Authorization · §3.3 §3.4 · D6 |
| RFD 8 | Identity · D7 argon2id |
| RFD 3 | Idempotency · D1 · `scopeOf()` |
| FEAT-01 | `merchant`, `merchant_admin` มาจากชุดนั้น |
| `api-spec-v1` | §1 conventions |
| `data-model-v1` | Group A |



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
