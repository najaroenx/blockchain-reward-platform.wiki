# FEAT-02 · Customer Register + OTP

> ตัวตนและการเข้าสู่ระบบ · 12 ตาราง · 39 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 12 | 26 | 6 | 8 | **39** ผ่านทั้งหมด | 3 | 1 |

### FEAT-02 · Customer Register + OTP

ลูกค้าสมัครด้วยเบอร์โทร ยืนยันด้วย OTP แล้วได้ wallet

```
pack02/
├── db/
│   ├── migration.sql        12 ตาราง · 26 index · 5 trigger · 1 event trigger
│   └── schema.prisma        ตรวจแล้วตรงกัน 12/12 ตาราง 8/8 enum
├── api/
│   └── openapi.yaml         OpenAPI 3.1 · 3 path · 11 schema
├── src/
│   ├── types.ts             normalize เบอร์ · เส้นทางสถานะ · การจำกัด
│   └── register.service.ts  requestOtp · verifyAndRegister · provisionWallet
├── tests/
│   ├── acceptance.sql       39 ข้อรับประกัน
│   ├── contract-check.py    ตรวจ schema ของ API ว่าไม่มีช่องที่ไม่ควรมี
│   └── last-run.txt          ผลรันจริง
└── diagrams/
    ├── sequence.{mmd,svg}   ขอ OTP · ยืนยัน · provision wallet
    ├── er.{mmd,svg}         ความสัมพันธ์ของ 12 ตาราง
    └── state.{mmd,svg}      วงจรชีวิตของ challenge หนึ่งอัน
```

pack นี้มีข้อเท็จจริงจากระบบเดิมมากที่สุดในทั้งชุด — ห้าข้อ

| ข้อ | ระบบเดิม | ที่นี่ |
|---|---|---|
| `F6` | `createOTP.handler.ts` คืนค่า OTP ใน response พร้อมคอมเมนต์ `// For testing purposes` | ฐานข้อมูลไม่มีที่เก็บ OTP · ไม่มีอะไรให้คืนแม้จะอยากคืน |
| `F7` | `templink.controller.ts` เขียนทับเบอร์โทรด้วยค่าจาก body | endpoint ยืนยันไม่มีช่องเบอร์ · เบอร์มาจาก challenge |
| `F10` | ระบบถอดรหัส private key ของลูกค้าเองเพื่อเซ็น | ไม่เคยมี key ให้ถอด |
| `F12` | `bcrypt(password,10)` · เก็บ AES string · คืน `201` ไม่มี token | ไม่มีรหัสผ่าน · ยืนยันแล้วได้ token ทันที |
| `F13` | ตาราง `wallet` เก็บ key ที่เข้ารหัสด้วย AES | `wallet` มีแค่ `kms_key_ref` |

**39** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **12** ตารางที่รันจริง · **26** index · **6** trigger · **8** ฟังก์ชัน


## แผนภาพ

เขียนด้วย Mermaid · GitHub เรนเดอร์ให้เอง แก้ข้อความในนี้ได้ตรงๆ ไม่ต้องวาดใหม่

### เส้นทางของหนึ่งคำขอ

