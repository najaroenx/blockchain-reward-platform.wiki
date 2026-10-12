# FEAT-06 · Point Balance · bucket + expiry

> แต้มและคูปอง · 9 ตาราง · 20 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 9 | 14 | 2 | 7 | **20** ผ่านทั้งหมด | 3 | 2 |

### FEAT-06 · Point Balance · dev pack

อ่านยอด point · พยากรณ์การหมดอายุ · แจ้งเตือนล่วงหน้า

```
pack06/
├── api/openapi.yaml          OpenAPI 3.1 · validate ผ่าน
├── db/migration.sql          DDL + 7 ฟังก์ชันอ่าน · รันบน PostgreSQL 16 จริงแล้ว
├── db/schema.prisma          entity · ตรงกับ DB ทุกคอลัมน์
├── src/types.ts              type ที่ใช้ร่วมกัน · tsc strict ผ่าน
├── src/balance.service.ts    ชั้นอ่าน + job หาคนที่ต้องแจ้งเตือน
├── tests/acceptance.sql      20 ข้อรับประกัน · PASS 20 FAIL 0
└── diagrams/                 sequence · ER · state
```

**ชุดนี้เป็นฝั่งอ่านล้วน** — ไม่มี `operation` ไม่มี `outbox` ไม่มี chain tx
จึงไม่ต้องใช้ `Idempotency-Key` เลย ยกเว้น endpoint บันทึกการแจ้งเตือนที่กันซ้ำด้วย unique index แทน

**20** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **9** ตารางที่รันจริง · **14** index · **2** trigger · **7** ฟังก์ชัน


## แผนภาพ

เขียนด้วย Mermaid · GitHub เรนเดอร์ให้เอง แก้ข้อความในนี้ได้ตรงๆ ไม่ต้องวาดใหม่

### เส้นทางของหนึ่งคำขอ

