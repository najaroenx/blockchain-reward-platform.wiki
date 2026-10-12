# FEAT-14 · Indexer + Projector

> เงินและระบบ · 13 ตาราง · 36 ข้อรับประกัน · ผ่านทั้งหมด

| ตาราง | index | trigger | ฟังก์ชัน | ข้อรับประกัน | endpoint | Phase |
|---|---|---|---|---|---|---|
| 13 | 24 | 5 | 11 | **36** ผ่านทั้งหมด | 4 | 4 |

### FEAT-14 · Indexer + Projector

อ่าน log จาก chain แล้วแปลงเป็นตารางที่ api อ่านได้

```
pack14/
├── db/
│   ├── migration.sql       13 ตาราง · 24 index · 5 trigger · 11 ฟังก์ชัน
│   └── schema.prisma       ตรวจแล้วตรงกัน 13/13 ตาราง 7/7 enum
├── api/
│   └── openapi.yaml        OpenAPI 3.1 · 4 path · 6 schema (ของฝ่าย ops)
├── src/
│   ├── types.ts            การนับความลึก · หาจุดแยก · ลำดับของ event
│   └── indexer.service.ts  acquire · readNext · handleReorg · replay
├── tests/
│   ├── acceptance.sql      36 ข้อรับประกัน
│   └── last-run.txt         ผลรันจริง
└── diagrams/
    ├── sequence.{mmd,svg}  อ่านบล็อก · apply · จัดการ reorg · replay
    ├── er.{mmd,svg}        ความสัมพันธ์ของ 13 ตาราง
    └── state.{mmd,svg}     วงจรชีวิตของ chain_event หนึ่งแถว
```

pack นี้เป็นฝั่งตรงข้ามของทุก pack ก่อนหน้า — pack อื่นเขียน `operation`
แล้วยิง tx ออกไป · pack นี้อ่านผลที่กลับมาแล้วเขียน projection

**36** ข้อรับประกันที่ผ่าน · **0** ไม่ผ่าน · **13** ตารางที่รันจริง · **24** index · **5** trigger · **11** ฟังก์ชัน


## แผนภาพ

เขียนด้วย Mermaid · GitHub เรนเดอร์ให้เอง แก้ข้อความในนี้ได้ตรงๆ ไม่ต้องวาดใหม่

### เส้นทางของหนึ่งคำขอ

