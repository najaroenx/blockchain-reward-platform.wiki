# แผนงาน · 11 epic

เริ่มเขียนโค้ดใหม่ทั้งหมด dev pack ใช้เป็นข้อกำหนด · 128 task · 553 point · 8 sprint · ทีม backend 7–8 คน

| Epic | ชื่อ | Task | Point | Sprint | ขึ้นกับ |
|---|---|---|---|---|---|
| `EP-00` | Project Foundation | 6 | 25 | 1–4 | — |
| `EP-01` | Core Transaction Spine | 7 | 37 | 3–6 | EP-00 |
| `EP-02` | Chain Layer · contract, indexer, projector | 17 | 84 | 1–7 | EP-01 |
| `EP-03` | Identity & Merchant Onboarding | 13 | 49 | 4–8 | EP-01 |
| `EP-04` | Customer Register & OTP | 11 | 36 | 1–8 | EP-03 |
| `EP-05` | Points · type, transfer, balance | 22 | 88 | 2–8 | EP-02, EP-03 |
| `EP-06` | Coupons · type, issue, redeem | 10 | 47 | 4–8 | EP-05 |
| `EP-07` | Marketplace · list, delist, buy | 20 | 81 | 1–8 | EP-06, EP-08 |
| `EP-08` | Money · THB deposit and mint | 7 | 35 | 1–8 | EP-05 |
| `EP-09` | Status, Webhook & Partner API | 6 | 31 | 4–8 | EP-02 |
| `EP-10` | Quality, Ops tooling & Release | 9 | 40 | 2–8 | EP-07, EP-09 |

## EP-00 · Project Foundation

**เป้าหมาย** มีโปรเจกต์ที่รันได้ มี schema เดียว และมีระบบรันเทสต์อัตโนมัติ ก่อนใครจะเขียน feature แรก

**ทำไมต้องมี** ทุก epic หลังจากนี้ตั้งอยู่บนข้อนี้ ถ้าข้ามไปก่อน จะเจอ migration ขัดกันตอนที่แก้ยากที่สุด

**จบเมื่อ** push แล้ว CI รัน migration รวม acceptance ทั้งชุด typecheck และ openapi validate เขียวทั้งหมด ภายใน 10 นาที

**อ้างอิง** ทุก pack · L2 · L4

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-0001](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0001) | ตั้ง repo และโครงโปรเจกต์ NestJS สามกระบวนการ | 1 | 5 | — |
| [BE-0002](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0002) | รวม migration ของ 14 pack เป็น schema เดียว | 2 | 8 | BE-0001 |
| [BE-0003](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0003) | harness รัน acceptance 366 ข้อในคำสั่งเดียว | 3 | 3 | BE-0002 |
| [BE-0004](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0004) | docker compose สำหรับ postgres และ chain จำลอง | 2 | 3 | BE-0001 |
| [BE-0005](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0005) | CI ที่รันทุก push | 4 | 3 | BE-0003, BE-0004 |
| [BE-0006](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0006) | สคริปต์ seed และบัญชีทดสอบ | 3 | 3 | BE-0002 |

## EP-01 · Core Transaction Spine

**เป้าหมาย** งานที่ api รับไว้เดินต่อเองจนขึ้น chain ได้ โดยกดซ้ำกี่ครั้งก็ไม่เกิดงานซ้ำ

**ทำไมต้องมี** สิบสี่ pack เขียนตรงกันว่า worker ที่เซ็นและ broadcast ยังไม่มีโค้ด นี่คือช่องว่างที่ใหญ่ที่สุดของทั้งระบบ

**จบเมื่อ** สคริปต์ทดสอบสร้าง operation ปลอมหนึ่งใบ แล้วมันเดิน PENDING ถึง SUBMITTED เองโดยมี raw_tx ลงตารางก่อน broadcast ทุกครั้ง