```mermaid
sequenceDiagram
    autonumber
    actor Cus as ลูกค้า
    participant Api as api
    participant Db as postgres
    participant Kms as KMS
    participant Sms as ผู้ให้บริการ SMS
    participant Wrk as worker
    participant Ch as chain

    Note over Cus,Ch: pack นี้มีข้อเท็จจริงจากระบบเดิมห้าข้อ · F6 F7 F10 F12 F13

    rect rgb(238,244,252)
        Note over Cus,Sms: ขอ OTP
        Cus->>Api: POST /v1/auth/otp/request · phone
        Note right of Api: normalize ทันที · 0812345678 และ +66812345678<br/>และ 66812345678 ได้ค่าเดียวกัน<br/>ไม่ตรงกันจะได้สองบัญชีสำหรับคนเดียว
        Api->>Kms: ขอ pepper
        Note right of Api: code_hash = HMAC(pepper, challengeId:code)<br/>ไม่ใช่ sha256 เปล่า · OTP หกหลักมีล้านแบบ<br/>sha256 ของทั้งล้านแบบคำนวณเสร็จในเสี้ยววินาที
        Api->>Db: UPDATE challenge เก่าเป็น EXPIRED
        Api->>Db: INSERT otp_challenge (เก็บแต่ code_hash)
        Note right of Db: trg_throttle_check<br/>รอ 60 วินาที · 5 ครั้งต่อชั่วโมง<br/>ไม่มีข้อนี้ ใครก็ส่ง SMS รบกวนเบอร์คนอื่นฟรี
        Api->>Db: COMMIT
        Api->>Sms: ส่ง OTP (หลัง commit)
        Note right of Api: ส่งก่อน commit แล้ว transaction ล้ม<br/>ลูกค้าได้รหัสที่ใช้ไม่ได้
        Api-->>Cus: 202 challengeId · expiresAt
        Note right of Cus: F6 · ไม่มีช่อง OTP ในคำตอบ<br/>ฐานข้อมูลก็ไม่มีที่เก็บ · ไม่มีอะไรให้คืน
    end

    rect rgb(252,240,238)
        Note over Cus,Db: ยืนยัน · F7
        Cus->>Api: POST /v1/auth/otp/verify<br/>challengeId · code
        Note right of Cus: ไม่มีช่องเบอร์โทรในคำขอ<br/>F7 · ระบบเดิมเขียนทับเบอร์ด้วยค่าจาก body
        Api->>Kms: ขอ pepper
        Api->>Db: f_verify_otp(challengeId, code, pepper)
        Note right of Db: SELECT FOR UPDATE ล็อกแถวไว้<br/>นับครั้ง · ล็อก · เทียบ hash ใน transaction เดียว<br/>แยกหลายคำสั่งจะมีช่องให้ยิงขนานแล้วลองเกิน (F1)<br/><br/>attempts นับ "การเดา" ไม่ใช่ "การเรียก"<br/>เรียกตอนล็อกแล้วไม่ใช่การเดา
    end

    alt รหัสถูก
        Db-->>Api: OK · challenge เป็น VERIFIED
        Api->>Db: set_config app.verified_challenge
        Api->>Db: INSERT customer
        Note right of Db: trg_customer_phone_from_challenge<br/>เบอร์ต้องตรงกับ challenge ที่ VERIFIED<br/>F7 ปิดที่ชั้นข้อมูลด้วย ไม่ใช่แค่ชั้น API
        Api->>Db: INSERT operation CUSTOMER_PROVISION + outbox
        Api->>Db: INSERT customer_session (เก็บแต่ token_hash)
        Api-->>Cus: 200 accessToken ทันที
        Note right of Cus: F12 · ระบบเดิมคืน 201 ไม่มี token<br/>ลูกค้าต้องไป login อีกรอบ

    else รหัสผิด
        Db-->>Api: WRONG_CODE
        Api-->>Cus: 401 attemptsLeft
    else ผิดครบ 5 ครั้ง
        Db-->>Api: WRONG_CODE · challenge LOCKED
        Note right of Db: เบอร์ถูกล็อก 30 นาทีด้วย
        Api-->>Cus: 401 attemptsLeft 0
    end

    rect rgb(238,248,240)
        Note over Wrk,Ch: provision wallet · F10 F13 L6
        Wrk->>Db: claim outbox
        Wrk->>Kms: createWallet(customerId)
        Note right of Kms: KMS สร้าง key และเก็บไว้เอง<br/>เราได้แค่ address กับ ref<br/>ไม่มีจุดไหนที่ key ผ่านมือเรา
        Kms-->>Wrk: address · keyRef
        Wrk->>Ch: ส่ง tx
        Wrk->>Db: INSERT wallet (address · kms_key_ref)
        Note right of Db: ตารางไม่มีคอลัมน์ private key<br/>และ event trigger ปฏิเสธ DDL ที่จะเพิ่มในอนาคต
        Wrk->>Db: UPDATE customer ACTIVE
    end
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    otp_challenge ||--o{ otp_attempt : "ทุกการเรียก"
    customer ||--o{ customer_session : "เข้าสู่ระบบ"
    operation ||--o{ operation_step : "หนึ่งขั้น"
    operation ||--o{ outbox : "commit พร้อมกัน"
    operation ||--o{ operation_event : "ทุก transition"
    operation ||--o| idempotency_key : "คำตอบที่เก็บไว้"
    signer ||--o{ operation_step : "เซ็น"

    customer {
        text id PK
        text phone_e164 "UNIQUE · มาจาก challenge ไม่ใช่จาก request"
        text display_name
        customer_status status "PENDING_WALLET ก่อน ACTIVE"
        timestamptz phone_verified_at "แก้ไม่ได้"
    }

    wallet {
        bytea address PK
        text owner_kind "UNIQUE กับ owner_id"
        text owner_id
        text kms_key_ref "kms:// เท่านั้น · ไม่มีคอลัมน์ key และไม่มีวันมี"
        wallet_status status
    }

    otp_challenge {
        text id PK
        text phone_e164 "UNIQUE เฉพาะที่ยัง PENDING · แก้ไม่ได้"
        bytea code_hash "HMAC กับ pepper · ไม่มีที่เก็บ OTP เอง"
        text pepper_ref "kms:// · pepper ไม่อยู่ในฐานข้อมูล"
        challenge_status status
        integer attempts "นับการเดา ไม่ใช่การเรียก"
        integer max_attempts "ค่าตั้งต้น 5"
        timestamptz expires_at "แก้ไม่ได้ · ยืดอายุย้อนหลังไม่ได้"
        timestamptz verified_at
        timestamptz consumed_at "ใช้สมัครได้ครั้งเดียว"
    }

    otp_attempt {
        text id PK
        text challenge_id FK
        integer attempt_no "UNIQUE กับ challenge_id"
        attempt_result result "LOCKED และ EXPIRED ไม่นับเป็นการเดา"
        bytea ip_hash "hash ไม่ใช่ ip"
    }

    phone_throttle {
        text phone_e164 PK
        integer sent_count "5 ครั้งต่อชั่วโมง"
        timestamptz last_sent_at "รอ 60 วินาทีก่อนขอใหม่"
        timestamptz locked_until "ใส่ผิดครบครั้ง ล็อก 30 นาที"
    }

    customer_session {
        text id PK
        text customer_id FK
        bytea token_hash "UNIQUE · ไม่มีคอลัมน์เก็บ token"
        timestamptz expires_at
        timestamptz revoked_at
    }

    idempotency_key {
        text id PK
        text scope "UNIQUE กับ key"
        bytea fingerprint "hash ตรงๆ · ห้าม HMAC (IK-23)"
        jsonb response_body
    }

    operation {
        text id PK
        text actor_scope
        operation_kind kind "CUSTOMER_PROVISION"
        operation_status status "ค้างได้ทีละงานต่อลูกค้า"
        text subject_id
    }

    operation_step {
        text id PK
        integer step_index "1 เท่านั้น · provisionWallet"
        text name
        bytea raw_tx "R2 · commit ก่อน broadcast"
        step_status status
    }

    signer {
        bytea address PK
        text key_ref "kms:// · ไม่มี private key ในฐานข้อมูล"
    }

    outbox {
        text id PK
        text topic "customer.provision.v1"
        timestamptz sent_at
    }

    operation_event {
        text id PK
        operation_status to_status
        actor_type actor
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction TB

    [*] --> PENDING : ขอ OTP · ส่ง SMS

    note right of PENDING
        ฐานข้อมูลเก็บแต่ code_hash
        ไม่มีที่เก็บ OTP เอง
        ขอใหม่ = อันนี้ EXPIRED ทันที
    end note

    PENDING --> VERIFIED : รหัสถูก
    PENDING --> LOCKED : ผิดครบ 5 ครั้ง
    PENDING --> EXPIRED : หมดเวลา หรือขอใหม่

    VERIFIED --> CONSUMED : ใช้สมัครหรือเข้าสู่ระบบแล้ว
    VERIFIED --> EXPIRED : หมดเวลาก่อนใช้

    note right of VERIFIED
        สถานะเดียวที่ใช้สมัครได้
        trg_customer_phone_from_challenge
        บังคับว่าเบอร์ต้องตรงกับที่นี่
    end note

    note left of LOCKED
        เบอร์ถูกล็อก 30 นาทีด้วย
        ยิงรัวต่อยังถูกบันทึก
        แต่ไม่นับเป็นการเดา
    end note

    note left of CONSUMED
        ใช้ได้ครั้งเดียว
        ปลายทาง ออกไปไหนไม่ได้
    end note

    LOCKED --> [*]
    EXPIRED --> [*]
    CONSUMED --> [*]
```