```mermaid
sequenceDiagram
    autonumber
    participant Idx as indexer
    participant Rpc as chain node
    participant Db as postgres
    participant Api as api

    Note over Idx,Api: pack นี้เป็นฝั่งตรงข้ามของทุก pack ก่อนหน้า<br/>pack อื่นยิง tx ออกไป · pack นี้อ่านผลที่กลับมา

    rect rgb(238,244,252)
        Note over Idx,Db: L8 ข้อแรก · instance เดียว · สองชั้น
        Idx->>Db: pg_try_advisory_lock
        Note right of Db: กันสอง process ที่ยังมีชีวิต<br/>หายเองเมื่อ connection ตาย
        Idx->>Db: UPDATE lease_owner · lease_until
        Note right of Db: กัน process ที่ยังไม่ตายแต่หยุดตอบสนอง<br/>ซึ่ง advisory lock ดักไม่ได้<br/>trg_cursor_needs_lease บังคับ
    end

    Idx->>Rpc: eth_blockNumber
    Idx->>Rpc: eth_getBlockByNumber (cursor บวกหนึ่ง)

    alt parent_hash ตรงกับ tip ที่เรามี
        Idx->>Rpc: eth_getLogs ช่วงบล็อกนั้น

        rect rgb(238,248,240)
            Note over Idx,Db: L8 ข้อสอง · transaction เดียว
            Idx->>Db: INSERT raw_block
            Note right of Db: trg_block_links_to_parent<br/>สายโซ่ที่ขาดเก็บไม่ได้เลย
            Idx->>Db: INSERT chain_event (ON CONFLICT DO NOTHING)
            Note right of Db: UNIQUE tx_hash กับ log_index<br/>อ่านช่วงเดิมซ้ำปลอดภัย
            Idx->>Db: UPDATE cursor
            Idx->>Db: COMMIT
            Note right of Db: trg_event_within_cursor ตรวจตอนนี้<br/>มี event เกิน cursor = COMMIT ล้ม
        end

        Idx->>Db: f_apply_pending()
        Note right of Db: เรียงตาม block_number แล้ว log_index<br/>สลับลำดับอาจทำให้ยอดติดลบกลางทาง

        Idx->>Db: f_mark_finalized()
        Note right of Db: บล็อกที่ลึกกว่า N ถือว่าจบ<br/>แล้ว orphan ไม่ได้อีก

    else parent_hash ไม่ตรง · RFD 5
        Note over Idx,Rpc: เทียบ hash ไม่ใช่นับความลึก<br/>สายที่ยาวกว่าอาจเป็นสายอื่น
        loop เดินย้อนหาจุดแยก
            Idx->>Rpc: eth_getBlockByNumber (n)
            Idx->>Db: SELECT block_hash ที่ความสูง n
            Note right of Idx: hash ตรงกัน = เจอจุดแยก
        end

        Idx->>Db: f_handle_reorg(fork_block)

        alt ลึกไม่เกิน N และไม่กิน event ที่ final
            Note right of Db: ROLLED_BACK
            Db->>Db: orphan chain_event และ raw_block ตั้งแต่ fork
            Db->>Db: ถอย cursor ไป fork ลบหนึ่ง
            Db->>Db: f_replay_projections()
            Note right of Db: ไม่ย้อนทีละ event · orphan แล้ว replay ใหม่<br/>CouponRedeemed ลบแถว ย้อนตรงๆ ไม่ได้<br/>ช้ากว่า แต่ถูกเสมอ และไม่มีโค้ดเส้นที่สอง
        else ลึกเกิน N หรือกิน event ที่ final
            Note right of Db: MANUAL_REVIEW<br/>ไม่แตะอะไรเลย ไม่ orphan ไม่ถอย cursor<br/>trg_final_not_orphanable กันไว้อีกชั้น
        end
    end

    Note over Idx,Api: ---- RFD 6 §3.2 · สั่งสร้าง projection ใหม่ ----

    Api->>Db: f_replay_projections()
    Db->>Db: DELETE coupon_holding · point_balance
    Db->>Db: UPDATE coupon_code SET state ISSUED
    Note right of Db: state ก็เป็น projection · พลาดได้ง่าย<br/>เพราะตารางนี้ไม่ได้ชื่อว่าเป็น projection
    Db->>Db: UPDATE chain_event SET applied_at NULL
    Db->>Db: f_apply_pending ทั้งหมด
    Note right of Db: ไม่แตะ Group E · reorg_log คงอยู่<br/>ลบแล้ว replay ไม่ได้เพราะ chain ไม่เคยบอก

    Api-->>Api: เทียบกับ snapshot · ต้องเหมือนเดิมเป๊ะทุกคอลัมน์
```

### ตารางที่ flow นี้แตะ