**อ้างอิง** R1 · R2 · L5 · L6 · L7 · SPEC-001

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-0101](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0101) | ตาราง idempotency_key และ middleware | 3 | 5 | BE-0002 |
| [BE-0102](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0102) | โมเดล operation step event และ outbox | 4 | 5 | BE-0101 |
| [BE-0103](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0103) | worker runtime ที่หยิบงานจาก outbox | 5 | 8 | BE-0102 |
| [BE-0104](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0104) | ต่อ KMS และทำ signer service | 5 | 8 | BE-0102 |
| [BE-0105](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0105) | broadcast และการจัดการ nonce | 6 | 5 | BE-0103, BE-0104 |
| [BE-0106](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0106) | ปล่อยงานที่ค้าง IN_FLIGHT คืนคิว | 6 | 3 | BE-0103 |
| [BE-0107](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0107) | metrics และ alert ของคิวงาน | 6 | 3 | BE-0103 |

## EP-02 · Chain Layer · contract, indexer, projector

**เป้าหมาย** ผลจาก chain กลับมาเป็นสถานะในระบบอย่างถูกต้อง แม้เกิด reorg

**ทำไมต้องมี** ไม่มี epic นี้ operation จะค้างที่ SUBMITTED ตลอดกาล และไม่มีใครรู้ว่างานสำเร็จหรือไม่

**จบเมื่อ** deploy contract ลง testnet · ยิง tx หนึ่งใบแล้ว operation เดินถึง FINALIZED เอง · จำลอง reorg แล้วระบบเข้า MANUAL_REVIEW โดยยอดไม่เพี้ยน

**อ้างอิง** FEAT-14 · L1 · L5 · L8 · RFD 1 · RFD 5 · RFD 11

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-0201](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0201) | รวมข้อกำหนด ABI จากทุก pack เป็นสเปคเดียว | 2 | 3 | BE-0001 |
| [BE-0202](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0202) | contract ของแต้ม PointToken และ factory | 3 | 8 | BE-0201, BE-0215 |
| [BE-0203](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0203) | contract ของคูปอง Coupon | 3 | 8 | BE-0201 |
| [BE-0204](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0204) | contract ของตลาดและ Vault | 3 | 8 | BE-0201 |
| [BE-0205](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0205) | contract ของ THB และข้อห้ามการโอนต่อ | 3 | 5 | BE-0201 |
| [BE-0206](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0206) | สคริปต์ deploy และบันทึก address ลง config | 4 | 3 | BE-0202, BE-0203, BE-0204, BE-0205 |
| [BE-0207](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0207) | indexer อ่าน log พร้อม cursor และ lease | 6 | 8 | BE-0206 |
| [BE-0208](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0208) | decodeLog ของจริง | 3 | 5 | BE-0201, BE-0004 |
| [BE-0209](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0209) | projector ครบทุก operation_kind | 4 | 8 | BE-0208 |
| [BE-0210](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0210) | ตรวจ reorg ด้วย hash และเส้นทาง MANUAL_REVIEW | 7 | 8 | BE-0209 |
| [BE-0211](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0211) | finality config และการเกิด FINALIZED | 7 | 3 | BE-0209 |
| [BE-0212](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0212) | replay projections พร้อม advisory lock | 5 | 3 | BE-0209 |
| [BE-0213](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0213) | endpoint ภายในสำหรับ ops | 6 | 3 | BE-0212 |
| [BE-0214](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0214) 🆕 | ตัดสินใจ: เลือก Business A B C D ของ Point token | 1 | 3 | — |
| [BE-0215](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0215) 🆕 | ตรวจรับ NewPointToken ที่ส่งมอบมา | 1 | 3 | — |
| [BE-0216](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0216) 🆕 | deploy Factory และ token บน chain จำลอง | 3 | 3 | BE-0215, BE-0004 |
| [BE-0217](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0217) 🆕 | configureBusiness และ runbook ของการตั้งค่าครั้งเดียว | 4 | 2 | BE-0214, BE-0216 |

## EP-03 · Identity & Merchant Onboarding

**เป้าหมาย** ร้านค้าสมัครเข้าระบบแล้วได้ wallet บน chain ของตัวเอง และแอดมินร้านล็อกอินได้อย่างปลอดภัย

**ทำไมต้องมี** ไม่มี epic นี้ ไม่มี actor ที่เชื่อถือได้ ทุก endpoint หลังจากนี้ยืนยันเจ้าของไม่ได้

**จบเมื่อ** สมัครร้าน ล็อกอิน หมุน token และ provision wallet ครบวง · acceptance ของ FEAT-01 กับ FEAT-03 ผ่านครบ 29 ข้อ