```mermaid
sequenceDiagram
    autonumber
    participant C as client
    participant A as api
    participant D as PostgreSQL
    participant J as notify job
    participant M as ผู้ส่งข้อความ

    rect rgb(248,249,250)
    Note over C,D: อ่านยอด · ไม่มี transaction ไม่มี chain
    C->>+A: GET /v1/point-balances?pointTypeId&holderId&asOf
    A->>A: asOf ไม่ส่งมา → ใช้เวลาปัจจุบันของ server
    A->>+D: f_unexpired_total(pt, kind, holder, as_of)
    Note right of D: index ix_bucket_live<br/>equality 3 ตัว แล้ว range บน expires_at<br/>INCLUDE amount จึง index-only scan
    D-->>-A: ยอดที่ยังไม่หมดอายุ
    A->>+D: f_reserved_total(pt, kind, holder)
    D-->>-A: ยอดที่ถูกกันไว้
    A->>+D: SELECT bucket ที่ amount > 0 ORDER BY expires_at
    D-->>-A: รายการ bucket
    A->>+D: watermark เทียบ indexer_cursor
    D-->>-A: asOfBlock และ lagBlocks
    A->>A: available = max(unexpired - reserved, 0)
    A-->>-C: { available, reserved, buckets[], freshness }
    end

    Note over C,D: ถามอดีตหรืออนาคตด้วย query เดียวกัน
    C->>+A: GET /v1/point-balances?asOf=2026-10-31
    A->>+D: ฟังก์ชันเดิม · ส่ง as_of คนละค่า
    D-->>-A: ก้อนที่จะหมดอายุก่อนวันนั้นถูกตัดออกเอง
    A-->>-C: ยอดของวันนั้น
    Note right of A: ไม่มี job ไปลดยอด<br/>เวลาเดินเอง คำตอบเปลี่ยนเอง

    Note over C,D: พยากรณ์การหมดอายุ
    C->>+A: GET /v1/point-balances/expiry-forecast?horizonDays=30
    A->>+D: f_expiry_forecast(...)
    D-->>-A: รวมตามวัน เรียงจากใกล้ไปไกล
    A-->>-C: { totalExpiring, days[] }

    rect rgb(248,249,250)
    Note over J,M: แจ้งเตือนล่วงหน้า · job รันเป็นรอบ
    J->>+D: หา bucket ที่ใกล้หมดอายุและยังไม่เคยแจ้งที่ระดับนี้
    Note right of D: LEFT JOIN expiry_notice<br/>แล้วกรอง n.id IS NULL
    D-->>-J: รายการ bucket
    loop แต่ละ bucket
        J->>+M: ส่งข้อความ
        M-->>-J: สำเร็จ
        J->>D: INSERT expiry_notice (bucket_id, threshold_days)
        alt เคยบันทึกไปแล้ว
            D-->>J: unique_violation → 409
            Note right of J: ไม่ใช่ error ที่ต้องแก้<br/>แปลว่า job อีกตัวทำไปแล้ว
        else bucket หมดอายุไปแล้ว
            D-->>J: check_violation → 422
        end
    end
    end
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    MERCHANT   ||--o{ POINT_TYPE : "ออก point"
    POINT_TYPE ||--|| POINT_TYPE_CHAIN : "ค่าคงที่ของ contract"
    POINT_TYPE ||--o{ POINT_BALANCE_BUCKET : "ยอดแยกตาม epoch"
    CUSTOMER   ||--o{ POINT_BALANCE_BUCKET : "ถือยอด"
    POINT_BALANCE_BUCKET ||--o{ EXPIRY_NOTICE : "แจ้งได้หลายระดับ"

    POINT_TYPE_CHAIN {
        text point_type_id PK
        timestamptz genesis_at "จุดเริ่มนับ epoch"
        int epoch_seconds
        int validity_epochs
    }
    POINT_BALANCE_BUCKET {
        text id PK
        text point_type_id UK
        enum holder_kind UK
        text holder_id UK
        int epoch_index UK
        numeric amount "78,0 · ไม่มีคอลัมน์ยอดคงเหลือ"
        timestamptz received_at
        timestamptz expires_at "ต้องหลัง received_at"
    }
    RESERVATION {
        text id PK
        enum subject_type "POINT_BALANCE"
        text subject_id "pt|kind|holder"
        numeric amount "78,0"
        timestamptz released_at "null = ยังกันอยู่"
    }
    EXPIRY_NOTICE {
        text id PK
        text bucket_id UK "FK"
        int threshold_days UK "30 7 1 เท่านั้น"
        text channel "PUSH EMAIL SMS"
        timestamptz notified_at
    }
    PROJECTION_WATERMARK {
        boolean id PK "มีได้แถวเดียว"
        bigint last_block "ถอยหลังไม่ได้"
        timestamptz last_block_at
    }
    INDEXER_CURSOR {
        bytea contract_address PK
        bigint last_block "ใช้คำนวณ lag"
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction LR
    state "ใช้ได้" as LIVE
    state "เตือนแล้ว 30 วัน" as N30
    state "เตือนแล้ว 7 วัน" as N7
    state "เตือนแล้ว 1 วัน" as N1
    state "หมดอายุ" as GONE

    [*] --> LIVE : projector เขียน bucket
    LIVE --> N30 : เหลือ 30 วัน · job บันทึก notice
    N30 --> N7 : เหลือ 7 วัน
    N7 --> N1 : เหลือ 1 วัน
    LIVE --> GONE : now() เกิน expires_at
    N30 --> GONE
    N7 --> GONE
    N1 --> GONE
    GONE --> [*]
    note right of GONE
        ไม่มีใครเปลี่ยนสถานะนี้
        ไม่มี event ไม่มี cron
        เวลาเดินผ่าน expires_at แล้ว
        query ก็เลิกนับก้อนนี้เอง
    end note
    note right of N7
        uq_notice (bucket_id, threshold_days)
        ทำให้แจ้งซ้ำระดับเดิมเป็นไปไม่ได้
        job รันซ้ำกี่รอบลูกค้าก็ได้ข้อความเดียว
    end note
```