```mermaid
erDiagram
    merchant ||--o{ point_type : "ออก"
    merchant ||--o{ coupon_type : "ออก"
    coupon_type ||--o{ coupon_code : "มีใบ"

    raw_block ||--o{ chain_event : "log ในบล็อกนี้"
    operation ||--o{ chain_event : "งานที่ตรงกัน"

    coupon_code ||--o| coupon_holding : "ใครถืออยู่"
    point_type ||--o{ point_balance : "ยอดของใคร"

    merchant {
        text id PK
        merchant_status status
    }

    customer {
        text id PK
    }

    point_type {
        text id PK
        text merchant_id FK
    }

    coupon_type {
        text id PK
        text merchant_id FK
    }

    coupon_code {
        text id PK
        bytea code_ref "UNIQUE · chain รู้จักด้วยค่านี้"
        coupon_code_state state "เป็น projection ด้วย · ต้อง replay ได้"
    }

    finality_config {
        text id PK
        integer depth_blocks "ค่า N · คำถามที่ RFD 1 ค้างไว้"
        timestamptz effective_from "UNIQUE · f_finality_depth ตอบตามเวลา"
    }

    indexer_cursor {
        text id PK "CHECK เท่ากับ main · แถวเดียวเท่านั้น"
        bigint last_block "ขยับได้เฉพาะคนถือ lease"
        bytea last_block_hash "ใช้เทียบ parent ของบล็อกถัดไป"
        text lease_owner "กัน process ที่แฮงค์"
        timestamptz lease_until
    }

    raw_block {
        bytea block_hash PK "ตัวตนของบล็อกคือ hash ไม่ใช่ความสูง"
        bigint block_number "UNIQUE เฉพาะที่ยังไม่ orphan"
        bytea parent_hash "ต้องตรงกับบล็อกก่อนหน้า ไม่งั้นคือ reorg"
        timestamptz timestamp "ที่มาของ as_of_time ใน projection"
        timestamptz orphaned_at "สายที่แพ้ยังเก็บไว้ ไม่ลบทิ้ง"
    }

    chain_event {
        text id PK
        bigint block_number "ห้ามเกิน cursor ตอน COMMIT"
        bytea block_hash FK
        bytea tx_hash "UNIQUE กับ log_index"
        integer log_index
        bytea data "ของจริงจาก chain"
        jsonb args "แคชของการถอดรหัส · สร้างใหม่ได้"
        chain_event_name event_name "รู้จักชนิดต้องมี args"
        timestamptz applied_at "orphan แล้วต้องเป็น NULL"
        timestamptz orphaned_at
        timestamptz finalized_at "ตั้งแล้ว orphan ไม่ได้อีก"
    }

    coupon_holding {
        text coupon_code_id PK
        holder_kind holder_kind
        text holder_id
        bigint as_of_block
        timestamptz as_of_time "มาจาก block_timestamp ห้ามจาก now()"
    }

    point_balance {
        text point_type_id PK
        holder_kind holder_kind PK
        text holder_id PK
        numeric amount "78 0 · ติดลบไม่ได้"
        bigint as_of_block
    }

    reorg_log {
        text id PK
        bigint fork_block
        bigint old_tip
        integer depth "ต้องเท่ากับ old_tip ลบ fork บวกหนึ่ง"
        integer finality_depth "N ตอนที่เกิด"
        reorg_outcome outcome "ต้องตรงกับความลึกจริง เลือกเองไม่ได้"
        text note
    }

    operation {
        text id PK
        operation_kind kind
        operation_status status
    }
```

### วงจรชีวิตของสิ่งที่ feature นี้ดูแล

```mermaid
stateDiagram-v2
    direction TB

    [*] --> อ่านมาแล้ว : INSERT chain_event พร้อมขยับ cursor

    note right of อ่านมาแล้ว
        applied_at NULL
        อยู่ในคิวของ projector
        เรียงตาม block_number แล้ว log_index
    end note

    อ่านมาแล้ว --> apply_แล้ว : f_apply_event สำเร็จ
    อ่านมาแล้ว --> หลุดจากสาย : reorg ก่อนที่จะ apply

    apply_แล้ว --> final : ลึกกว่า N บล็อกจาก tip
    apply_แล้ว --> หลุดจากสาย : reorg · ล้าง applied_at ก่อน orphan

    note right of apply_แล้ว
        projection เปลี่ยนแล้ว
        แต่ยังย้อนได้ด้วยการ orphan แล้ว replay
    end note

    note left of final
        orphan ไม่ได้อีก
        trg_final_not_orphanable ปฏิเสธ
        reorg ที่กินช่วงนี้ไป MANUAL_REVIEW
        ถ้า event ที่บอกว่าจบแล้วยังหลุดได้
        ค่า N ก็ไม่มีความหมาย
    end note

    note left of หลุดจากสาย
        orphaned_at มีค่า
        applied_at ต้องเป็น NULL
        ck_orphan_not_applied บังคับ
        ไม่ลบแถว · เก็บไว้เป็นประวัติ
    end note

    final --> [*]
    หลุดจากสาย --> [*]
```

## สามข้อที่ pack นี้ต้องทำให้เป็นจริง

| ข้อ | กลไก | ทดสอบ |
|---|---|---|
| `L8` indexer เดียว | แถวเดียว + lease + advisory lock | T2–T6 |
| `L8` cursor ขยับพร้อม event | `trg_event_within_cursor` ตรวจตอน `COMMIT` | T11–T12 |
| `RFD 5` reorg ด้วย hash | `trg_block_links_to_parent` | T7–T10 |
| `RFD 6 §3.2` replay ได้ | `f_replay_projections()` | **T20–T23** |


## RFD 6 §3.2 · พิสูจน์แล้ว ไม่ใช่อ้าง

ทุก pack ก่อนหน้าอ้างกฎนี้ — *ลบ projection ทิ้ง แล้ว replay `chain_event`
ใหม่ ต้องได้ค่าเดิมเป๊ะ* — แต่ไม่มีใครพิสูจน์

