# FEAT-13 · Operation Status + Webhook

> เงินและระบบ · 10 ตาราง · 41 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 10 | 26 | 9 | 10 | **41** ผ่านทั้งหมด | 6 | 4 |

### FEAT-13 · Operation Status + Webhook

บอกโลกข้างนอกว่างานที่รับไว้เป็นอย่างไรแล้ว

```
pack13/
├── db/
│   ├── migration.sql       10 ตาราง · 26 index · 9 trigger (2 ตัว deferred)
│   └── schema.prisma       ตรวจแล้วตรงกัน 10/10 ตาราง 7/7 enum
├── api/
│   └── openapi.yaml        OpenAPI 3.1 · 5 path · 6 operation · 17 schema
├── src/
│   ├── types.ts            ตารางเส้นทางสถานะ · backoff · การตรวจประวัติ
│   └── status.service.ts   advance · get · claim · recordAttempt · replay
├── tests/
│   ├── acceptance.sql      41 ข้อรับประกัน
│   └── last-run.txt         ผลรันจริง
└── diagrams/
    ├── sequence.{mmd,svg}  สองทางที่ร้านรู้สถานะ · ดึง และ ส่ง
    ├── er.{mmd,svg}        ความสัมพันธ์ของ 10 ตาราง
    └── state.{mmd,svg}     เส้นทางสถานะทั้งหมด รวม reorg
```

ทุก pack ก่อนหน้านี้ **เขียน** `operation` `operation_step` `operation_event`
pack นี้คือตัวที่ **อ่าน** มันแล้วเล่าให้คนข้างนอกฟัง

**41** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **10** ตารางที่รันจริง · **26** index · **9** trigger · **10** ฟังก์ชัน


## แผนภาพ

เขียนด้วย Mermaid · GitHub เรนเดอร์ให้เอง แก้ข้อความในนี้ได้ตรงๆ ไม่ต้องวาดใหม่

### เส้นทางของหนึ่งคำขอ