## "ไม่มีวันมี" ในรูปของกลไก

`L6` เขียนว่าตาราง `wallet` ไม่มีคอลัมน์ private key **ไม่มีวันมี**

การไม่สร้างคอลัมน์นั้นวันนี้ ตอบได้แค่ครึ่งเดียว · อีกครึ่งคือกันคนที่จะเพิ่มมัน
ในอีกสองปี **ด้วยเจตนาดี** ตอนที่ไม่มีใครในทีมจำได้ว่าทำไมมันไม่มีตั้งแต่แรก

```sql
CREATE EVENT TRIGGER trg_no_secret_columns
  ON ddl_command_end
  WHEN TAG IN ('ALTER TABLE','CREATE TABLE')
  EXECUTE FUNCTION f_no_secret_columns();
```

```
ERROR:  ห้ามมีคอลัมน์ private_key ในตาราง wallet (L6)
HINT:   key อยู่ใน KMS เท่านั้น · F10 และ F13 เกิดจากการเก็บ key ไว้เอง
```

ทำงานที่ชั้น DDL · ปฏิเสธทั้ง `ALTER TABLE` และ `CREATE TABLE`
และกัน **ทุกตารางในฐานข้อมูล** ไม่ใช่แค่ `wallet` (T9 สร้าง `wallet_backup_v2`
ที่มีคอลัมน์ `privkey` แล้วถูกปฏิเสธ)