T20 ถึง T23 ทำจริง

```sql
CREATE TEMP TABLE snap_holding AS SELECT * FROM coupon_holding;
SELECT f_replay_projections();        -- ลบ · ล้าง applied_at · apply ใหม่
-- แล้วเทียบด้วย EXCEPT ทั้งสองทิศทาง · ต้องได้ 0 แถว
```

เทียบ **ทุกคอลัมน์ทุกแถว** ด้วย `EXCEPT` สองทิศทาง ไม่ใช่เทียบจำนวนแถว

##### และพิสูจน์ว่าการทดสอบนั้นจับได้จริง

การทดสอบที่ผ่านเสมอไม่มีค่า จึงทดลองทำให้ผิดจริงแล้วดูว่ามันจับได้ไหม
แก้ `f_apply_event` จุดเดียว — `e.block_timestamp` → `clock_timestamp()`
ซึ่งคือการเอาเวลาที่ apply มาใส่ใน projection แทนเวลาของบล็อก

```
T20  RFD 6 · ลบแล้ว replay · coupon_holding เหมือนเดิมเป๊ะ       FAIL
T21  RFD 6 · ลบแล้ว replay · point_balance เหมือนเดิมเป๊ะ        PASS
T22  RFD 6 · state ของ coupon_code เหมือนเดิมเป๊ะ               PASS
T23  as_of_time มาจาก block ไม่ใช่เวลาที่ apply                   FAIL
T25  หลัง reorg · projection กลับไปเหมือน snapshot               FAIL
```

สามข้อ FAIL · และ T21 T22 ยัง PASS เพราะทดสอบ projection ที่ไม่ได้ถูกแก้
นั่นคือพฤติกรรมที่ถูก — การทดสอบเจาะจง ไม่ใช่เหวี่ยง

**กฎที่ตามมาและสำคัญกว่าที่เห็น** — ตาราง projection ห้ามมีคอลัมน์ที่ค่า
มาจากเวลาที่ apply · `now()` ในตารางพวกนี้ทำให้ replay ได้ค่าต่างทันที

##### `state` ของ `coupon_code` ก็เป็น projection

ข้อนี้พลาดได้ง่ายที่สุด เพราะตารางนี้ไม่ได้ชื่อว่าเป็น projection
และอยู่ในกลุ่มที่ดูเหมือนข้อมูลตัวตน แต่ `CouponRedeemed` เขียนทับมัน
`f_replay_projections()` จึงต้องย้อนค่านี้กลับไป `ISSUED` ก่อน apply ใหม่ (T22)

บทเรียน — "เป็น projection หรือไม่" ตัดสินจาก *มีใครเขียนจาก chain ไหม*
ไม่ใช่จากชื่อตารางหรือกลุ่มที่มันอยู่


## L8 · indexer เดียว · สองชั้นและทั้งสองจำเป็น

| ชั้น | กันอะไร | ไม่กันอะไร |
|---|---|---|
| `pg_try_advisory_lock` | สอง process ที่ยังมีชีวิตพร้อมกัน | process ที่แฮงค์ · connection ยังอยู่ lock จึงยังถือ |
| `lease_until` | process ที่หยุดตอบสนอง | สอง process ที่เร็วพอๆ กันแย่งกันขยับ |

ชั้นเดียวไม่พอทั้งสองทาง · `trg_cursor_needs_lease` บังคับสามข้อ

- ไม่มี lease ขยับไม่ได้ (T2)
- lease หมดอายุขยับไม่ได้ (T3)
- เปลี่ยนเจ้าของ lease พร้อมกับขยับในสเตตเมนต์เดียวไม่ได้ (T4)

ข้อที่สามกันช่องที่แคบแต่มีจริง — ถ้าทำสองเรื่องในสเตตเมนต์เดียวได้
process ที่เพิ่งแย่ง lease มาจะขยับ cursor ได้ทันทีโดยยังไม่รู้ว่า
cursor อยู่ไหน ต้องแยกเป็นสองสเตตเมนต์ เพื่อให้อ่านสถานะก่อนเขียน


## L8 ข้อสอง · เขียนเป็นกฎที่ตรวจได้