```mermaid
sequenceDiagram
    autonumber
    actor Shop as ร้าน
    participant Api as api
    participant Db as postgres
    participant Idx as indexer
    participant Wrk as webhook worker
    participant Hook as ปลายทางของร้าน

    Note over Shop,Hook: สองทางที่ร้านรู้สถานะ · ดึง และ ส่ง

    rect rgb(238,244,252)
        Note over Shop,Db: ทางที่หนึ่ง · ดึง
        Shop->>Api: GET /v1/operations/op_x<br/>If-None-Match
        Api->>Db: อ่าน operation + steps + events
        Note right of Db: สถานะอ่านจาก event แถวสุดท้าย<br/>ไม่ใช่จากช่อง operation.status<br/>สองค่านี้ตรงกันอยู่แล้วแต่อ่านจาก event<br/>ทำให้ API กับสิ่งที่ client ควรเชื่อเป็นอันเดียวกัน
        Api-->>Shop: 200 + ETag + Retry-After<br/>หรือ 304 ถ้า seq ไม่เปลี่ยน
    end

    Note over Shop,Hook: ---- สถานะเปลี่ยนจริง ----

    Idx->>Db: advance(op_x, SUBMITTED)

    rect rgb(252,240,238)
        Note over Idx,Db: ทุกการเปลี่ยนสถานะเขียนสองที่ใน transaction เดียว
        Idx->>Db: UPDATE operation SET status
        Idx->>Db: INSERT operation_event (seq, from, to)
        Note right of Db: trg_opevent_chain_intact<br/>seq ต้องต่อจากแถวก่อนพอดี<br/>from_status ต้องตรงกับ to_status แถวก่อน<br/><br/>trg_status_has_event ตอน COMMIT<br/>เปลี่ยนสถานะโดยไม่เขียน event = COMMIT ล้ม
    end

    rect rgb(252,246,232)
        Note over Idx,Db: ตั้งคิวส่งให้ทุก endpoint ที่สนใจ
        Idx->>Db: INSERT webhook_delivery<br/>payload + signature + signed_at
        Note right of Db: เซ็นตอนนี้ เก็บทั้ง body และลายเซ็น<br/>trg_delivery_terminal_immutable ไม่ยอมให้แก้ทีหลัง<br/><br/>trg_delivery_event_exists<br/>ส่งเรื่องที่ไม่ได้เกิดขึ้นไม่ได้
    end

    Note over Shop,Hook: ---- ทางที่สอง · ส่ง ----

    Wrk->>Db: claim · FOR UPDATE SKIP LOCKED<br/>WHERE PENDING AND next_attempt_at <= now()
    Note right of Db: trg_delivery_order_gate<br/>ลำดับก่อนหน้าต้องจบ (SENT หรือ DEAD)<br/>worker ไม่ต้องเรียงเอง และเรียงผิดไม่ได้

    Wrk->>Hook: POST url<br/>X-Signature sha256 ของ signedAt จุด body

    alt ร้านตอบ 2xx
        Hook-->>Wrk: 200
        Wrk->>Db: INSERT attempt (response_status 200)
        Wrk->>Db: UPDATE delivery SENT
        Note right of Db: trg_attempt_count_matches ตอน COMMIT<br/>attempt ต้องตรงกับจำนวนแถวจริง
    else ร้านตอบ 5xx หรือไม่ตอบ
        Hook-->>Wrk: 500 หรือ timeout
        Wrk->>Db: INSERT attempt (response_status 500 หรือ error_note)
        Note right of Db: ck_attempt_outcome<br/>ต้องมีคำตอบหรือ error อย่างใดอย่างหนึ่ง<br/>ไม่ใช่ทั้งสอง และไม่ใช่ไม่มีเลย

        alt ยังไม่ครบ max_attempts
            Wrk->>Db: UPDATE PENDING · next_attempt_at = now + f_backoff(n)
            Note right of Db: 1 → 1 นาที · 6 → 32 นาที · เพดาน 60
        else ครบแล้ว
            Wrk->>Db: UPDATE DEAD
            Note right of Db: ไม่บล็อกลำดับถัดไป<br/>รับไม่ได้ครั้งหนึ่ง ไม่ควรแปลว่าไม่ได้รับอะไรอีกตลอดกาล
        end
    end

    Note over Shop,Hook: ---- ร้านมาดูว่าทำไมไม่ได้รับ ----

    Shop->>Api: GET /v1/webhook-endpoints/ep_1/deliveries
    Api->>Db: อ่าน delivery + attempts
    Note right of Db: Group E · เก็บคำตอบที่ร้านตอบกลับมาจริง<br/>เวลาที่ใช้ · error ที่เจอ<br/>chain ไม่รู้เรื่องพวกนี้ และจะไม่มีวันรู้
    Api-->>Shop: 200 ประวัติการยิงทุกครั้ง

    Shop->>Api: POST /v1/webhook-deliveries/wd_x/replay
    Note right of Api: สร้างแถวใหม่ · ไม่ปลุกแถวเดิม<br/>แถวเดิมเป็นหลักฐาน แก้ย้อนหลังได้ก็เลิกเป็นหลักฐาน
    Api->>Db: INSERT webhook_delivery (delivery_seq ถัดไป)
    Api-->>Shop: 202
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    merchant ||--o{ webhook_endpoint : "ลงทะเบียนไว้"
    webhook_endpoint ||--o{ webhook_delivery : "คิวของปลายทางนี้"
    operation ||--o{ webhook_delivery : "เรื่องที่ส่ง"
    webhook_delivery ||--o{ webhook_delivery_attempt : "ยิงกี่ครั้ง"

    operation ||--o{ operation_event : "ประวัติ · ต่อเนื่องไม่ขาดช่วง"
    operation ||--o{ operation_step : "ขั้นของงาน"
    operation ||--o{ outbox : "commit พร้อมกัน"
    operation ||--o| idempotency_key : "คำตอบที่เก็บไว้"
    operation ||--o{ chain_event : "event ที่ตรงกัน"

    merchant {
        text id PK
        merchant_status status
    }

    operation {
        text id PK
        text actor_scope "ใช้กรองว่าใครเห็นงานไหน"
        operation_kind kind
        operation_status status "ไม่ monotonic · reorg ทำให้ถอยได้"
        text error_note
        timestamptz finalized_at
    }

    operation_event {
        text id PK
        text operation_id FK
        integer seq "UNIQUE กับ operation_id · เพิ่มเสมอ ไม่ขาดช่วง"
        operation_status from_status "NULL ได้ที่ seq 1 เท่านั้น"
        operation_status to_status "ต้องตรงกับ from_status ของแถวถัดไป"
        actor_type actor
        bytea tx_hash
    }

    operation_step {
        text id PK
        integer step_index "UNIQUE กับ operation_id"
        text name
        step_status status
        bytea tx_hash "UNIQUE"
    }

    webhook_endpoint {
        text id PK
        text merchant_id FK
        text url "https เท่านั้น"
        text secret_ref "kms:// เท่านั้น · ไม่เก็บค่าความลับ"
        text_array event_types "cardinality มากกว่าศูนย์ · ไม่ใช่ array_length"
        endpoint_status status
        integer max_attempts "1 ถึง 12"
    }

    webhook_delivery {
        text id PK
        text endpoint_id FK
        text operation_id FK
        integer event_seq "UNIQUE กับ endpoint และ operation"
        integer delivery_seq "ลำดับในคิว · ส่งเรียงตามนี้"
        text event_type
        jsonb payload "เซ็นแล้วแก้ไม่ได้"
        text signature "HMAC ของ signedAt จุด body"
        timestamptz signed_at
        delivery_status status "SENT และ DEAD แก้ไม่ได้"
        integer attempt "ต้องตรงกับจำนวนแถว attempt"
        timestamptz next_attempt_at "f_backoff ทวีคูณ"
        timestamptz claimed_at "IN_FLIGHT ต้องมีค่า"
    }

    webhook_delivery_attempt {
        text id PK
        text delivery_id FK
        integer attempt "UNIQUE กับ delivery_id"
        timestamptz started_at
        timestamptz finished_at "ไม่ก่อน started_at"
        integer response_status "มีอย่างใดอย่างหนึ่งกับ error_note"
        text response_body
        text error_note "ไม่มีทั้งสอง หรือมีทั้งสอง ถูกปฏิเสธ"
    }

    idempotency_key {
        text id PK
        text scope "UNIQUE กับ key"
        bytea fingerprint "hash ตรงๆ · ห้าม HMAC (IK-23)"
        jsonb response_body
    }

    outbox {
        text id PK
        text topic "ลงท้าย .vN"
        timestamptz sent_at
    }

    chain_event {
        text id PK
        bytea tx_hash "UNIQUE กับ log_index"
        integer log_index
        timestamptz orphaned_at "reorg เขียนที่นี่"
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction TB

    [*] --> PENDING : รับคำขอ · event seq 1

    PENDING --> SUBMITTED : ยิง tx ออกไป
    PENDING --> MANUAL_REVIEW : มีอะไรผิดก่อนยิง

    SUBMITTED --> CONFIRMED : เข้าบล็อกแล้ว
    SUBMITTED --> CHAIN_REVERTED : tx revert
    SUBMITTED --> ORPHANED : reorg · tx หลุดจาก chain
    SUBMITTED --> MANUAL_REVIEW

    CONFIRMED --> FINALIZED : ลึกพอที่จะถือว่าจบ
    CONFIRMED --> ORPHANED : reorg · บล็อกที่เคยเห็นหายไป
    CONFIRMED --> MANUAL_REVIEW

    ORPHANED --> SUBMITTED : ยิงใหม่
    ORPHANED --> MANUAL_REVIEW

    MANUAL_REVIEW --> SUBMITTED : คนสั่งให้ลองใหม่
    MANUAL_REVIEW --> CHAIN_REVERTED : คนสั่งให้ยกเลิก
    MANUAL_REVIEW --> FINALIZED : คนยืนยันว่าสำเร็จ

    note right of ORPHANED
        CONFIRMED มาที่นี่ได้
        ดูเหมือนถอยหลัง แต่ถูกต้อง
        status จึงไม่ monotonic
        client ต้องเทียบ seq ไม่ใช่ status
    end note

    note left of FINALIZED
        ปลายทาง · เลิก poll
        terminal ใน API เป็น true
    end note

    FINALIZED --> [*]
    CHAIN_REVERTED --> [*]
```