## หลักเดียวที่ทั้งชุดตั้งอยู่บน · ทุก query รับ as_of

```sql
CREATE FUNCTION f_available_points(..., p_as_of timestamptz) RETURNS numeric
LANGUAGE sql STABLE AS $$ ... WHERE expires_at > p_as_of ... $$;
```

ฟังก์ชันอ่านทุกตัว **ไม่เรียก `now()` ข้างใน** · คำตอบจึงเป็นฟังก์ชันบริสุทธิ์ของ (ข้อมูล, เวลา)

ได้สามอย่างมาฟรี

|  |  |
|---|---|
| ทดสอบซ้ำได้ | fixture ใช้เวลาตายตัว `T0()` ผลลัพธ์ไม่ขึ้นกับว่ารัน test ตอนไหน |
| ถามอดีตได้ | "ยอดเมื่อสิ้นเดือนที่แล้วเท่าไหร่" คือ query เดิม ส่ง `as_of` คนละค่า |
| ถามอนาคตได้ | "อีก 30 วันจะเหลือเท่าไหร่" ก็ query เดิม |

**T19 บังคับข้อนี้ที่ระดับ catalog** — อ่าน `pg_get_functiondef` ของทุกฟังก์ชันอ่าน
แล้วยืนยันว่าไม่มีตัวไหนเรียก `now()` และทุกตัวประกาศเป็น `STABLE` ไม่ใช่ `VOLATILE`
ใครเผลอเติม `now()` เข้าไป test แดงทันที

```
T1  ถาม ณ วันนี้           → 600
T2  ถาม ณ 30 วันก่อน      → 1100   (ก้อน 500 ยังไม่หมดอายุตอนนั้น)
T3  ถามล่วงหน้า 10 วัน     → 500
T3  ถามล่วงหน้า 30 วัน     → 300
```

ไม่มี job ไหนไปลดยอด · **เวลาเดินเอง คำตอบเปลี่ยนเอง**


## ไม่มีคอลัมน์ available ที่ไหนในฐานข้อมูล

ถ้าเก็บยอดคงเหลือไว้เป็นตัวเลข ค่าจะผิดทันทีที่เวลาเดินผ่านวันหมดอายุ
โดยไม่มี event อะไรมากระตุ้นให้อัปเดต — นี่คือสมบัติของ ERC-7818 ที่ RFD 10 ชี้ไว้

**T18 ตรวจทั้งฐานข้อมูล** ว่าไม่มีคอลัมน์ชื่อ `available` `cached_balance`
`current_balance` หรือ `remaining_balance` อยู่ที่ไหนเลย


## index ที่ query ใช้จริง · พิสูจน์ด้วย EXPLAIN

```sql
CREATE INDEX ix_bucket_live
  ON point_balance_bucket (point_type_id, holder_kind, holder_id, expires_at)
  INCLUDE (amount)
  WHERE amount > 0;
```

ลำดับคอลัมน์ตามรูปของ query — สามตัวแรกเป็น equality ตัวสุดท้ายเป็น range
`INCLUDE (amount)` ทำให้เป็น index-only scan ไม่ต้องแตะ heap เลย
`WHERE amount > 0` ทำให้ขนาด index เท่ากับจำนวน bucket ที่ยังมียอด ไม่ใช่ทั้งประวัติ

**T20 ใส่ข้อมูล 5000 แถว รัน `ANALYZE` แล้วอ่าน plan จริงจาก `EXPLAIN`**
ยืนยันว่า planner เลือก `ix_bucket_live` จริง ไม่ใช่สแกนทั้งตาราง