"cursor ขยับใน transaction เดียวกับการ insert `chain_event`"
เป็นประโยคที่ตรวจตรงๆ ไม่ได้ · จึงแปลงเป็นข้อที่ตรวจได้

> ไม่มี `chain_event` ที่ `block_number` เกิน `cursor.last_block`

ถ้ามี แปลว่ามีใคร insert event แล้วไม่ขยับ cursor ใน transaction เดียวกัน
ตรวจตอน `COMMIT` เพราะลำดับการเขียนไม่แน่ — บางที่ขยับ cursor ก่อน
บางที่ insert event ก่อน ทั้งสองแบบถูก ขอแค่ตอน `COMMIT` มันสอดคล้อง


## RFD 5 · reorg ตรวจด้วย hash ไม่ใช่นับความลึก

`trg_block_links_to_parent` ทำให้ **สายโซ่ที่ขาดเก็บลงฐานข้อมูลไม่ได้เลย**
ไม่ใช่เก็บได้แล้วค่อยมีใครมาตรวจทีหลัง (T7)

```
ERROR:  บล็อก 21 ชี้ไป parent 4a7f… แต่บล็อก 20 ที่มีอยู่คือ 9c2e…
HINT:  นี่คือ reorg · ต้อง orphan บล็อกเก่าก่อน แล้วค่อยเขียนบล็อกใหม่
```

##### สองเรื่องที่สับสนกันง่าย

| คำถาม | วิธีตอบ | ทำไม |
|---|---|---|
| มี reorg ไหม | เทียบ `block_hash` | ความลึกบอกอะไรไม่ได้ · สายที่ยาวกว่าอาจเป็นสายอื่น |
| จบแล้วหรือยัง | นับความลึก | คำถามคือ "ยากแค่ไหนที่จะย้อน" |

การนับความลึกใช้ตัดสิน final ได้ แต่ใช้ตรวจ reorg ไม่ได้
และ `_FACTS.md` เขียนไว้แล้วว่า "เทียบซ้ำ ไม่ใช่นับความลึก" — หมายถึงข้อแรก


## ค่า N · คำถามที่ RFD 1 §10 ค้างไว้

pack นี้ **ไม่ได้ตอบว่า 12 ถูกหรือผิด** · ตอบแค่สองข้อ

1. ค่านี้อยู่ที่เดียว — ตาราง `finality_config` ไม่ใช่ค่าคงที่กระจายในโค้ด
2. เปลี่ยนค่าวันนี้ไม่ทำลายอดีต — `f_finality_depth(ts)` ตอบตามเวลาที่ถาม (T32)

และทำให้ค่านั้น**มีความหมาย** — `trg_final_not_orphanable` ปฏิเสธการ orphan
event ที่ `finalized_at` ถูกตั้งแล้ว (T27)

```
ERROR:  event ce_t1 ถือว่า final ไปแล้วตั้งแต่ … · orphan ไม่ได้
HINT:  reorg ที่ลึกกว่า N ต้องไป MANUAL_REVIEW ไม่ใช่ย้อนเงียบๆ
```

ถ้า event ที่บอกลูกค้าว่าเสร็จแล้วยังหลุดได้ ค่า N ก็ไม่มีความหมายเลย


## จัดการ reorg โดยไม่ย้อนทีละ event

`f_handle_reorg` ไม่พยายามย้อน event แบบทำตรงข้าม เพราะบาง event
ย้อนตรงๆ ไม่ได้ — `CouponRedeemed` ลบแถวใน `coupon_holding`
จะรู้ได้อย่างไรว่าเดิมใครถือ

จึง **orphan แล้ว replay ทั้งหมดใหม่** · ช้ากว่า แต่ถูกเสมอ
และใช้ตรรกะเดียวกับ apply ปกติ ซึ่งแปลว่า**ไม่มีโค้ดเส้นที่สองที่ต้องดูแล
ให้ตรงกับเส้นแรก** — โค้ดย้อนกลับที่ไม่ค่อยได้รันคือโค้ดที่พังเงียบๆ

ผลลัพธ์เลือกเองไม่ได้ · `trg_reorg_outcome_matches_depth` ปฏิเสธทั้งสองทิศทาง
แบบเดียวกับการตีกลับใน FEAT-12 (T30)


## ตรรกะอยู่ในฐานข้อมูล ไม่ใช่ใน TypeScript