## RFD 6 ค้างไว้ · pack นี้ตัดสิน

`RFD 6 §3.2` ตั้งกฎของ Group D ว่า *ลบทิ้งทั้งตาราง แล้ว replay `chain_event`
ใหม่ ต้องได้ค่าเดิมเป๊ะ* และตั้งข้อสังเกตว่า `webhook_delivery` ทำแบบนั้นไม่ได้
จึงควรแยกเป็น Group E — **ยังไม่ตัดสิน**

ตัดสินว่า **แยก** และเหตุผลไม่ใช่เรื่องความสะดวก

1. ลบแล้ว replay **ไม่ได้แปลว่าได้ข้อมูลคืน** แต่แปลว่า **ยิง webhook
ไปหาร้านใหม่ทั้งหมด** · นั่นเป็นผลข้างเคียงกับคนอื่น ไม่ใช่การสร้างตารางใหม่
2. ไม่มีค่าไหนในตารางนี้ที่สืบกลับไปหา `chain_event` ได้เลย
`response_status` ที่ร้านตอบ · เวลาที่ยิงจริง · จำนวนครั้งที่ลอง
chain ไม่รู้เรื่องพวกนี้ และจะไม่มีวันรู้

| กลุ่ม | คืออะไร | ลบแล้ว |
|---|---|---|
| Group D | projection · สืบจาก chain ได้ | สร้างใหม่ได้ |
| Group E | บันทึกการทำงาน · หลักฐานว่าเราทำอะไรไป | หายเลย |