**อ้างอิง** FEAT-01 · FEAT-03 · ปิด F10 F12 F13 · RFD 4 · RFD 8

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-0301](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0301) | ยืนยัน schema และ acceptance ของ FEAT-01 บน schema รวม | 4 | 3 | BE-0002, BE-0003 |
| [BE-0302](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0302) | POST /v1/merchants สมัครร้านและตั้งคิว provision | 5 | 5 | BE-0301, BE-0101 |
| [BE-0303](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0303) | worker ทำ step provision wallet ผ่าน KMS | 7 | 8 | BE-0302, BE-0105, BE-0206 |
| [BE-0304](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0304) | GET ร้านและ GET สถานะงาน | 6 | 2 | BE-0302 |
| [BE-0305](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0305) | ยืนยัน schema และ acceptance ของ FEAT-03 บน schema รวม | 4 | 3 | BE-0002, BE-0003 |
| [BE-0306](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0306) | POST /v1/auth/login และการกันเดารหัสผ่าน | 5 | 5 | BE-0305, BE-0101 |
| [BE-0307](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0307) | refresh token แบบหมุน และการจับการขโมย | 6 | 5 | BE-0306 |
| [BE-0308](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0308) | จัดการ session ดูและเพิกถอน | 8 | 3 | BE-0307 |
| [BE-0391](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0391) | ปิดช่องว่าง: การยืนยันอีเมล | 4 | 3 | BE-0002, BE-0101 |
| [BE-0392](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0392) | ปิดช่องว่าง: ฝั่ง customer | 4 | 3 | BE-0002, BE-0101 |
| [BE-0393](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0393) | ปิดช่องว่าง: การเซ็น JWT จริง | 4 | 3 | BE-0002, BE-0101 |
| [BE-0394](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0394) | ปิดช่องว่าง: PLATFORM_ADMIN | 8 | 3 | BE-0002, BE-0101 |
| [BE-0395](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0395) | ปิดช่องว่าง: การหมุน signing key ของ JWT | 8 | 3 | BE-0002, BE-0101 |

## EP-04 · Customer Register & OTP

**เป้าหมาย** ลูกค้าสมัครด้วยเบอร์โทร ยืนยันด้วย OTP แล้วได้ wallet โดย OTP ไม่เคยออกจากเซิร์ฟเวอร์

**ทำไมต้องมี** ปิด F6 และ F7 ของระบบเดิมที่คืนค่า OTP กลับมาใน response และให้เขียนทับเบอร์โทรจาก body ได้

**จบเมื่อ** ขอ OTP ยืนยัน และได้ session ครบวง · acceptance ของ FEAT-02 ผ่านครบ 39 ข้อ · ไม่มีที่ไหนในระบบเก็บ OTP ที่ถอดกลับได้

**อ้างอิง** FEAT-02 · ปิด F6 F7 F10 F12 F13 · L6 · L7

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-0401](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0401) | ยืนยัน schema และ acceptance ของ FEAT-02 บน schema รวม | 4 | 5 | BE-0002, BE-0003 |
| [BE-0402](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0402) | POST /v1/auth/otp/request และการจำกัดจำนวน | 5 | 5 | BE-0401 |
| [BE-0403](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0403) | POST /v1/auth/otp/verify และการออก session | 6 | 5 | BE-0402 |
| [BE-0404](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0404) | สร้าง wallet ของลูกค้าและสถานะ PENDING_WALLET | 7 | 5 | BE-0403, BE-0105 |
| [BE-0405](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0405) | GET /v1/me | 8 | 2 | BE-0404 |
| [BE-0491](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0491) | ตัดสินใจ: เปลี่ยนเบอร์ | 1 | 2 | — |
| [BE-0492](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0492) | ตัดสินใจ: ip_hash ใน otp_attempt ใช้ทำอะไรต่อ | 1 | 2 | — |
| [BE-0493](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0493) | ตัดสินใจ: เพดานต่อวัน | 1 | 2 | — |
| [BE-0494](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0494) | ตัดสินใจ: OTP หกหลักพอไหม | 1 | 2 | — |
| [BE-0495](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0495) | ปิดช่องว่าง: การเทียบ code_hash ใน Postgres ไม่ใช่ constant time | 8 | 3 | BE-0002, BE-0101 |
| [BE-0496](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0496) | ปิดช่องว่าง: event trigger กันชื่อที่คิดไว้ ไม่ได้กันทุกวิธี | 8 | 3 | BE-0002, BE-0101 |