`src/` ของ pack นี้บางกว่าทุก pack ก่อนหน้า และนั่นถูกแล้ว

`f_apply_event` อยู่ในฐานข้อมูลเพราะ **การ replay ต้องใช้ตรรกะเดียวกับ
การ apply ครั้งแรกเป๊ะ** · ถ้าตรรกะอยู่ในโค้ด การ replay จะต้องรันโค้ด
รุ่นเดียวกับที่ apply ครั้งแรก ซึ่งเป็นไปไม่ได้เมื่อ deploy ใหม่

อยู่ในฐานข้อมูลก็ยังเป็นปัญหาเดียวกันในทางทฤษฎี — ฟังก์ชันเปลี่ยนได้
แต่เล็กกว่ามากในทางปฏิบัติ และทำให้ T20–T23 ทดสอบสิ่งที่ production ทำจริง
ไม่ใช่ทดสอบโค้ดคนละชุดกับที่รันอยู่

`openapi.yaml` ของ pack นี้บอกไว้ชัดว่า `replay` จะให้ **ค่าตามตรรกะวันนี้**
ไม่ใช่ค่าเดิม ถ้าฟังก์ชันเปลี่ยนไปแล้ว · ซึ่งมักเป็นสิ่งที่ต้องการ แต่ไม่ใช่ทุกครั้ง


## บั๊กที่การทดสอบจับได้ · และเป็นบั๊กเชิงแบบจำลอง

T26 FAIL รอบแรกด้วย `duplicate key value violates "raw_block_pkey"`

ผมตั้ง `block_number` เป็น primary key ของ `raw_block` และเพิ่ม
partial unique index `uq_block_live` ไว้ด้วย โดยคิดว่าจะได้
"หนึ่งความสูงมีบล็อกบนสายหลักได้ใบเดียว แต่ที่ orphan แล้วมีได้หลายใบ"

สองข้อนั้นขัดกันเอง · primary key บน `block_number` ทำให้ความสูงเดียวกัน
มีได้ใบเดียวเสมอ ไม่ว่าจะ orphan หรือไม่ — ซึ่งทำให้ **reorg เก็บประวัติไม่ได้เลย**
ต้องลบบล็อกเก่าทิ้งก่อนเขียนใบใหม่ และเมื่อลบทิ้งก็สืบย้อนไม่ได้ว่าเคยเชื่ออะไร

> **ตัวตนของบล็อกคือ hash ของมัน · ความสูงไม่ใช่ตัวตน**

เปลี่ยน primary key เป็น `block_hash` · ความสูงเหลือเป็น index ธรรมดา
บวก `uq_block_live` ที่ทำงานได้จริงแล้ว (T26 ตรวจว่าความสูง 45 มีสองใบ)

ข้อนี้ไม่ใช่บั๊กการพิมพ์ผิด · เป็นการเข้าใจโมเดลผิด และการทดสอบที่
สร้างสถานการณ์ reorg จริงเป็นสิ่งเดียวที่จับได้


## อีกเรื่องที่พลาดและใช้เวลาไล่นาน

T27 T28 T29 FAIL พร้อมกัน และสาเหตุไม่ได้อยู่ในสามข้อนั้นเลย

ฉากของผมอ่านบล็อกถึง 30 แล้ววาง event ไว้ที่บล็อก 22–25
`N` คือ 12 · tip 30 → final ถึงบล็อก 18 เท่านั้น
**ไม่มี event ไหนในฉากที่ final เลย** T27 ("orphan event ที่ final ไม่ได้")
จึง orphan สำเร็จและ FAIL · แล้วมันทิ้งสถานะที่ผิดไว้ให้ T28 T29 ต่อ

แก้โดยอ่านบล็อกถึง 45 ให้ event ชุดแรกกลายเป็น final จริง

บทเรียน — การทดสอบที่ "ผ่านโดยไม่ได้ทดสอบอะไร" กับการทดสอบที่ FAIL
ดูไม่ต่างกันจากภายนอก · T27 ถ้าเขียนกลับด้าน (คาดว่า orphan สำเร็จ)
มันจะ PASS ทุกครั้งและไม่มีใครรู้ว่ากฎนั้นไม่เคยถูกทดสอบ
ตอนนี้ T27 เช็ค `finalized_at IS NULL` ก่อน แล้ว FAIL ทันทีถ้าฉากไม่ถูก