สามตารางที่เป็น Group E ใน pack นี้ — `webhook_endpoint` `webhook_delivery`
`webhook_delivery_attempt` · **ห้ามใส่ในสคริปต์ที่ลบ Group D เพื่อสร้างใหม่**

T31 ตรวจด้วยการนับว่าไม่มี foreign key จากสามตารางนี้ไปหา `chain_event`
ถ้าวันหนึ่งมีคนเพิ่มเข้ามา ข้อสรุปนี้ต้องถูกทบทวน


## ข้อสำคัญที่สุดสำหรับคนเขียน client

**`status` ไม่เดินหน้าทางเดียว**

reorg ทำให้ `CONFIRMED` กลายเป็น `ORPHANED` ได้ ซึ่งดูเหมือนถอยหลัง
แต่ถูกต้องตามความจริงของ chain

```
PENDING → SUBMITTED → CONFIRMED → ORPHANED → SUBMITTED → CONFIRMED → FINALIZED
seq 1        2            3           4          5           6            7
```

client ที่สมมติว่าสถานะเดินหน้าเสมอ แล้วทิ้ง event ที่ "ถอยหลัง"
จะทิ้ง event ที่สำคัญที่สุดไป — ตัวที่บอกว่างานที่คิดว่าเสร็จแล้วยังไม่เสร็จ

ใช้ **`eventSeq`** เทียบ · มันเพิ่มขึ้นเสมอ ไม่มีข้อยกเว้น
`isBackwardLooking()` ใน `types.ts` มีไว้ให้เห็นว่าข้อนี้คิดแล้ว ไม่ใช่ลืม


## ประวัติครบเสมอ · สามชั้น

`operation_event` คือสิ่งที่ client ควรอ่าน ไม่ใช่ `operation.status`
แต่ประวัติที่ขาดหรือโกหกก็ไร้ประโยชน์เท่ากัน จึงบังคับสามข้อ

| กฎ | กันอะไร |
|---|---|
| `seq` ต้องต่อจากแถวก่อนหน้าพอดี | ประวัติขาดช่วง |
| `from_status` ต้องตรงกับ `to_status` ของแถวก่อน | ประวัติโกหก |
| `trg_status_has_event` ตอน `COMMIT` | เปลี่ยนสถานะเงียบๆ ไม่เขียนประวัติ |

ข้อที่สามต้อง deferred เพราะลำดับการเขียนไม่แน่ — บางที่อัปเดต `operation` ก่อน
บางที่เขียน event ก่อน ทั้งสองแบบถูก ขอแค่ตอน `COMMIT` มันครบ

ผลที่ได้ตรงไปตรงมา

```
UPDATE 1
ERROR:  operation o1 อยู่สถานะ SUBMITTED แต่ event แถวสุดท้ายจบที่ PENDING
HINT:  ทุกการเปลี่ยนสถานะต้องมีแถว operation_event รองรับ
```

T7 ตรวจทิศทางกลับด้วย — เขียน event โดยสถานะไม่เปลี่ยนก็ไม่ผ่าน
ประวัติที่เล่าเกินสิ่งที่เกิดขึ้น ก็ผิดเหมือนกัน


## webhook ของงานเดียวกันมาถึงเรียงตามลำดับ

`trg_delivery_order_gate` บังคับให้ delivery ลำดับก่อนหน้าจบ
(`SENT` หรือ `DEAD`) ก่อนจะยิงลำดับถัดไป ต่อหนึ่ง `(endpoint, operation)`