## EP-05 · Points · type, transfer, balance

**เป้าหมาย** ร้านสร้างสกุลแต้มของตัวเอง โอนให้ลูกค้าเป็นชุด และผู้ถือเห็นยอดที่ใช้ได้จริงตามเวลาที่ถาม

**ทำไมต้องมี** เป็นสินทรัพย์ตัวแรกที่เดินครบวงบน chain และเป็นที่พิสูจน์ว่า bucket กับ advisory lock ทำงานจริง

**จบเมื่อ** สร้างสกุลแต้ม โอนเป็นชุด แล้วถามยอดด้วย as_of ย้อนหลังได้ · acceptance ของ FEAT-04 05 06 ผ่านครบ 57 ข้อ

**อ้างอิง** FEAT-04 · FEAT-05 · FEAT-06 · L3 · RFD 9 · RFD 10

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-0501](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0501) | ยืนยัน schema และ acceptance ของ FEAT-04 บน schema รวม | 4 | 3 | BE-0002, BE-0003 |
| [BE-0502](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0502) | POST /v1/point-types สร้างสกุลแต้ม | 5 | 5 | BE-0501, BE-0101, BE-0214 |
| [BE-0503](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0503) | worker และ projector ของ point type | 6 | 5 | BE-0502, BE-0209, BE-0202, BE-0214 |
| [BE-0504](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0504) | GET point types และสถานะงาน | 8 | 2 | BE-0503 |
| [BE-0505](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0505) | ยืนยัน schema และ acceptance ของ FEAT-05 บน schema รวม | 4 | 5 | BE-0002, BE-0003 |
| [BE-0506](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0506) | POST /v1/point-transfers โอนแต้มเป็นชุด | 6 | 8 | BE-0505, BE-0101, BE-0512 |
| [BE-0507](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0507) | worker และ projector ของการโอนแต้ม | 7 | 5 | BE-0506, BE-0209, BE-0512 |
| [BE-0508](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0508) | ยืนยัน schema และ acceptance ของ FEAT-06 บน schema รวม | 4 | 3 | BE-0002, BE-0003 |
| [BE-0509](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0509) | GET /v1/point-balances พร้อม as_of และ freshness | 6 | 5 | BE-0508, BE-0512 |
| [BE-0510](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0510) | GET expiry-forecast และ POST expiry-notices | 7 | 5 | BE-0509, BE-0512 |
| [BE-0511](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0511) | ยอดรวมข้าม point type | 8 | 3 | BE-0509, BE-0512 |
| [BE-0512](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0512) 🆕 | ปรับโมเดลแต้มใน DB ให้ตรงกับล็อตของ contract | 5 | 5 | BE-0214, BE-0505 |
| [BE-0513](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0513) 🆕 | inventory และยอดรอแจก | 6 | 5 | BE-0512, BE-0217 |
| [BE-0514](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0514) 🆕 | สิทธิ์ Marketer และ setMarketer | 8 | 3 | BE-0512 |
| [BE-0515](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0515) 🆕 | allowSender ความยินยอมของผู้รับก่อนรับโอน | 8 | 3 | BE-0512 |
| [BE-0516](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0516) 🆕 | ผูก issueId deliveryId transferId เข้ากับ operation | 8 | 3 | BE-0512, BE-0101 |
| [BE-0517](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0517) 🆕 | อ่านยอดจาก contract และกระทบยอดกับฐานข้อมูล | 7 | 5 | BE-0513, BE-0509 |
| [BE-0518](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0518) 🆕 | เพดาน 256 ล็อตต่อกระเป๋า | 8 | 3 | BE-0512 |
| [BE-0519](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0519) 🆕 | ตัดแต้มตอนซื้อคูปอง ด้วย burn หรือ redeemFEFO | 7 | 5 | BE-0513, BE-0709 |
| [BE-0591](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0591) | ปิดช่องว่าง: RETIRED | 8 | 3 | BE-0002, BE-0101 |
| [BE-0592](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0592) 🆕 | ตัดสินใจ: decimals 18 กับหน่วยแต้มที่ผู้ใช้เห็น | 2 | 2 | BE-0214 |
| [BE-0593](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0593) 🆕 | ตัดสินใจ: นโยบายการคืนแต้ม | 2 | 2 | BE-0214 |

