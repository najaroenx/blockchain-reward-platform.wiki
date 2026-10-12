# สถาปัตยกรรมและข้อที่ล็อกไว้

## สามกระบวนการที่แยกกันตั้งแต่วันแรก

| Process | หน้าที่ | เขียนอะไร | อ่านอะไร |
|---|---|---|---|
| `api` | รับคำขอ ตรวจสิทธิ์ ตรวจกฎ แล้วบันทึกลงฐานข้อมูล | `operation` `operation_step` `outbox` `idempotency_key` | projection ที่ projector เขียนไว้ |
| `worker` | หยิบงานจาก `outbox` เซ็นที่ KMS แล้ว broadcast | `raw_tx` `tx_hash` `operation_event` | `outbox` `signer` |
| `indexer` + `projector` | อ่าน log จาก chain แล้วแปลงเป็นสถานะ | `chain_event` `indexer_cursor` และ projection ทุกตัว | chain |

`api` ไม่เคยแตะ chain และ `worker` ไม่เคยรับ request จากภายนอก · ข้อนี้คือ `L2` และเป็นเหตุผลที่ระบบนี้ทดสอบได้

## ภาพรวมการไหลของงาน

```mermaid
flowchart LR
    C["client"]
    subgraph api["api · รับงาน"]
      A1["ตรวจ Idempotency-Key<br/>สเตตเมนต์แรก · R1"]
      A2["ตรวจกฎด้วย trigger<br/>ไม่ใช่ guard ในโค้ด"]
      A3["เขียน operation<br/>operation_step · outbox"]
    end
    subgraph db["PostgreSQL · แหล่งความจริง"]
      DB[("49 ตาราง<br/>60 trigger · 81 ฟังก์ชัน")]
    end
    subgraph worker["worker · ทำงานบน chain"]
      W1["หยิบจาก outbox<br/>SKIP LOCKED + lease"]
      W2["ขอ nonce<br/>uq_signer_nonce"]
      W3["เซ็นที่ KMS<br/>ไม่เคยถือ key · L6"]
      W4["เขียน raw_tx แล้ว COMMIT<br/>ck_rawtx_before_broadcast · R2"]
      W5["broadcast"]
    end
    N(["EVM chain"])
    subgraph idx["indexer + projector · อ่านผลกลับ"]
      I1["อ่าน log ตามช่วงบล็อก"]
      I2["เขียน chain_event<br/>ขยับ cursor ใน tx เดียว · L8"]
      I3["projector เขียน projection<br/>CONFIRMED แล้ว FINALIZED"]
    end
    C -->|"POST /v1/..."| A1 --> A2 --> A3 --> DB
    A3 -.->|"201 หรือ 202 + operationId"| C
    DB --> W1 --> W2 --> W3 --> W4 --> W5 --> N
    N --> I1 --> I2 --> I3 --> DB
    DB -.->|"GET /v1/operations/{id}"| C
```

## ข้อที่ล็อกแล้ว ไม่เปิดถกใหม่ระหว่างทาง

### `L2` · Separation of Concerns

api · worker · indexer/projector เป็นคนละ process ตั้งแต่วันแรก ไม่ใช่แยกทีหลัง · api รับงานแล้วจบที่ฐานข้อมูล · worker เซ็นและยิง tx · indexer อ่านผลกลับ

### `R1 R2 · D1` · Off-chain to On-chain Flow

Transactional Outbox · idempotency key เป็นสเตตเมนต์แรกของ transaction ห้าม try/catch ครอบ เพราะสเตตเมนต์ที่ error ทำให้ transaction aborted (25P02) · raw_tx ต้อง commit ก่อน broadcast ไม่งั้นยิง tx ออกไปโดยไม่รู้ว่ายิงอะไร

### `L6 · F10 F13` · Key Management Policy

ตาราง wallet ไม่มีคอลัมน์ private key และไม่มีวันมี · เก็บแค่ kms_key_ref · event trigger ชั้น DDL ปฏิเสธการเพิ่มคอลัมน์ที่ชื่อเข้าข่ายทุกตารางในฐานข้อมูล

### `L3` · Asset Precision