ทางที่ไม่เลือก — ส่งขนานกันแล้วให้ร้านเรียงเอง
**นั่นคือการย้ายปัญหาไปให้คนที่มีข้อมูลน้อยกว่าเรา** ร้านที่เขียนโค้ด
แบบตรงไปตรงมาจะเขียนสถานะทับด้วยค่าที่มาถึงทีหลัง ซึ่งผิดเมื่อมันมาสลับกัน

สองข้อที่ตามมา และทั้งคู่จำเป็น

- คิวของแต่ละ endpoint **แยกกัน** (T24) · ร้านที่รับไม่ได้ไม่ทำให้ร้านอื่นรอ
- `DEAD` **ไม่บล็อก** ลำดับถัดไป (T23) · รับไม่ได้ครั้งหนึ่ง ไม่ควรแปลว่า
ไม่ได้รับอะไรอีกเลยตลอดกาล


## จบแล้วแก้ไม่ได้

`SENT` และ `DEAD` แก้ไม่ได้ และ `payload` กับ `signature` แก้ไม่ได้เลย
ตั้งแต่สร้าง · ตารางนี้เป็นหลักฐานว่าเราส่งอะไรไปและได้คำตอบอะไร
แก้ย้อนหลังได้ก็เลิกเป็นหลักฐาน

**การส่งซ้ำคือการสร้างแถวใหม่** ไม่ใช่การปลุกแถวเดิม
แถวใหม่ได้ `deliverySeq` ถัดไปของคิวนั้น และเซ็นใหม่ด้วยเวลาใหม่


## ลายเซ็นใส่เวลาเข้าไปด้วย

```
X-Signature: sha256=<hex>
HMAC-SHA256(secret, "<signedAt>.<raw body>")
```

เซ็นแค่ body ไม่พอ — ใครที่ดักได้ครั้งหนึ่งจะส่งซ้ำได้ตลอดไป
ใส่ `signedAt` ในสิ่งที่เซ็น ร้านจึงปฏิเสธ body เก่าได้ (แนะนำ 5 นาที)

และตรวจจาก **byte ดิบ** ไม่ใช่จาก JSON ที่ parse แล้ว serialize ใหม่
`verifyWebhook()` ใน `status.service.ts` เป็นตัวอย่างที่เอาไปใช้ได้เลย
เทียบด้วย `timingSafeEqual`

##### secret ไม่อยู่ในฐานข้อมูล

`webhook_endpoint.secret_ref` เก็บแค่ `kms://...` และ
`trg_endpoint_no_plain_secret` ปฏิเสธถ้าเผลอยัดค่าดิบลงไป (T15)
นี่คือ `L6` ในรูปของ webhook — ตาราง `wallet` ไม่มีคอลัมน์ private key
ตาราง `webhook_endpoint` ก็ไม่มีคอลัมน์ secret

API คืน `secret` **ครั้งเดียวตอนสร้าง** ลืมแล้วต้องหมุนใหม่ ไม่ใช่ขอดูอันเดิม


## บั๊กที่การทดสอบจับได้

T16 FAIL รอบแรก — `eventTypes` ที่เป็น array ว่างเล็ดลอดผ่าน `CHECK` ไปได้

```sql
-- ที่เขียนไว้ตอนแรก
CHECK (array_length(event_types, 1) >= 1)
```

`array_length(ARRAY[]::text[], 1)` คืน **`NULL`** ไม่ใช่ `0`
และ `CHECK` ที่ประเมินได้ `NULL` **ถือว่าผ่าน** (ล้มเฉพาะเมื่อได้ `FALSE`)
array ว่างจึงเข้าไปได้ และ endpoint นั้นจะไม่เคยได้รับ event อะไรเลย
โดยที่ร้านคิดว่าตั้งค่าไว้แล้ว

```sql
-- ที่แก้เป็น
CHECK (cardinality(event_types) >= 1
       AND array_position(event_types, NULL) IS NULL)
```

`cardinality` คืน `0` ให้ array ว่าง ซึ่งเป็นสิ่งที่ต้องการ
และเติมการกัน `NULL` ที่อยู่ในนั้นด้วย เพราะ `ARRAY[NULL]` มี cardinality 1
แต่ก็ไร้ประโยชน์เหมือนกัน