```sql
FOR line IN EXECUTE format('EXPLAIN (COSTS OFF) SELECT ...') LOOP
  INSERT INTO _plan VALUES (line);
END LOOP;
SELECT bool_or(line ILIKE '%ix_bucket_live%') INTO uses_index FROM _plan;
```

เป็น test เดียวในชุดทั้งหมดที่ตรวจ **performance** ไม่ใช่ correctness
ถ้าวันหนึ่งมีคนลบ index หรือเปลี่ยนลำดับคอลัมน์ test จะแดงก่อนที่ production จะช้า


## ทำไมไม่ใช้ materialized view

เป็นทางเลือกแรกที่คนมักนึกถึง แต่มันย้อนกลับไปสร้างปัญหาเดิม

|  | matview | query สด |
|---|---|---|
| ความเร็ว | เร็วกว่า | เร็วพอด้วย index-only scan |
| ความถูกต้อง | **ผิดระหว่างรอบ refresh** | ถูกเสมอ |
| ถามอดีต/อนาคตได้ไหม | ไม่ได้ | ได้ |

matview ต้อง refresh เป็นรอบ · ระหว่างรอบ ยอดที่เพิ่งหมดอายุจะยังนับอยู่
ซึ่งคือปัญหาเดียวกับการเก็บคอลัมน์ `available` แค่ย้ายที่

ถ้าวันหนึ่งข้อมูลโตจนช้าจริง ทางที่ควรไปก่อนคือ partition ตาม `expires_at`
ไม่ใช่ cache ค่าที่ขึ้นกับเวลา


## ความทันของข้อมูล · ทุก response มี freshness

projection ตามหลัง chain เสมอ · ถ้าไม่บอก ผู้เรียกจะเข้าใจผิดว่ายอดที่เห็นคือยอดล่าสุด

```json
"freshness": { "asOfBlock": 1002, "lagBlocks": 3, "lagSeconds": 36 }
```

`projection_watermark` มีได้แถวเดียว (PK เป็น `boolean` + `CHECK (id)`)
และ **ถอยหลังไม่ได้** — trigger `trg_watermark_monotonic` กันไว้
เพราะ projection ที่ย้อนกลับแปลว่ามีการ replay ที่ไม่ควรมองเห็นจากฝั่งอ่าน


## การแจ้งเตือนก่อนหมดอายุ · ไม่มี cron ที่ไล่ลดยอด

มีแค่ query หา bucket ที่ใกล้หมดอายุและยังไม่เคยแจ้งที่ระดับนั้น

```sql
LEFT JOIN expiry_notice n ON n.bucket_id = b.id AND n.threshold_days = $2
WHERE ... AND n.id IS NULL
```

```sql
CREATE UNIQUE INDEX uq_notice ON expiry_notice (bucket_id, threshold_days);
```

job ที่รันซ้ำจึงไม่ทำให้ลูกค้าได้ข้อความเดิมสองรอบ · ถ้าได้ `409` แปลว่า job อีกตัว
ทำไปแล้ว ไม่ใช่ error ที่ต้องแก้ (`isBenignConflict()` ใน `types.ts`)

ระดับที่อนุญาตมีแค่ 30, 7, 1 วัน บังคับด้วย `CHECK (threshold_days IN (30,7,1))`
ไม่ใช่ค่าคงที่ในโค้ด · และ `trg_notice_not_expired` กันไม่ให้แจ้ง "ล่วงหน้า"
ของก้อนที่หมดอายุไปแล้ว


## ยอดที่ใช้ได้ติดลบไม่ได้

```sql
SELECT greatest(unexpired - reserved, 0)
```

เกิดขึ้นได้จริงเมื่อ bucket หมดอายุระหว่างที่ยังมี reservation ค้างอยู่
(จองไว้ 250 แล้ว bucket ที่เหลือหมดอายุ) · **T5** ทดสอบเคสนี้ตรงๆ


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