## กฎที่ฝังอยู่ในฐานข้อมูลแล้ว

ดูในหัวข้อด้านบน · กฎของ pack นี้อธิบายไว้ในส่วนการตัดสินใจ

### ตารางที่ pack นี้สร้าง

`merchant` `customer` `point_type` `coupon_type` `coupon_code` `operation` `finality_config` `indexer_cursor` `raw_block` `chain_event` `coupon_holding` `point_balance` `reorg_log`

## API

| Method | Path | Summary | Idempotency-Key |
|---|---|---|---|
| `GET` | `/internal/indexer/status` | cursor อยู่ไหน ตามหลัง chain เท่าไร | — |
| `GET` | `/internal/indexer/pending` | event ที่อ่านมาแล้วแต่ยังไม่ apply | — |
| `GET` | `/internal/reorgs` | reorg ที่เคยเกิด | — |
| `POST` | `/internal/projections/replay` | ลบ projection แล้วสร้างใหม่จาก chain_event | ต้องมี |

## Acceptance criteria · 36 ข้อ

| # | ข้อรับประกัน | ผล |
|---|---|---|
| `T1` | cursor แถวที่สอง → ถูกปฏิเสธ | PASS |
| `T2` | L8 · ขยับ cursor โดยไม่มี lease → ถูกปฏิเสธ | PASS |
| `T3` | lease หมดอายุแล้วขยับ cursor → ถูกปฏิเสธ | PASS |
| `T4` | เปลี่ยนเจ้าของ lease พร้อมขยับ cursor → ถูกปฏิเสธ | PASS |
| `T5` | ถือ lease อยู่ · ขยับ cursor ได้ | PASS |
| `T6` | cursor ถอยหลังนอกเหตุ reorg → ถูกปฏิเสธ | PASS |
| `T7` | RFD 5 · parent_hash ไม่ตรง → ถูกปฏิเสธ | PASS |
| `T8` | บล็อกที่ไม่มีตัวก่อนหน้า · รับได้ ไม่มีอะไรให้เทียบ | PASS |
| `T9` | block_hash ซ้ำ → ชน primary key | PASS |
| `T10` | บล็อกที่เป็น parent ของตัวเอง → ถูกปฏิเสธ | PASS |
| `T11` | L8 · event ที่บล็อกเกิน cursor → ไม่ผ่าน | PASS |
| `T12` | L8 · event พร้อมขยับ cursor ใน tx เดียว → ผ่าน | PASS |
| `T13` | อ่าน log ช่วงเดิมซ้ำ → ไม่เกิดแถวซ้ำ | PASS |
| `T14` | event ที่รู้จักชนิดแต่ไม่มี args → ถูกปฏิเสธ | PASS |
| `T15` | event ที่อ้าง block ที่ไม่มีอยู่ → ถูกปฏิเสธ | PASS |
| `T16` | apply ครบ · คูปองย้ายถูก · point 700 กับ 300 · ใบที่ใช้แล้วหายจาก holding | PASS |
| `T17` | apply ซ้ำไม่นับสอง · ยอดยังเป็น 700 | PASS |
| `T18` | event ชนิดที่ไม่รู้จัก · apply แล้วแต่ไม่แตะ projection | PASS |
| `T19` | event ที่อ้าง code_ref ที่ไม่มี → ถูกปฏิเสธตอน apply | PASS |
| `T20` | RFD 6 · ลบแล้ว replay · coupon_holding เหมือนเดิมเป๊ะ | PASS |
| `T21` | RFD 6 · ลบแล้ว replay · point_balance เหมือนเดิมเป๊ะ | PASS |
| `T22` | RFD 6 · state ของ coupon_code เหมือนเดิมเป๊ะ | PASS |
| `T23` | as_of_time มาจาก block ไม่ใช่เวลาที่ apply · จำนวน event เท่าเดิม | PASS |
| `T24` | reorg ลึก 1 → ROLLED_BACK · cursor ถอยไป 44 · event หลุด · projection ย้อน | PASS |
| `T25` | หลัง reorg · projection กลับไปเหมือน snapshot ก่อนบล็อกที่หลุด | PASS |
| `T26` | สายใหม่เขียนได้ · ความสูง 45 มีสองใบ · tip ชี้ใบใหม่ | PASS |
| `T27` | event ที่ final แล้ว orphan ไม่ได้ | PASS |
| `T28` | final เฉพาะบล็อกที่ลึกกว่า N · tip 45 · N 12 → ถึง 33 | PASS |
| `T29` | reorg ที่กิน event final → MANUAL_REVIEW · ไม่แตะอะไรเลย | PASS |
| `T30` | reorg ลึกเกิน N แต่อ้าง ROLLED_BACK → ถูกปฏิเสธ | PASS |
| `T31` | depth ไม่ตรงกับช่วงบล็อก → ถูกปฏิเสธ | PASS |
| `T32` | N อิงเวลา · วันนี้ 12 · อนาคต 6 | PASS |
| `T33` | event ที่ orphan แล้ว ทำเครื่องหมาย applied ไม่ได้ | PASS |
| `T34` | จ่าย point จากบัญชีที่ไม่มียอด → ถูกปฏิเสธ | PASS |
| `T35` | จ่าย point เกินยอดที่มี → ยอดติดลบ ถูกปฏิเสธ | PASS |
| `T36` | ปิดท้าย · ไม่มี event เกิน cursor · สายโซ่บล็อกไม่ขาด | PASS |