บทเรียน — ใน `CHECK` ทุกฟังก์ชันที่คืน `NULL` ได้ คือช่องว่างที่เปิดอยู่
`array_length` เป็นตัวที่เจอบ่อยที่สุดเพราะชื่อมันฟังดูปลอดภัย


## บั๊กที่เจอตอนเขียน README แล้วย้อนไปแก้

เขียนหัวข้อ "สิ่งที่ยังไม่ได้ตัดสิน" ไปถึงข้อหนึ่งแล้วพบว่า `replay()`
จะพังตอนรันจริง — แถวใหม่ใช้ `event_seq` เดิม แต่ `uq_delivery_event`
เป็น `UNIQUE (endpoint_id, operation_id, event_seq)` เต็ม จึงชนทุกครั้ง

สองทางที่เป็นไปได้

| ทาง | ผล |
|---|---|
| ปล่อย unique เต็ม | ส่งซ้ำเป็นไปไม่ได้เลย · ซึ่งขัดกับ endpoint ที่ออกแบบไว้ |
| เอา unique ออกทั้งก้อน | ยิง event เดียวซ้ำโดยไม่ได้ตั้งใจก็ผ่าน |

ทางที่เลือกคือข้อที่สาม — เพิ่มคอลัมน์ `replay_of` แล้วทำ index เป็น partial

```sql
CREATE UNIQUE INDEX uq_delivery_event
  ON webhook_delivery (endpoint_id, operation_id, event_seq)
  WHERE replay_of IS NULL;
```

ยังรักษาข้อที่ต้องการไว้ — **ส่งครั้งแรกของ event หนึ่งได้ครั้งเดียว** (T24e)
และเปิดทางให้ส่งซ้ำอย่างชัดเจน โดยที่แถวซ้ำชี้กลับไปที่ของเดิมได้
`trg_replay_valid` ตรวจเพิ่มว่าของเดิมต้อง `DEAD` (T24c)
และต้องเป็น event เดียวกัน (T24d) — ไม่ตรงก็ไม่ใช่การส่งซ้ำ มันคือการส่งเรื่องอื่น

บทเรียน — การเขียน README ทำให้ต้องอธิบายโค้ดเป็นประโยค และประโยค
ที่เขียนไม่จบคือที่ที่โค้ดยังไม่ถูก · ถ้าข้ามไปเขียน "ยังไม่ได้ตัดสิน"
มันจะกลายเป็นโค้ดที่พังตอนรันจริงแล้วมีเอกสารรับรองว่ารู้อยู่แล้ว
ซึ่งแย่กว่าไม่มีเอกสาร


## เรื่องที่เสียเวลาไปรอบหนึ่ง

**`SET CONSTRAINTS ALL IMMEDIATE` ไม่ใช่การตรวจครั้งเดียว**
มันเปลี่ยนโหมดไปจนจบ transaction · ไม่ตั้งกลับเป็น `DEFERRED`
ทุกการเขียนถัดไปจะถูกตรวจทีละสเตตเมนต์ ซึ่งผิดความหมายของกฎที่ออกแบบ
ให้ตรวจเป็นชุด และทำให้เทสต์ข้อถัดไปพังโดยไม่เกี่ยวกับสิ่งที่มันทดสอบ

และเอาสองสเตตเมนต์นี้ไปใส่ในฟังก์ชันแล้วเรียกจาก `DO` block ไม่ได้
จะได้ `stack depth limit exceeded` · จึงต้องเขียนตรงๆ ใน block

ข้อดีคือ ถ้า `IMMEDIATE` ระเบิด บรรทัดถัดไปไม่ได้รัน แต่ subtransaction
ของ `DO` block ที่จับ exception จะ rollback โหมดกลับให้เอง — ตรวจแล้วว่าจริง

**และบทเรียนเดิมจาก FEAT-12 ที่โผล่มาอีก** — `DO` block ที่คาดว่าจะ `raise`
จะ rollback ของที่มันสร้างเองไปด้วย ทำให้เทสต์ถัดไปเจอสถานะที่ไม่ได้ตั้งใจ
รอบนี้มันลามเป็นลูกโซ่ยาว กว่าจะเห็นต้นเหตุก็ไล่ย้อนไปสามข้อ
**ฉากต้องอยู่นอก block ที่อาจล้ม เสมอ**


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