T8 ตรวจชื่อสี่แบบ — `encrypted_key` `mnemonic` `sk` `seed_phrase` — ถูกปฏิเสธทั้งหมด

และ T10 ตรวจทิศทางกลับ · คอลัมน์ชื่อ `label` เพิ่มได้ปกติ
**กฎที่บล็อกทุกอย่างจะถูกปิดทิ้งในสัปดาห์แรก** จึงต้องพิสูจน์ว่ามันไม่กว้างเกิน

##### ข้อจำกัดที่ต้องพูดให้ชัด

`CREATE EVENT TRIGGER` ต้องใช้สิทธิ์ superuser · migration มักรันด้วยสิทธิ์นั้น
แต่ถ้า production รัน migration ด้วย user ธรรมดา ข้อนี้จะไม่ถูกสร้าง
และ T7–T9 จะ FAIL เงียบๆ โดยไม่มีใครรู้ว่าการป้องกันหายไป

T12 จึงตรวจตรงๆ ว่า event trigger มีอยู่และเปิดใช้งาน **ไม่ใช่แค่หวังว่ามี**

และมันกันชื่อที่คิดไว้ ไม่ได้กันทุกวิธี · คนที่ตั้งใจเลี่ยงยังเลี่ยงได้
เป้าหมายคือทำให้**การเผลอ**เป็นไปไม่ได้ ไม่ใช่กันคนที่ตั้งใจ


## F6 · OTP ไม่ออกจาก server · กันสามชั้น

| ชั้น | กลไก | ทดสอบ |
|---|---|---|
| storage | ตาราง `otp_challenge` มีแต่ `code_hash` ไม่มีคอลัมน์เก็บ OTP | T4 |
| contract | `OtpChallengeAccepted` ไม่มีช่อง OTP และ `additionalProperties: false` | `contract-check.py` |
| compile | `interface OtpChallengeAccepted` ไม่มี field นั้น | `tsc` |

สามชั้นเพราะข้อนี้**เคยพลาดมาแล้วจริง** และคอมเมนต์ที่ติดมาคือ `// For testing purposes`
ซึ่งเป็นเหตุผลที่ฟังดูสมเหตุสมผลตอนเขียน

##### ทำไมไม่ใช้ `sha256` เปล่า

`code_hash = HMAC-SHA256(pepper, challengeId || ':' || code)` โดย pepper อยู่ใน KMS

OTP หกหลักมีความเป็นไปได้แค่ **ล้านแบบ** · `sha256` ของทั้งล้านแบบ
คำนวณเสร็จในเสี้ยววินาที ใครได้ dump ฐานข้อมูลไปก็ย้อนหา OTP ได้ทุกแถว

pepper ที่อยู่นอกฐานข้อมูลทำให้การย้อนต้องได้ทั้งสองอย่าง

**ข้อควรระวัง** · `L7` / `SPEC-001 [IK-23]` ห้ามใช้ salt / secret / HMAC
แต่ข้อนั้นพูดถึง **fingerprint ของ idempotency key** เท่านั้น