## EP-06 · Coupons · type, issue, redeem

**เป้าหมาย** ร้านสร้างประเภทคูปองและออกรหัสเป็นชุด ลูกค้าใช้ได้ครั้งเดียวแม้กดพร้อมกัน

**ทำไมต้องมี** ปิด F1 F2 F3 F9 F11 ของระบบเดิมที่อ่าน isUsed แล้วค่อยเขียน ไม่มี FOR UPDATE และ burn ตามประเภทแทนที่จะตามใบ

**จบเมื่อ** ออกคูปอง แจกให้ลูกค้า และ redeem ครบวง · acceptance ของ FEAT-07 กับ FEAT-11 ผ่านครบ 35 ข้อ · รหัสคูปองไม่เคยถูกเก็บลงฐานข้อมูล

**อ้างอิง** FEAT-07 · FEAT-11 · ปิด F1 F2 F3 F9 F11 · RFD 11

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-0601](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0601) | ยืนยัน schema และ acceptance ของ FEAT-07 บน schema รวม | 4 | 5 | BE-0002, BE-0003 |
| [BE-0602](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0602) | POST /v1/coupon-types สร้างประเภทคูปอง | 5 | 3 | BE-0601, BE-0101 |
| [BE-0603](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0603) | POST codes ออกรหัสคูปองเป็นชุด | 6 | 8 | BE-0602 |
| [BE-0604](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0604) | worker และ projector ของคูปอง | 7 | 5 | BE-0603, BE-0209, BE-0203 |
| [BE-0605](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0605) | แจกคูปองให้ลูกค้า ISSUED ไปเป็น HELD | 8 | 5 | BE-0604 |
| [BE-0606](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0606) | ทำให้ EXPIRED เป็นค่าที่คำนวณตอน query | 5 | 5 | BE-0601 |
| [BE-0607](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0607) | ยืนยัน schema และ acceptance ของ FEAT-11 บน schema รวม | 4 | 3 | BE-0002, BE-0003 |
| [BE-0608](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0608) | POST /v1/coupons/redeem | 5 | 5 | BE-0607, BE-0101 |
| [BE-0609](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0609) | worker burn คูปองบน chain | 7 | 5 | BE-0608, BE-0203, BE-0209 |
| [BE-0691](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0691) | ปิดช่องว่าง: RETIRED | 8 | 3 | BE-0002, BE-0101 |

## EP-07 · Marketplace · list, delist, buy

**เป้าหมาย** วงจรขายครบวง เงินและคูปองเปลี่ยนมือพร้อมกัน โดยไม่มีช่องให้ขายซ้อนหรือเงินหาย

**ทำไมต้องมี** ปิด F5 และ F8 ของระบบเดิมที่หา listing ไม่เจอแล้วเซ็ตเจ้าของให้เอง และมีฟังก์ชันย้ายเงินแต่ไม่มีใครเรียก

**จบเมื่อ** ลงขาย ถอด และซื้อครบวง · acceptance ของ FEAT-08 09 10 ผ่านครบ 95 ข้อ · ledger รวมกันได้ศูนย์ทุก operation