| กฎ | บังคับด้วย |
|---|---|
| ฟังก์ชันอ่านไม่เรียก `now()` และเป็น `STABLE` | ตรวจ `pg_get_functiondef` ด้วย T19 |
| query ยอดต้องใช้ index | ตรวจ `EXPLAIN` ด้วย T20 |
| ไม่มีคอลัมน์ยอดคงเหลือสำเร็จรูป | ตรวจ `information_schema` ด้วย T18 |
| แจ้งเตือนซ้ำระดับเดิมไม่ได้ | `uq_notice (bucket_id, threshold_days)` |
| ระดับการแจ้งเตือนนอกนโยบายเข้าไม่ได้ | `CHECK (threshold_days IN (30,7,1))` |
| แจ้งล่วงหน้าของก้อนที่หมดอายุแล้วไม่ได้ | trigger `trg_notice_not_expired` |
| watermark ถอยหลังไม่ได้ | trigger `trg_watermark_monotonic` |
| watermark มีได้แถวเดียว | PK `boolean` + `CHECK (id)` |
| bucket หมดอายุก่อนได้รับไม่ได้ | `CHECK (expires_at > received_at)` |
| ยอดที่ใช้ได้ติดลบไม่ได้ | `greatest(..., 0)` ใน `f_available_points` |


### ตารางที่ pack นี้สร้าง

`merchant` `customer` `point_type` `point_type_chain` `point_balance_bucket` `reservation` `projection_watermark` `indexer_cursor` `expiry_notice`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `GET` | `/v1/point-balances` | ยอด point ของผู้ถือคนหนึ่ง | — |
| `GET` | `/v1/point-balances/expiry-forecast` | ยอดที่จะหมดอายุในแต่ละวัน | — |
| `POST` | `/v1/point-balances/expiry-notices` | บันทึกว่าแจ้งเตือนไปแล้ว | — |

## Acceptance criteria · 20 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | ยอดที่ใช้ได้ = 100+200+300 = 600 (ไม่นับก้อนที่หมดอายุและก้อนศูนย์) | PASS |
| `T2` | ถาม ณ 30 วันก่อน → ได้ 1100 เพราะก้อน 500 ยังไม่หมดอายุ | PASS |
| `T3` | ถามล่วงหน้า 10 วัน → 500 · ล่วงหน้า 30 วัน → 300 | PASS |
| `T4` | จองไว้ 250 → ยอดที่ใช้ได้เหลือ 350 | PASS |
| `T5` | ยอดที่ใช้ได้ไม่ติดลบ · ล่วงหน้า 30 วันได้ 50 | PASS |
| `T6` | ปล่อยจอง 250 → ยอดกลับเป็น 600 | PASS |
| `T7` | พยากรณ์ 30 วันข้างหน้า → 2 วัน รวม 300 (100 + 200) | PASS |
| `T8` | พยากรณ์ 365 วัน → 600 · ไม่นับก้อนหมดอายุ (500) และก้อนศูนย์ | PASS |
| `T9` | หมดอายุสะสม ณ วันนี้ 500 · อีก 30 วัน 800 | PASS |
| `T10` | แจ้งเตือน bucket เดิมที่ระดับ 7 วันซ้ำ → ถูกปฏิเสธ | PASS |
| `T11` | แจ้ง bucket เดิมที่ระดับ 7 และ 1 วันได้ · ได้ 2 ใบ | PASS |
| `T12` | threshold_days ที่ไม่ใช่ 30/7/1 → ถูกปฏิเสธ | PASS |
| `T13` | แจ้งเตือนล่วงหน้าของ bucket ที่หมดอายุแล้ว → ถูกปฏิเสธ | PASS |
| `T14` | เลื่อน watermark ถอยหลัง → ถูกปฏิเสธ | PASS |
| `T15` | เพิ่มแถวที่สองใน projection_watermark → ถูกปฏิเสธ | PASS |
| `T16` | คำนวณระยะที่ projection ตามหลัง indexer ได้ (3 block) | PASS |
| `T17` | เก็บ uint256 สูงสุด (2^256-1) ได้ครบทุกหลัก | PASS |
| `T18` | ไม่มีคอลัมน์ยอดคงเหลือสำเร็จรูปในฐานข้อมูลเลย | PASS |
| `T19` | ฟังก์ชันอ่านไม่เรียก now() ข้างใน และประกาศเป็น STABLE | PASS |
| `T20` | EXPLAIN ยืนยันว่า query ยอดใช้ index ix_bucket_live จริง | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### ยังไม่ได้ทำในชุดนี้