|  | ต้องการอะไร | เครื่องมือ |
|---|---|---|
| idempotency fingerprint | คำนวณซ้ำได้โดย**ไม่ต้องรู้**ความลับ | hash ตรงๆ |
| `code_hash` ของ OTP | คำนวณ**ไม่ได้**ถ้าไม่รู้ความลับ | HMAC |

เป้าหมายตรงข้ามกัน จึงใช้เครื่องมือต่างกัน · เป็นเรื่องเดียวกับลายเซ็น webhook
ใน FEAT-12 และ FEAT-13 · อ่าน `[IK-23]` กว้างเกินจะได้ OTP ที่ย้อนได้


## F7 · เบอร์มาจาก challenge · กันสามชั้น

ระบบเดิมเอาเบอร์จาก body ของ request มาเขียนทับ

| ชั้น | กลไก | ทดสอบ |
|---|---|---|
| contract | `VerifyOtpRequest` ไม่มีช่องเบอร์ และปิด `additionalProperties` | `contract-check.py` |
| ข้อมูล | `trg_customer_phone_from_challenge` · เบอร์ต้องตรงกับ challenge ที่ `VERIFIED` | T26–T28 |
| ไม่เปลี่ยนย้อนหลัง | `trg_challenge_transition` ห้ามแก้เบอร์ · `trg_customer_phone_immutable` ห้ามแก้ของลูกค้า | T24 · T31 |

ชั้นที่สองสำคัญที่สุด เพราะถึงจะมีใครเติมช่องเบอร์กลับเข้ามาใน API วันหนึ่ง
ฐานข้อมูลก็ยังปฏิเสธถ้าไม่ตรงกับที่ยืนยันไว้

```
ERROR:  เบอร์ที่สมัคร +66899999999 ไม่ตรงกับเบอร์ที่ยืนยันไว้ +66822222222
HINT:   F7 · ระบบเดิมเขียนทับเบอร์ด้วยค่าจาก body
```


## ลูกค้าไม่มีรหัสผ่าน

`F12` ใช้ `bcrypt(password,10)` · ที่นี่ตาราง `customer` ไม่มีคอลัมน์รหัสผ่านเลย (T32)

เหตุผล — รหัสผ่านในแอปที่ใช้เบอร์โทรเป็นหลัก สร้าง**ช่องทางกู้คืนเพิ่มอีกช่อง**
ซึ่งเป็นช่องที่โจมตีง่ายที่สุด และสุดท้ายการกู้คืนก็กลับมาที่ OTP อยู่ดี
จึงได้ความเสี่ยงเพิ่มโดยไม่ได้ความปลอดภัยเพิ่ม

`merchant_admin` ยังมีรหัสผ่าน (FEAT-03) เพราะคนละบริบท — คนที่เข้าหลังบ้านร้าน
ไม่ได้ถือเบอร์มือถือเครื่องเดียวกันเสมอ และมีหลายคนต่อร้าน

และ `F12` คืน `201` ไม่มี token ลูกค้าต้องไป login อีกรอบ · ที่นี่ยืนยันเสร็จ
คือเข้าสู่ระบบแล้ว (T33) · `customer_session` เก็บแต่ `token_hash` เหมือนที่
`otp_challenge` เก็บแต่ `code_hash` (T34)


## การจำกัด · ไม่มีข้อนี้ค่า SMS เป็นของเรา

| กฎ | ค่า | ทดสอบ |
|---|---|---|
| รออีกครั้งหลังขอ | 60 วินาที | T13 |
| ขอได้ต่อชั่วโมง | 5 ครั้ง | T15 |
| ใส่ผิดได้ | 5 ครั้ง | T20 |
| ล็อกเบอร์หลังผิดครบ | 30 นาที | T20 · T16 |

ไม่มีข้อนี้ ใครก็ส่ง SMS ไปรบกวนเบอร์คนอื่นได้ฟรีเท่าที่อยาก และค่าส่งเป็นของเรา

##### คำตอบของ request OTP เหมือนกันทุกกรณี

คืน `202` ไม่ว่าเบอร์นั้นจะสมัครแล้วหรือยัง · ถ้าตอบต่างกัน endpoint นี้
จะกลายเป็นเครื่องมือตรวจว่าเบอร์ไหนเป็นลูกค้าของเรา และใครก็ไล่เบอร์ทั้งประเทศได้