**อ้างอิง** FEAT-08 · FEAT-09 · FEAT-10 · ปิด F5 F8 · RFD 12

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-0701](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0701) | ยืนยัน schema และ acceptance ของ FEAT-08 บน schema รวม | 4 | 5 | BE-0002, BE-0003 |
| [BE-0702](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0702) | POST /v1/listings ลงขายคูปอง | 5 | 8 | BE-0701, BE-0101 |
| [BE-0703](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0703) | worker ลงขายบน chain | 6 | 5 | BE-0702, BE-0204, BE-0209 |
| [BE-0704](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0704) | GET listings และรายละเอียดรายการขาย | 8 | 3 | BE-0703 |
| [BE-0705](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0705) | ยืนยัน schema และ acceptance ของ FEAT-09 บน schema รวม | 4 | 3 | BE-0002, BE-0003 |
| [BE-0706](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0706) | DELETE /v1/listings/{id} ถอดรายการขาย | 5 | 5 | BE-0705, BE-0101 |
| [BE-0707](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0707) | worker ถอดรายการบน chain สองขั้น | 7 | 5 | BE-0706, BE-0204, BE-0209 |
| [BE-0708](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0708) | ยืนยัน schema และ acceptance ของ FEAT-10 บน schema รวม | 4 | 5 | BE-0002, BE-0003 |
| [BE-0709](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0709) | POST purchase กันเงินและกันของ | 5 | 8 | BE-0708, BE-0101 |
| [BE-0710](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0710) | ledger ค่าธรรมเนียมและการปัดเศษ | 6 | 8 | BE-0709 |
| [BE-0711](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0711) | worker ชำระเงินและส่งมอบใน tx เดียว | 7 | 5 | BE-0710, BE-0204, BE-0209 |
| [BE-0712](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0712) | GET purchases และ GET balance | 8 | 3 | BE-0711 |
| [BE-0791](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0791) | ปิดช่องว่าง: ค่าธรรมเนียม | 8 | 3 | BE-0002, BE-0101 |
| [BE-0792](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0792) | ตัดสินใจ: การแก้ราคาของรายการที่ ACTIVE | 1 | 2 | — |
| [BE-0793](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0793) | ตัดสินใจ: ควรให้ร้านยกเลิกคำขอที่ยัง PENDING ได้ไหม | 1 | 2 | — |
| [BE-0794](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0794) | ตัดสินใจ: admin ถอดได้ทุกใบ | 1 | 2 | — |
| [BE-0795](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0795) | ตัดสินใจ: ซื้อบางส่วนของรายการ | 1 | 2 | — |
| [BE-0796](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0796) | ปิดช่องว่าง: PLATFORM_THB ถอนออกจากระบบอย่างไร | 8 | 3 | BE-0002, BE-0101 |
| [BE-0797](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0797) | ตัดสินใจ: ค่าธรรมเนียมควรหักจากผู้ซื้อหรือผู้ขาย | 1 | 2 | — |
| [BE-0798](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0798) | ตัดสินใจ: expectedTotalPrice ควรเป็น required ไหม | 1 | 2 | — |

## EP-08 · Money · THB deposit and mint

**เป้าหมาย** เงินบาทจริงเข้ามาแล้ว THB บน chain ถูกสร้างขึ้นเท่ากันพอดี หนึ่งต่อหนึ่ง

**ทำไมต้องมี** ปิด F4 ของระบบเดิมที่เสก THB ด้วย admin key เมื่อยอดไม่พอ โดยไม่มีเงินจริงอยู่เบื้องหลัง

**จบเมื่อ** ฝากเงินผ่าน PSP sandbox แล้ว THB เข้ากระเป๋าลูกค้าเท่ายอดที่จ่าย · acceptance ของ FEAT-12 ผ่านครบ 34 ข้อ · ยอดติดลบของ ISSUANCE เท่ากับ THB ที่หมุนอยู่ทั้งระบบ

**อ้างอิง** FEAT-12 · ปิด F4 · L3 · L7

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-0801](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0801) | ยืนยัน schema และ acceptance ของ FEAT-12 บน schema รวม | 4 | 5 | BE-0002, BE-0003 |
| [BE-0802](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0802) | POST /v1/deposits เริ่มการฝากเงิน | 5 | 5 | BE-0801, BE-0101 |
| [BE-0803](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0803) | POST webhook ของ PSP และการตรวจลายเซ็น | 6 | 8 | BE-0802 |
| [BE-0804](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0804) | worker mint THB | 7 | 8 | BE-0803, BE-0205, BE-0209 |
| [BE-0805](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0805) | การตีกลับและยอดที่ไม่ตรง | 8 | 5 | BE-0804, BE-1006 |
| [BE-0891](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0891) | ตัดสินใจ: ค่าธรรมเนียมของผู้ให้บริการ | 1 | 2 | — |
| [BE-0892](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0892) | ตัดสินใจ: เพดานการฝาก 20 ถึง 50,000 บาท เป็นค่าที่ตั้งไว้ก่อน ยังไม่ผ่ | 1 | 2 | — |