ดูในหัวข้อด้านบน · กฎของ pack นี้อธิบายไว้ในส่วนการตัดสินใจ

### ตารางที่ pack นี้สร้าง

`merchant` `idempotency_key` `operation` `operation_step` `operation_event` `outbox` `chain_event` `webhook_endpoint` `webhook_delivery` `webhook_delivery_attempt`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `GET` | `/v1/operations/{operationId}` | สถานะงานและประวัติทั้งหมด | — |
| `GET` | `/v1/operations` | งานของผู้เรียก เรียงใหม่ไปเก่า | — |
| `GET` | `/v1/webhook-endpoints` | ปลายทางที่ลงทะเบียนไว้ | — |
| `POST` | `/v1/webhook-endpoints` | ลงทะเบียนปลายทางใหม่ | — |
| `GET` | `/v1/webhook-endpoints/{endpointId}/deliveries` | ประวัติการส่งของปลายทางนี้ | — |
| `POST` | `/v1/webhook-deliveries/{deliveryId}/replay` | ส่งซ้ำงานที่ DEAD | ต้องมี |

## Acceptance criteria · 41 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | operation ใหม่มี event seq 1 · from_status เป็น NULL | PASS |
| `T2` | event seq 2 ที่ from_status เป็น NULL → ถูกปฏิเสธ | PASS |
| `T3` | event seq 1 ซ้ำ → ถูกปฏิเสธ | PASS |
| `T4` | event กระโดดจาก seq 1 ไป 5 → ถูกปฏิเสธ | PASS |
| `T5` | from_status ไม่ตรงกับแถวก่อนหน้า → ถูกปฏิเสธ | PASS |
| `T6` | เปลี่ยนสถานะโดยไม่เขียน event → ไม่ผ่าน | PASS |
| `T7` | เขียน event โดยสถานะไม่เปลี่ยน → ไม่ผ่าน | PASS |
| `T8` | เปลี่ยนสถานะพร้อม event ครบ → ผ่าน · seq เดินเป็น 2 | PASS |
| `T9` | เส้นทางปกติ 4 ขั้น · finalized_at ถูกเติมให้เอง | PASS |
| `T10` | FINALIZED กลับไป SUBMITTED → ถูกปฏิเสธ | PASS |
| `T11` | PENDING ข้ามไป FINALIZED → ถูกปฏิเสธ | PASS |
| `T12` | reorg · CONFIRMED → ORPHANED → SUBMITTED → จบได้ | PASS |
| `T13` | seq เรียง 1..7 ติดกัน แม้ status จะถอยกลางทาง | PASS |
| `T14` | endpoint ที่เป็น http → ถูกปฏิเสธ | PASS |
| `T15` | L6 · เก็บ secret ดิบแทน reference → ถูกปฏิเสธ | PASS |
| `T16` | endpoint ที่ไม่ระบุ event_types → ถูกปฏิเสธ | PASS |
| `T17` | ส่ง webhook เรื่อง event ที่ไม่เคยเกิด → ถูกปฏิเสธ | PASS |
| `T18` | event เดียวส่งไป endpoint เดิมซ้ำ → ชน uq_delivery_event | PASS |
| `T19` | event เดียวส่งได้หลาย endpoint · เป็นงานคนละชิ้น | PASS |
| `T20` | delivery_seq ซ้ำ → ชน uq_delivery_seq | PASS |
| `T21` | ยิงลำดับ 2 ก่อนลำดับ 1 จบ → ถูกปฏิเสธ | PASS |
| `T22` | ลำดับ 1 SENT แล้ว → ลำดับ 2 ยิงได้ | PASS |
| `T23` | ลำดับ 1 DEAD → ลำดับ 2 ยังยิงได้ | PASS |
| `T24` | คิวของ endpoint แยกกัน · ไม่บล็อกข้ามกัน | PASS |
| `T25` | delivery ที่ SENT แล้ว แก้ไม่ได้ | PASS |
| `T26` | แก้ payload หลังเซ็นแล้ว → ถูกปฏิเสธ | PASS |
| `T27` | attempt ที่ไม่มีทั้งคำตอบและ error → ถูกปฏิเสธ | PASS |
| `T28` | attempt ที่มีทั้งคำตอบและ error → ถูกปฏิเสธ | PASS |
| `T29` | attempt นับไม่ตรงกับแถวจริง → ไม่ผ่าน | PASS |
| `T30` | backoff ทวีคูณและมีเพดาน · 1 → 1 นาที · 6 → 32 นาที · เพดาน 60 | PASS |
| `T31` | Group E · ไม่มี FK จากตารางส่ง webhook ไปหา chain_event | PASS |
| `T32` | Group E · เก็บคำตอบของร้าน เวลาที่ใช้ และ error ที่เจอ | PASS |
| `T33` | คิวหยิบเฉพาะที่ถึงเวลา · ที่ยังไม่ถึงเวลาไม่ถูกหยิบ | PASS |
| `T34` | IN_FLIGHT โดยไม่มี claimed_at → ถูกปฏิเสธ | PASS |
| `T35` | SENT โดยไม่มี sent_at → ถูกปฏิเสธ | PASS |
| `T36` | outbox topic ไม่มี .vN → ถูกปฏิเสธ | PASS |
| `T37` | ปิดท้าย · ทุก operation สถานะตรง event และ seq ไม่ขาดช่วง | PASS |
| `T24b` | ส่งซ้ำแถวที่ DEAD ได้ · event_seq เดิม · ชี้กลับของเดิม | PASS |
| `T24c` | ส่งซ้ำแถวที่ SENT แล้ว → ถูกปฏิเสธ | PASS |
| `T24d` | ส่งซ้ำที่อ้าง event อื่น → ถูกปฏิเสธ | PASS |
| `T24e` | ส่งครั้งแรกของ event เดิมซ้ำ → ยังถูกปฏิเสธ | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### สิ่งที่ยังไม่ได้ตัดสิน