## บั๊กที่การทดสอบจับได้ · และเป็นบั๊กเชิงแบบจำลอง

T21 FAIL ด้วย `violates check constraint "ck_ch_attempts"`

`f_verify_otp` เพิ่ม `attempts` ทุกครั้งที่ถูกเรียก รวมถึงครั้งที่ challenge
ถูกล็อกไปแล้ว · เมื่อ `attempts` ถึง `max_attempts` แล้วมีคนเรียกอีก
มันกลายเป็น 6 > 5 แล้ว `CHECK` พัง

แต่ปัญหาจริงลึกกว่าตัวเลข

> **`attempts` นับ "การเดา" ไม่ใช่ "การเรียก"**

เรียกตอน challenge ล็อกแล้ว **ไม่ใช่การเดา** — รหัสไม่ถูกเอามาเทียบเลย
นับเป็นการเดาคือการนับผิดความหมาย ไม่ใช่แค่ล้นขอบ

และตัวบันทึก `otp_attempt` ต้องเก็บ**ทุกการเรียก** เพราะคนที่ยิงรัว
ที่ challenge ที่ล็อกแล้วเป็นข้อมูลด้านความปลอดภัย · ทิ้งไปเงียบๆ
แปลว่ามีคนลองแล้วไม่มีใครรู้

จึงแยกสองความหมายออกจากกัน

```sql
-- เดิม · เทียบกับทุกแถว
SELECT count(*) FROM otp_attempt WHERE challenge_id = ...
-- แก้เป็น · เทียบกับแถวที่เป็นการเดาจริง
SELECT count(*) FROM otp_attempt
 WHERE challenge_id = ... AND result IN ('OK','WRONG_CODE')
```

T21b ตรวจข้อนี้ตรงๆ — ยิงรัว 3 ครั้งที่ challenge ที่ล็อกแล้ว
ได้ 9 แถวในตารางบันทึก แต่ `attempts` ยังเป็น 5


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

ดูในหัวข้อด้านบน · กฎของ pack นี้อธิบายไว้ในส่วนการตัดสินใจ

### ตารางที่ pack นี้สร้าง

`customer` `wallet` `otp_challenge` `otp_attempt` `phone_throttle` `idempotency_key` `operation` `signer` `operation_step` `outbox` `operation_event` `customer_session`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `POST` | `/v1/auth/otp/request` | ขอ OTP ไปที่เบอร์โทร | — |
| `POST` | `/v1/auth/otp/verify` | ยืนยัน OTP · สมัครให้เลยถ้ายังไม่มีบัญชี | — |
| `GET` | `/v1/me` | ข้อมูลของตัวเอง | ต้องมี |