## ยังไม่ได้ทำหรือยังไม่ได้ตัดสิน

### สิ่งที่ยังไม่ได้ตัดสิน

- **ค่า `N` = 12 ยังไม่ผ่านการยืนยันกับทีม chain** · pack นี้ทำให้ค่านี้
อยู่ที่เดียวและเปลี่ยนได้โดยไม่ทำลายอดีต แต่ไม่ได้บอกว่าควรเป็นเท่าไร
- **`MANUAL_REVIEW` แล้วอย่างไรต่อ** · ตอนนี้บันทึกใน `reorg_log` แล้วหยุด
indexer จะค้างอยู่ที่เดิมเพราะเขียนบล็อกใหม่ไม่ได้ (สายโซ่ไม่ต่อ)
ซึ่งถูกแล้วในแง่ความปลอดภัย แต่ยังไม่มีเครื่องมือให้คนแก้
- **`f_replay_projections` ล็อกอะไรหรือเปล่า** · ตอนนี้ไม่ล็อก
ถ้ารันพร้อมกับ projector ปกติจะชนกัน · ควรใช้ advisory lock ตัวเดียวกับ indexer
แต่ยังไม่ได้ทำ เพราะต้องตอบก่อนว่า replay ควรหยุด indexer หรือรอให้ว่าง
- **`decodeLog` ยังเป็นโครง** · ของจริงต้องเทียบ `topic0` กับ `keccak256`
ของ signature ใน ABI · pack นี้ทดสอบ schema ไม่ได้ทดสอบการถอดรหัส
และ `args` ที่ใช้ในเทสต์ถูกใส่มือ ไม่ได้ถอดจาก `data` จริง
- **เพดานของการเดินย้อนหาจุดแยก** ตอนนี้ 200 บล็อก · เกินกว่านั้นโยน error
ซึ่งถูกกว่าการเดินไปเรื่อยๆ แต่ยังไม่ได้ตอบว่า 200 มาจากไหน


## วิธีรันของเดิมเพื่ออ้างอิง

```bash
createdb feat14
psql -d feat14 -f db/migration.sql
psql -d feat14 -f tests/acceptance.sql     # ต้องได้ ผ่าน 36 · ไม่ผ่าน 0

npm i -D prisma typescript @types/node
export DATABASE_URL=postgres://localhost/feat14
npx prisma db pull
npx prisma generate
rm -rf typings/
npx tsc --noEmit
```

ก่อนเริ่มอ่าน chain ต้องมีสองแถวนี้

```sql
INSERT INTO finality_config (id, depth_blocks, effective_from)
VALUES ('fin_v1', 12, now());
INSERT INTO indexer_cursor (id, last_block) VALUES ('main', 0);
```

ไม่มี `indexer_cursor` แล้ว `trg_event_within_cursor` จะปฏิเสธทุกการ insert
พร้อมข้อความว่าต้องสร้างก่อน — โดยตั้งใจ · เริ่มอ่านโดยไม่มีที่จดว่าอ่านถึงไหน
คือการเริ่มในสภาพที่กู้ไม่ได้



---
[หน้าหลัก](Home) · [สถาปัตยกรรม](Architecture) · [แผนงาน](Roadmap) · [API ทั้งหมด](API-Reference)