- **งานที่ค้าง `IN_FLIGHT`** เพราะ worker ตาย · ตอนนี้ `claimed_at` มีไว้ให้หาได้
แต่ยังไม่มีตัวปล่อยคืนอัตโนมัติ · ต้องตอบว่ารอนานเท่าไรถึงถือว่าตาย
และการปล่อยคืนจะทำให้ส่งซ้ำซึ่งร้านต้องรับได้
- **`PAUSED` endpoint** · ตอนนี้ไม่ตั้งคิวให้ แต่ยังไม่ได้ตอบว่า event
ที่เกิดระหว่าง pause จะถูกส่งย้อนหลังเมื่อ resume หรือหายไปเลย
- **เพดานขนาด payload** และการตัด `response_body` ที่ร้านตอบกลับมา
ตอนนี้เก็บทั้งก้อน ซึ่งร้านที่ตอบ HTML หน้า error ยาวๆ จะกินที่


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0901](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0901) | ยืนยัน schema และ acceptance ของ FEAT-13 บน schema รวม | [EP-09](Roadmap) | [12](Sprint-Plan) | 5 |
| [BE-0902](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0902) | GET operations ดูสถานะงาน | [EP-09](Roadmap) | [12](Sprint-Plan) | 5 |
| [BE-0903](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0903) | จัดการ webhook endpoint ของร้าน | [EP-09](Roadmap) | [12](Sprint-Plan) | 5 |
| [BE-0904](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0904) | worker ส่ง webhook และการเรียงลำดับ | [EP-09](Roadmap) | [12](Sprint-Plan) | 8 |
| [BE-0905](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0905) | ส่งซ้ำ webhook ที่ล้มเหลว | [EP-09](Roadmap) | [12](Sprint-Plan) | 3 |
| [BE-0906](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0906) | เอกสาร API สาธารณะและ changelog | [EP-09](Roadmap) | [13](Sprint-Plan) | 5 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
createdb feat13
psql -d feat13 -f db/migration.sql
psql -d feat13 -f tests/acceptance.sql     # ต้องได้ ผ่าน 41 · ไม่ผ่าน 0

npm i -D prisma typescript @types/node
export DATABASE_URL=postgres://localhost/feat13
npx prisma db pull
npx prisma generate
rm -rf typings/
npx tsc --noEmit
```

`StatusService.advance()` เป็นทางเดียวที่ควรเปลี่ยนสถานะ
เขียน `UPDATE operation` ตรงๆ ที่อื่นจะไม่ผ่าน `COMMIT`
ซึ่งเป็นสิ่งที่ต้องการ — มีทางเดียวแล้วบังคับทางนั้นให้ถูก
ง่ายกว่ามีสิบทางแล้วหวังว่าทุกทางจำกฎได้



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