## Acceptance criteria · 39 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | เบอร์สามรูป (0xx · +66xx · 66xx) และมีขีด → ค่าเดียวกัน | PASS |
| `T2` | เบอร์รูปที่ไม่รู้จัก → ถูกปฏิเสธ | PASS |
| `T3` | เบอร์ที่ยังไม่ normalize → ถูกปฏิเสธ | PASS |
| `T4` | F6 · otp_challenge ไม่มีคอลัมน์ที่เก็บ OTP ได้ · มีแต่ code_hash | PASS |
| `T5` | code_hash ต้อง 32 byte · pepper_ref ต้องเป็น kms:// ไม่ใช่ค่าดิบ | PASS |
| `T6` | L6 · wallet ไม่มีคอลัมน์เก็บ key · มีแต่ kms_key_ref | PASS |
| `T7` | L6 · ALTER TABLE เพิ่ม private_key → ถูกปฏิเสธที่ชั้น DDL | PASS |
| `T8` | L6 · encrypted_key · mnemonic · sk · seed_phrase ถูกปฏิเสธทั้งหมด | PASS |
| `T9` | L6 · CREATE TABLE ที่มี privkey → ถูกปฏิเสธ | PASS |
| `T10` | คอลัมน์ชื่อธรรมดา (label) เพิ่มได้ปกติ · กฎไม่กว้างเกิน | PASS |
| `T11` | kms_key_ref ที่เป็นค่าดิบ → ถูกปฏิเสธ | PASS |
| `T12` | event trigger มีอยู่จริงและเปิดใช้งาน | PASS |
| `T13` | ขอ OTP ซ้ำภายใน cooldown → ถูกปฏิเสธ | PASS |
| `T14` | หนึ่งเบอร์มี challenge PENDING ได้อันเดียว | PASS |
| `T15` | ขอ OTP ครบโควตาในหนึ่งชั่วโมง → ถูกปฏิเสธ | PASS |
| `T16` | เบอร์ที่ถูกล็อก → ขอ OTP ไม่ได้ | PASS |
| `T17` | ใส่รหัสผิด → WRONG_CODE · attempts เป็น 1 | PASS |
| `T18` | ใส่รหัสถูก → OK · VERIFIED · verified_at ถูกเติม | PASS |
| `T19` | ยืนยันซ้ำหลัง VERIFIED → ALREADY_USED | PASS |
| `T20` | ใส่ผิดครบ 5 ครั้ง → LOCKED · เบอร์ถูกล็อกด้วย | PASS |
| `T21` | LOCKED แล้วใส่รหัสถูกก็ไม่ผ่าน → LOCKED | PASS |
| `T22` | attempts เกิน max_attempts → ถูกปฏิเสธ | PASS |
| `T23` | challenge ที่หมดอายุ → EXPIRED · ใส่รหัสถูกก็ไม่ผ่าน | PASS |
| `T24` | F7 · แก้เบอร์ใน challenge → ถูกปฏิเสธ | PASS |
| `T25` | แก้ code_hash หรือ expires_at → ถูกปฏิเสธ | PASS |
| `T26` | F7 · สร้างลูกค้าโดยไม่อ้าง challenge → ถูกปฏิเสธ | PASS |
| `T27` | F7 · เบอร์ไม่ตรงกับ challenge → ถูกปฏิเสธ | PASS |
| `T28` | F7 · challenge ที่ยังไม่ VERIFIED → ถูกปฏิเสธ | PASS |
| `T29` | สมัครด้วย challenge ที่ถูก → ผ่าน · เบอร์มาจาก challenge | PASS |
| `T30` | challenge ที่ CONSUMED แล้ว ใช้สมัครอีกไม่ได้ | PASS |
| `T31` | เปลี่ยนเบอร์ลูกค้าตรงๆ → ถูกปฏิเสธ | PASS |
| `T32` | F12 · customer ไม่มีคอลัมน์รหัสผ่าน | PASS |
| `T33` | F12 · ยืนยันแล้วได้ session ทันที | PASS |
| `T34` | session เก็บแต่ token_hash · ไม่มีคอลัมน์เก็บ token | PASS |
| `T35` | wallet ซ้ำต่อเจ้าของเดียว → ถูกปฏิเสธ | PASS |
| `T36` | สองงาน provision บนลูกค้าเดียว → ถูกปฏิเสธ | PASS |
| `T37` | attempts นับไม่ตรงกับแถวจริง → ไม่ผ่าน | PASS |
| `T38` | ปิดท้าย · ไม่มีคอลัมน์ชื่อเข้าข่ายความลับทั้งฐานข้อมูล | PASS |
| `T21b` | ยิงรัวตอนล็อกแล้ว · บันทึกครบแต่ attempts ยังเป็น 5 | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### ข้อจำกัดที่รู้อยู่

- **การเทียบ `code_hash` ใน Postgres ไม่ใช่ constant time** · `bytea =` ใช้ `memcmp`
ยอมรับได้ที่นี่เพราะสิ่งที่เทียบคือ hash ไม่ใช่ OTP · คนที่วัดเวลาได้ก็ต้องเดา
hash ที่มี 2^256 ความเป็นไปได้ และ `max_attempts` ตัดการวัดซ้ำที่จำเป็นไปแล้ว
ถ้าวันหนึ่งต้องการ constant time จริง ต้องย้ายการเทียบไปที่โค้ด
ซึ่งแลกมาด้วยการที่ hash ต้องออกจากฐานข้อมูล
- **event trigger กันชื่อที่คิดไว้ ไม่ได้กันทุกวิธี** · `jsonb` ที่ชื่อ `metadata`
ใส่ key อะไรก็ได้ · คนที่ตั้งใจเลี่ยงยังเลี่ยงได้


### สิ่งที่ยังไม่ได้ตัดสิน