1. **pagination ของรายการ bucket** — ตอนนี้คืนทั้งหมด · ผู้ถือที่มี bucket หลักพัน
จะได้ payload ใหญ่ · ควรทำ keyset pagination บน `(expires_at, id)` ซึ่ง index รองรับอยู่แล้ว
2. **การส่งข้อความจริง** — ชุดนี้มีแค่ query หาคนที่ต้องแจ้ง และตารางกันแจ้งซ้ำ
3. **ยอดรวมข้าม point type** — ตอนนี้ถามได้ทีละ type
4. **การ partition `point_balance_bucket`** — ยังไม่จำเป็นที่ขนาดปัจจุบัน
แต่เป็นทางที่ควรไปก่อน cache ถ้าวันหนึ่งช้า
5. **unit test ฝั่ง TypeScript** — มีแต่ test ระดับ schema


## งานใน backlog ที่เกี่ยวข้อง

| Key | งาน | Epic | Sprint | Est |
|---|---|---|---|---|
| [BE-0508](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0508) | ยืนยัน schema และ acceptance ของ FEAT-06 บน schema รวม | [EP-05](Roadmap) | [7](Sprint-Plan) | 3 |
| [BE-0509](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0509) | GET /v1/point-balances พร้อม as_of และ freshness | [EP-05](Roadmap) | [7](Sprint-Plan) | 5 |
| [BE-0510](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0510) | GET expiry-forecast และ POST expiry-notices | [EP-05](Roadmap) | [7](Sprint-Plan) | 5 |
| [BE-0511](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0511) | ยอดรวมข้าม point type | [EP-05](Roadmap) | [7](Sprint-Plan) | 3 |

## วิธีรันของเดิมเพื่ออ้างอิง

```bash
# 1 · สร้างฐานข้อมูล
createdb feat06
psql -d feat06 -v ON_ERROR_STOP=1 -f db/migration.sql

# 2 · พิสูจน์ว่า schema ให้สิ่งที่ RFD สัญญาไว้จริง
psql -d feat06 -f tests/acceptance.sql
#    ทุกแถวต้อง PASS · รันซ้ำกี่รอบก็ได้ ไม่ทิ้งข้อมูลไว้
#    T20 ใส่ข้อมูล 5000 แถวชั่วคราวเพื่ออ่าน EXPLAIN จริง แล้ว ROLLBACK ทิ้ง

# 3 · entity
export DATABASE_URL="postgresql://localhost/feat06"
npx prisma generate --schema db/schema.prisma
rm -rf typings/                 # ลบ stub ทิ้งหลัง generate

# 4 · type check
npx tsc -p tsconfig.json
```


## อ้างอิง

| เอกสาร | ส่วนที่เกี่ยวข้อง |
|---|---|
| RFD 6 | Projections · กฎ replay · ความหน่วงของ projection |
| RFD 10 | Expirable Points · bucket · ยอดคิดตอน query · Q1 ลำดับ FIFO |
| RFD 14 | Money · base units · string บน wire · `decimals` ที่ชั้นแสดงผล |
| FEAT-04 | `point_type_chain` ให้ค่า `genesisAt` `epochSeconds` |
| FEAT-05 | สร้างและปล่อย `reservation` · ใช้ `f_available_points` ตัวเดียวกัน |
| `data-model-v1` | Group D |



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