numeric(78,0) base units ทั้งระบบ ส่งบน wire เป็น string · ไม่มีการใช้ float หรือ number ที่ไหนในเส้นทางของยอด

### `L1 · L5` · Fresh Contracts, Own Signer

deploy contract ใหม่ทั้งหมด ไม่ reuse ของเดิม · ระบบใหม่ใช้ signer address ของตัวเอง ไม่งั้น nonce ชนกับระบบเดิม

### `L4` · No Data Migration

ไม่ย้ายข้อมูลจากระบบเดิมเลย ลูกค้าเริ่มจากศูนย์ · repo เดิมเป็นของอ้างอิงเท่านั้น ไม่มี pack ไหนต้องรองรับข้อมูลเก่า

### `L7` · Deterministic Fingerprint

idempotency fingerprint ห้ามใช้ salt secret หรือ HMAC · ต้องคำนวณซ้ำได้โดยไม่ต้องรู้ความลับ · ต่างจากการเก็บ OTP ที่ต้องใช้ pepper เพราะเป็นงานตรงข้ามกัน

### `L8` · Single Indexer, Atomic Cursor

indexer รัน instance เดียว บังคับด้วย lease กับ advisory lock · cursor ขยับใน transaction เดียวกับ chain_event ตรวจตอน COMMIT ด้วย trg_event_within_cursor

## สถานะของ operation

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PENDING : api รับงานและ COMMIT
    PENDING --> SUBMITTED : worker broadcast สำเร็จ
    SUBMITTED --> CONFIRMED : indexer เห็น event
    CONFIRMED --> FINALIZED : ผ่าน N บล็อก
    CONFIRMED --> ORPHANED : reorg · สายโซ่เปลี่ยน
    ORPHANED --> SUBMITTED : ยิงใหม่บนสายโซ่ใหม่
    SUBMITTED --> CHAIN_REVERTED : tx revert บน chain
    PENDING --> MANUAL_REVIEW : ขัดกันจนตัดสินเองไม่ได้
    CONFIRMED --> MANUAL_REVIEW : reorg ลึกเกินเพดาน
    MANUAL_REVIEW --> SUBMITTED : คนปลดล็อก
    FINALIZED --> [*]
    CHAIN_REVERTED --> [*]
    note right of ORPHANED
        status ไม่เดินหน้าทางเดียว
        client ต้องเทียบด้วย eventSeq
        ซึ่งเพิ่มขึ้นเสมอและไม่ขาดช่วง
    end note
```

สิบสถานะนี้ใช้ร่วมกันทุก feature · ตารางเส้นทางสถานะทั้ง 42 คู่ถูกตรวจไว้แล้วใน FEAT-13

## เส้นทางของหนึ่งคำขอ แบบละเอียด

```
client
  │  POST /v1/...  พร้อม Idempotency-Key
  ▼
api ─ สเตตเมนต์แรก เขียน idempotency_key  (ห้าม try/catch · R1)
  ├─ ตรวจกฎด้วย trigger ในฐานข้อมูล ไม่ใช่ guard ในโค้ด
  ├─ เขียน operation + operation_step + outbox
  └─ COMMIT แล้วคืน 201 หรือ 202 พร้อม operationId
       │
       ▼
worker ─ หยิบจาก outbox ด้วย lease
  ├─ ขอ nonce จาก signer แบบล็อกแถว (uq_signer_nonce)
  ├─ เซ็นที่ KMS · ระบบไม่เคยถือ private key (L6)
  ├─ เขียน raw_tx แล้ว COMMIT  (ck_rawtx_before_broadcast · R2)
  └─ broadcast แล้วบันทึก tx_hash
       │
       ▼
indexer ─ อ่าน log ตามช่วงบล็อก
  ├─ เขียน chain_event และขยับ cursor ใน transaction เดียว (L8)
  └─ projector แปลงเป็นสถานะ · operation ไป CONFIRMED แล้ว FINALIZED
```

ดูต่อที่ [กลไกที่ใช้ซ้ำข้าม pack](Shared-Mechanisms) และ [ข้อเท็จจริงจากระบบเดิม](Legacy-Facts)