## EP-09 · Status, Webhook & Partner API

**เป้าหมาย** โลกข้างนอกรู้สถานะงานที่ส่งเข้ามา ทั้งแบบดึงเองและแบบให้ระบบส่งไปให้ เรียงลำดับไม่ขาดช่วง

**ทำไมต้องมี** เป็นเงื่อนไขก่อนเปิดให้พาร์ทเนอร์ต่อ และเป็นเครื่องมือเดียวที่ ops ใช้ตามงานที่ค้าง

**จบเมื่อ** พาร์ทเนอร์ทดสอบ subscribe แล้วได้ event เรียงตาม eventSeq ไม่ขาดช่วง · acceptance ของ FEAT-13 ผ่านครบ 41 ข้อ

**อ้างอิง** FEAT-13 · RFD 6 · RFD 7

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-0901](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0901) | ยืนยัน schema และ acceptance ของ FEAT-13 บน schema รวม | 4 | 5 | BE-0002, BE-0003 |
| [BE-0902](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0902) | GET operations ดูสถานะงาน | 5 | 5 | BE-0901 |
| [BE-0903](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0903) | จัดการ webhook endpoint ของร้าน | 5 | 5 | BE-0901, BE-0101 |
| [BE-0904](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0904) | worker ส่ง webhook และการเรียงลำดับ | 6 | 8 | BE-0903, BE-0103 |
| [BE-0905](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0905) | ส่งซ้ำ webhook ที่ล้มเหลว | 8 | 3 | BE-0904 |
| [BE-0906](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0906) | เอกสาร API สาธารณะและ changelog | 7 | 5 | BE-0902, BE-0903 |

## EP-10 · Quality, Ops tooling & Release

**เป้าหมาย** ทุกชั้นของการทดสอบมีจริง และมีเครื่องมือให้คนแก้เมื่อระบบเข้า MANUAL_REVIEW

**ทำไมต้องมี** ตอนนี้มีแต่ test ระดับ schema การแก้โค้ด service แล้วไม่มีอะไรบอกว่าพัง คือความเสี่ยงอันดับหนึ่งของแผนนี้

**จบเมื่อ** CI รัน unit integration และ e2e ครบทุกคืน · มี Postman collection กับสคริปต์ seed ที่เดิน journey จบ · คิว MANUAL_REVIEW เปิดดูและปลดได้

**อ้างอิง** ทุก pack ระบุว่า unit test ฝั่ง TypeScript ยังไม่มี · FEAT-09 FEAT-12 FEAT-14 ระบุว่า MANUAL_REVIEW ไม่มีเครื่องมือ

| Key | งาน | Sprint | Est | ขึ้นกับ |
|---|---|---|---|---|
| [BE-1001](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1001) | unit test harness และเกณฑ์ coverage | 2 | 3 | BE-0001 |
| [BE-1002](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1002) | integration test ที่ยิงผ่าน HTTP จริง | 4 | 5 | BE-1001, BE-0101 |
| [BE-1003](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1003) | e2e เดิน journey จนจบบน testnet | 7 | 5 | BE-1002, BE-0209 |
| [BE-1004](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1004) | ตรวจข้ามภาษาให้ครบทุกสูตร | 4 | 5 | BE-1001, BE-0101 |
| [BE-1005](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1005) | Postman collection ที่รันได้จริง | 8 | 3 | BE-0101, BE-0304 |
| [BE-1006](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1006) | คิวงาน MANUAL_REVIEW รวมสามแหล่ง | 7 | 8 | BE-0102, BE-0213 |
| [BE-1007](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1007) | load test ของการคำนวณยอดคงเหลือ | 8 | 3 | BE-0509 |
| [BE-1008](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1008) | chaos test ของเส้นทางที่พังได้ | 7 | 5 | BE-0105 |
| [BE-1009](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1009) | runbook และเอกสารส่งมอบให้ทีมหน้าจอ | 8 | 3 | BE-0107, BE-1006 |