- **เปลี่ยนเบอร์** · ตอนนี้แก้ตรงๆ ไม่ได้ (T31) แต่ยังไม่มีเส้นทางที่ถูก
ต้องตอบว่ายืนยันเบอร์ใหม่แล้วย้าย wallet หรือสร้างบัญชีใหม่
และของที่ถืออยู่จะไปทางไหน
- **ลูกค้าที่ `PENDING_WALLET` ค้างนาน** เพราะ provision ล้ม · ตอนนี้เข้าแอปได้
แต่รับของไม่ได้ และยังไม่มีตัวแจ้งเตือนหรือลองใหม่อัตโนมัติ
- **`ip_hash` ใน `otp_attempt` ใช้ทำอะไรต่อ** · เก็บแล้วแต่ยังไม่มีกฎที่อ่านมันไปใช้
ถ้าจะทำ rate limit ต่อ IP ต้องตอบเรื่องคนที่อยู่หลัง NAT เดียวกันก่อน
- **เพดานต่อวัน** · ตอนนี้มีแต่ต่อชั่วโมง · คนที่ขอ 5 ครั้งทุกชั่วโมงทั้งวัน
ยังทำได้ 120 ครั้ง ซึ่งน่าจะเกินที่ควร
- **OTP หกหลักพอไหม** · ล้านแบบกับ 5 ครั้งที่ลองได้ แปลว่าโอกาสเดาถูก
1 ใน 200,000 ต่อ challenge · ยังไม่ได้ยืนยันกับฝ่าย risk ว่ารับได้


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0401](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0401) | ยืนยัน schema และ acceptance ของ FEAT-02 บน schema รวม | [EP-04](Roadmap) | [5](Sprint-Plan) | 5 |
| [BE-0402](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0402) | POST /v1/auth/otp/request และการจำกัดจำนวน | [EP-04](Roadmap) | [5](Sprint-Plan) | 5 |
| [BE-0403](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0403) | POST /v1/auth/otp/verify และการออก session | [EP-04](Roadmap) | [6](Sprint-Plan) | 5 |
| [BE-0404](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0404) | สร้าง wallet ของลูกค้าและสถานะ PENDING_WALLET | [EP-04](Roadmap) | [6](Sprint-Plan) | 5 |
| [BE-0405](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0405) | GET /v1/me | [EP-04](Roadmap) | [6](Sprint-Plan) | 2 |
| [BE-0491](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0491) | ตัดสินใจ: เปลี่ยนเบอร์ | [EP-04](Roadmap) | [6](Sprint-Plan) | 2 |
| [BE-0492](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0492) | ตัดสินใจ: ip_hash ใน otp_attempt ใช้ทำอะไรต่อ | [EP-04](Roadmap) | [6](Sprint-Plan) | 2 |
| [BE-0493](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0493) | ตัดสินใจ: เพดานต่อวัน | [EP-04](Roadmap) | [6](Sprint-Plan) | 2 |
| [BE-0494](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0494) | ตัดสินใจ: OTP หกหลักพอไหม | [EP-04](Roadmap) | [6](Sprint-Plan) | 2 |
| [BE-0495](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0495) | ปิดช่องว่าง: การเทียบ code_hash ใน Postgres ไม่ใช่ constant time | [EP-04](Roadmap) | [6](Sprint-Plan) | 3 |
| [BE-0496](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0496) | ปิดช่องว่าง: event trigger กันชื่อที่คิดไว้ ไม่ได้กันทุกวิธี | [EP-04](Roadmap) | [6](Sprint-Plan) | 3 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
createdb feat02
psql -d feat02 -f db/migration.sql      # ต้องรันด้วยสิทธิ์ที่สร้าง event trigger ได้
psql -d feat02 -f tests/acceptance.sql  # ต้องได้ ผ่าน 39 · ไม่ผ่าน 0

pip install pyyaml
python3 tests/contract-check.py          # ต้อง exit 0

npm i -D prisma typescript @types/node
export DATABASE_URL=postgres://localhost/feat02
npx prisma db pull
npx prisma generate
rm -rf typings/
npx tsc --noEmit
```

`migration.sql` ต้องการ `pgcrypto` สำหรับ `hmac()` และต้องรันด้วยสิทธิ์ที่
สร้าง event trigger ได้ · ถ้าสร้างไม่ได้ migration ยังสำเร็จแต่ T12 จะ FAIL
ซึ่งเป็นสัญญาณว่าการป้องกัน `L6` ที่ชั้น DDL ไม่ได้ติดตั้ง



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
