# แผน sprint

sprint ละ 2 สัปดาห์ · ทีม backend 7–8 คน · เพดาน 95 point ต่อ sprint

**ยุบจาก 15 เหลือ 8 sprint** ทำได้เพราะสองอย่างพร้อมกัน เพิ่มคนอย่างเดียวไม่พอ

1. เพิ่มความเร็วจาก 40 เป็น 95 point ต่อ sprint
2. ตัด dependency ที่ผูกกันเกินจำเป็น — ของเดิมสายยาว 13 ชั้น ต่อให้มีคนไม่จำกัดก็จบที่ 13 sprint
   ตัดแล้วเหลือ 8 ชั้น ดู [ที่ตัดอะไรไปบ้าง](Sprint-Plan#dependency-ที่ตัดออก)

**โหลดไม่เท่ากันโดยธรรมชาติของงาน** sprint 1–3 ใช้คนไม่เต็มทีมเพราะทุกอย่างรอฐาน
(repo · schema รวม · harness) ที่คนเยอะช่วยไม่ได้ เวลาที่เหลือเอาไปตรวจรับ contract
เขียน test และทำ spike ได้

งาน smart contract ที่เพิ่มเข้ามา 47 point รวมอยู่ในนี้แล้ว ดู [Point smart contract](Point-Smart-Contract)

| Sprint | Point | Epic | Task |
|---|---|---|---|
| **1** | 35 | EP-00, EP-02, EP-04, EP-07, EP-08 | 15 |
| **2** | 21 | EP-00, EP-02, EP-05, EP-10 | 6 |
| **3** | 48 | EP-00, EP-01, EP-02 | 9 |
| **4** | 93 | EP-00, EP-01, EP-02, EP-03, EP-04, EP-05, EP-06, EP-07, EP-08, EP-09, EP-10 | 23 |
| **5** | 93 | EP-01, EP-02, EP-03, EP-04, EP-05, EP-06, EP-07, EP-08, EP-09 | 17 |
| **6** | 94 | EP-01, EP-02, EP-03, EP-04, EP-05, EP-06, EP-07, EP-08, EP-09 | 17 |
| **7** | 95 | EP-02, EP-03, EP-04, EP-05, EP-06, EP-07, EP-08, EP-09, EP-10 | 17 |
| **8** | 74 | EP-03, EP-04, EP-05, EP-06, EP-07, EP-08, EP-09, EP-10 | 24 |

## Sprint 1 · 35 point · 15 งาน

| Key | งาน | Epic | Est | Risk |
|---|---|---|---|---|
| [BE-0001](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0001) | ตั้ง repo และโครงโปรเจกต์ NestJS สามกระบวนการ | EP-00 | 5 | med |
| [BE-0214](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0214) 🆕 | ตัดสินใจ: เลือก Business A B C D ของ Point token | EP-02 | 3 | low |
| [BE-0215](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0215) 🆕 | ตรวจรับ NewPointToken ที่ส่งมอบมา | EP-02 | 3 | low |
| [BE-0491](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0491) | ตัดสินใจ: เปลี่ยนเบอร์ | EP-04 | 2 | low |
| [BE-0492](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0492) | ตัดสินใจ: ip_hash ใน otp_attempt ใช้ทำอะไรต่อ | EP-04 | 2 | low |
| [BE-0493](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0493) | ตัดสินใจ: เพดานต่อวัน | EP-04 | 2 | low |
| [BE-0494](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0494) | ตัดสินใจ: OTP หกหลักพอไหม | EP-04 | 2 | low |
| [BE-0792](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0792) | ตัดสินใจ: การแก้ราคาของรายการที่ ACTIVE | EP-07 | 2 | low |
| [BE-0793](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0793) | ตัดสินใจ: ควรให้ร้านยกเลิกคำขอที่ยัง PENDING ได้ไหม | EP-07 | 2 | low |
| [BE-0794](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0794) | ตัดสินใจ: admin ถอดได้ทุกใบ | EP-07 | 2 | low |
| [BE-0795](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0795) | ตัดสินใจ: ซื้อบางส่วนของรายการ | EP-07 | 2 | low |
| [BE-0797](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0797) | ตัดสินใจ: ค่าธรรมเนียมควรหักจากผู้ซื้อหรือผู้ขาย | EP-07 | 2 | low |
| [BE-0798](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0798) | ตัดสินใจ: expectedTotalPrice ควรเป็น required ไหม | EP-07 | 2 | low |
| [BE-0891](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0891) | ตัดสินใจ: ค่าธรรมเนียมของผู้ให้บริการ | EP-08 | 2 | low |
| [BE-0892](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0892) | ตัดสินใจ: เพดานการฝาก 20 ถึง 50,000 บาท เป็นค่าที่ตั้งไว้ก่อน ยังไม่ผ่ | EP-08 | 2 | low |

## Sprint 2 · 21 point · 6 งาน

| Key | งาน | Epic | Est | Risk |
|---|---|---|---|---|
| [BE-0002](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0002) | รวม migration ของ 14 pack เป็น schema เดียว | EP-00 | 8 | high |
| [BE-0004](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0004) | docker compose สำหรับ postgres และ chain จำลอง | EP-00 | 3 | low |
| [BE-0201](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0201) | รวมข้อกำหนด ABI จากทุก pack เป็นสเปคเดียว | EP-02 | 3 | low |
| [BE-0592](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0592) 🆕 | ตัดสินใจ: decimals 18 กับหน่วยแต้มที่ผู้ใช้เห็น | EP-05 | 2 | low |
| [BE-0593](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0593) 🆕 | ตัดสินใจ: นโยบายการคืนแต้ม | EP-05 | 2 | low |
| [BE-1001](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1001) | unit test harness และเกณฑ์ coverage | EP-10 | 3 | low |

## Sprint 3 · 48 point · 9 งาน

| Key | งาน | Epic | Est | Risk |
|---|---|---|---|---|
| [BE-0003](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0003) | harness รัน acceptance 366 ข้อในคำสั่งเดียว | EP-00 | 3 | low |
| [BE-0006](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0006) | สคริปต์ seed และบัญชีทดสอบ | EP-00 | 3 | low |
| [BE-0101](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0101) | ตาราง idempotency_key และ middleware | EP-01 | 5 | med |
| [BE-0202](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0202) | contract ของแต้ม PointToken และ factory | EP-02 | 8 | high |
| [BE-0203](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0203) | contract ของคูปอง Coupon | EP-02 | 8 | high |
| [BE-0204](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0204) | contract ของตลาดและ Vault | EP-02 | 8 | high |
| [BE-0205](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0205) | contract ของ THB และข้อห้ามการโอนต่อ | EP-02 | 5 | med |
| [BE-0208](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0208) | decodeLog ของจริง | EP-02 | 5 | med |
| [BE-0216](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0216) 🆕 | deploy Factory และ token บน chain จำลอง | EP-02 | 3 | low |

## Sprint 4 · 93 point · 23 งาน

| Key | งาน | Epic | Est | Risk |
|---|---|---|---|---|
| [BE-0005](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0005) | CI ที่รันทุก push | EP-00 | 3 | low |
| [BE-0102](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0102) | โมเดล operation step event และ outbox | EP-01 | 5 | med |
| [BE-0206](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0206) | สคริปต์ deploy และบันทึก address ลง config | EP-02 | 3 | low |
| [BE-0209](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0209) | projector ครบทุก operation_kind | EP-02 | 8 | high |
| [BE-0217](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0217) 🆕 | configureBusiness และ runbook ของการตั้งค่าครั้งเดียว | EP-02 | 2 | low |
| [BE-0301](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0301) | ยืนยัน schema และ acceptance ของ FEAT-01 บน schema รวม | EP-03 | 3 | low |
| [BE-0305](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0305) | ยืนยัน schema และ acceptance ของ FEAT-03 บน schema รวม | EP-03 | 3 | low |
| [BE-0391](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0391) | ปิดช่องว่าง: การยืนยันอีเมล | EP-03 | 3 | low |
| [BE-0392](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0392) | ปิดช่องว่าง: ฝั่ง customer | EP-03 | 3 | low |
| [BE-0393](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0393) | ปิดช่องว่าง: การเซ็น JWT จริง | EP-03 | 3 | low |
| [BE-0401](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0401) | ยืนยัน schema และ acceptance ของ FEAT-02 บน schema รวม | EP-04 | 5 | med |
| [BE-0501](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0501) | ยืนยัน schema และ acceptance ของ FEAT-04 บน schema รวม | EP-05 | 3 | low |
| [BE-0505](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0505) | ยืนยัน schema และ acceptance ของ FEAT-05 บน schema รวม | EP-05 | 5 | med |
| [BE-0508](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0508) | ยืนยัน schema และ acceptance ของ FEAT-06 บน schema รวม | EP-05 | 3 | low |
| [BE-0601](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0601) | ยืนยัน schema และ acceptance ของ FEAT-07 บน schema รวม | EP-06 | 5 | med |
| [BE-0607](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0607) | ยืนยัน schema และ acceptance ของ FEAT-11 บน schema รวม | EP-06 | 3 | low |
| [BE-0701](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0701) | ยืนยัน schema และ acceptance ของ FEAT-08 บน schema รวม | EP-07 | 5 | med |
| [BE-0705](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0705) | ยืนยัน schema และ acceptance ของ FEAT-09 บน schema รวม | EP-07 | 3 | low |
| [BE-0708](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0708) | ยืนยัน schema และ acceptance ของ FEAT-10 บน schema รวม | EP-07 | 5 | med |
| [BE-0801](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0801) | ยืนยัน schema และ acceptance ของ FEAT-12 บน schema รวม | EP-08 | 5 | med |
| [BE-0901](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0901) | ยืนยัน schema และ acceptance ของ FEAT-13 บน schema รวม | EP-09 | 5 | med |
| [BE-1002](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1002) | integration test ที่ยิงผ่าน HTTP จริง | EP-10 | 5 | med |
| [BE-1004](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1004) | ตรวจข้ามภาษาให้ครบทุกสูตร | EP-10 | 5 | med |

## Sprint 5 · 93 point · 17 งาน

| Key | งาน | Epic | Est | Risk |
|---|---|---|---|---|
| [BE-0103](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0103) | worker runtime ที่หยิบงานจาก outbox | EP-01 | 8 | high |
| [BE-0104](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0104) | ต่อ KMS และทำ signer service | EP-01 | 8 | high |
| [BE-0212](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0212) | replay projections พร้อม advisory lock | EP-02 | 3 | low |
| [BE-0302](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0302) | POST /v1/merchants สมัครร้านและตั้งคิว provision | EP-03 | 5 | med |
| [BE-0306](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0306) | POST /v1/auth/login และการกันเดารหัสผ่าน | EP-03 | 5 | med |
| [BE-0402](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0402) | POST /v1/auth/otp/request และการจำกัดจำนวน | EP-04 | 5 | med |
| [BE-0502](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0502) | POST /v1/point-types สร้างสกุลแต้ม | EP-05 | 5 | med |
| [BE-0512](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0512) 🆕 | ปรับโมเดลแต้มใน DB ให้ตรงกับล็อตของ contract | EP-05 | 5 | med |
| [BE-0602](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0602) | POST /v1/coupon-types สร้างประเภทคูปอง | EP-06 | 3 | low |
| [BE-0606](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0606) | ทำให้ EXPIRED เป็นค่าที่คำนวณตอน query | EP-06 | 5 | med |
| [BE-0608](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0608) | POST /v1/coupons/redeem | EP-06 | 5 | med |
| [BE-0702](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0702) | POST /v1/listings ลงขายคูปอง | EP-07 | 8 | high |
| [BE-0706](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0706) | DELETE /v1/listings/{id} ถอดรายการขาย | EP-07 | 5 | med |
| [BE-0709](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0709) | POST purchase กันเงินและกันของ | EP-07 | 8 | high |
| [BE-0802](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0802) | POST /v1/deposits เริ่มการฝากเงิน | EP-08 | 5 | med |
| [BE-0902](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0902) | GET operations ดูสถานะงาน | EP-09 | 5 | med |
| [BE-0903](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0903) | จัดการ webhook endpoint ของร้าน | EP-09 | 5 | med |

## Sprint 6 · 94 point · 17 งาน

| Key | งาน | Epic | Est | Risk |
|---|---|---|---|---|
| [BE-0105](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0105) | broadcast และการจัดการ nonce | EP-01 | 5 | med |
| [BE-0106](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0106) | ปล่อยงานที่ค้าง IN_FLIGHT คืนคิว | EP-01 | 3 | low |
| [BE-0107](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0107) | metrics และ alert ของคิวงาน | EP-01 | 3 | low |
| [BE-0207](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0207) | indexer อ่าน log พร้อม cursor และ lease | EP-02 | 8 | high |
| [BE-0213](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0213) | endpoint ภายในสำหรับ ops | EP-02 | 3 | low |
| [BE-0304](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0304) | GET ร้านและ GET สถานะงาน | EP-03 | 2 | low |
| [BE-0307](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0307) | refresh token แบบหมุน และการจับการขโมย | EP-03 | 5 | med |
| [BE-0403](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0403) | POST /v1/auth/otp/verify และการออก session | EP-04 | 5 | med |
| [BE-0503](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0503) | worker และ projector ของ point type | EP-05 | 5 | med |
| [BE-0506](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0506) | POST /v1/point-transfers โอนแต้มเป็นชุด | EP-05 | 8 | high |
| [BE-0509](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0509) | GET /v1/point-balances พร้อม as_of และ freshness | EP-05 | 5 | med |
| [BE-0513](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0513) 🆕 | inventory และยอดรอแจก | EP-05 | 5 | med |
| [BE-0603](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0603) | POST codes ออกรหัสคูปองเป็นชุด | EP-06 | 8 | high |
| [BE-0703](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0703) | worker ลงขายบน chain | EP-07 | 5 | med |
| [BE-0710](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0710) | ledger ค่าธรรมเนียมและการปัดเศษ | EP-07 | 8 | high |
| [BE-0803](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0803) | POST webhook ของ PSP และการตรวจลายเซ็น | EP-08 | 8 | high |
| [BE-0904](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0904) | worker ส่ง webhook และการเรียงลำดับ | EP-09 | 8 | high |

## Sprint 7 · 95 point · 17 งาน

| Key | งาน | Epic | Est | Risk |
|---|---|---|---|---|
| [BE-0210](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0210) | ตรวจ reorg ด้วย hash และเส้นทาง MANUAL_REVIEW | EP-02 | 8 | high |
| [BE-0211](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0211) | finality config และการเกิด FINALIZED | EP-02 | 3 | low |
| [BE-0303](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0303) | worker ทำ step provision wallet ผ่าน KMS | EP-03 | 8 | high |
| [BE-0404](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0404) | สร้าง wallet ของลูกค้าและสถานะ PENDING_WALLET | EP-04 | 5 | med |
| [BE-0507](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0507) | worker และ projector ของการโอนแต้ม | EP-05 | 5 | med |
| [BE-0510](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0510) | GET expiry-forecast และ POST expiry-notices | EP-05 | 5 | med |
| [BE-0517](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0517) 🆕 | อ่านยอดจาก contract และกระทบยอดกับฐานข้อมูล | EP-05 | 5 | med |
| [BE-0519](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0519) 🆕 | ตัดแต้มตอนซื้อคูปอง ด้วย burn หรือ redeemFEFO | EP-05 | 5 | med |
| [BE-0604](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0604) | worker และ projector ของคูปอง | EP-06 | 5 | med |
| [BE-0609](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0609) | worker burn คูปองบน chain | EP-06 | 5 | med |
| [BE-0707](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0707) | worker ถอดรายการบน chain สองขั้น | EP-07 | 5 | med |
| [BE-0711](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0711) | worker ชำระเงินและส่งมอบใน tx เดียว | EP-07 | 5 | med |
| [BE-0804](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0804) | worker mint THB | EP-08 | 8 | high |
| [BE-0906](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0906) | เอกสาร API สาธารณะและ changelog | EP-09 | 5 | med |
| [BE-1003](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1003) | e2e เดิน journey จนจบบน testnet | EP-10 | 5 | med |
| [BE-1006](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1006) | คิวงาน MANUAL_REVIEW รวมสามแหล่ง | EP-10 | 8 | high |
| [BE-1008](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1008) | chaos test ของเส้นทางที่พังได้ | EP-10 | 5 | med |

## Sprint 8 · 74 point · 24 งาน

| Key | งาน | Epic | Est | Risk |
|---|---|---|---|---|
| [BE-0308](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0308) | จัดการ session ดูและเพิกถอน | EP-03 | 3 | low |
| [BE-0394](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0394) | ปิดช่องว่าง: PLATFORM_ADMIN | EP-03 | 3 | low |
| [BE-0395](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0395) | ปิดช่องว่าง: การหมุน signing key ของ JWT | EP-03 | 3 | low |
| [BE-0405](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0405) | GET /v1/me | EP-04 | 2 | low |
| [BE-0495](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0495) | ปิดช่องว่าง: การเทียบ code_hash ใน Postgres ไม่ใช่ constant time | EP-04 | 3 | low |
| [BE-0496](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0496) | ปิดช่องว่าง: event trigger กันชื่อที่คิดไว้ ไม่ได้กันทุกวิธี | EP-04 | 3 | low |
| [BE-0504](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0504) | GET point types และสถานะงาน | EP-05 | 2 | low |
| [BE-0511](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0511) | ยอดรวมข้าม point type | EP-05 | 3 | low |
| [BE-0514](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0514) 🆕 | สิทธิ์ Marketer และ setMarketer | EP-05 | 3 | low |
| [BE-0515](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0515) 🆕 | allowSender ความยินยอมของผู้รับก่อนรับโอน | EP-05 | 3 | low |
| [BE-0516](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0516) 🆕 | ผูก issueId deliveryId transferId เข้ากับ operation | EP-05 | 3 | low |
| [BE-0518](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0518) 🆕 | เพดาน 256 ล็อตต่อกระเป๋า | EP-05 | 3 | low |
| [BE-0591](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0591) | ปิดช่องว่าง: RETIRED | EP-05 | 3 | low |
| [BE-0605](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0605) | แจกคูปองให้ลูกค้า ISSUED ไปเป็น HELD | EP-06 | 5 | med |
| [BE-0691](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0691) | ปิดช่องว่าง: RETIRED | EP-06 | 3 | low |
| [BE-0704](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0704) | GET listings และรายละเอียดรายการขาย | EP-07 | 3 | low |
| [BE-0712](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0712) | GET purchases และ GET balance | EP-07 | 3 | low |
| [BE-0791](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0791) | ปิดช่องว่าง: ค่าธรรมเนียม | EP-07 | 3 | low |
| [BE-0796](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0796) | ปิดช่องว่าง: PLATFORM_THB ถอนออกจากระบบอย่างไร | EP-07 | 3 | low |
| [BE-0805](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0805) | การตีกลับและยอดที่ไม่ตรง | EP-08 | 5 | med |
| [BE-0905](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0905) | ส่งซ้ำ webhook ที่ล้มเหลว | EP-09 | 3 | low |
| [BE-1005](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1005) | Postman collection ที่รันได้จริง | EP-10 | 3 | low |
| [BE-1007](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1007) | load test ของการคำนวณยอดคงเหลือ | EP-10 | 3 | low |
| [BE-1009](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-1009) | runbook และเอกสารส่งมอบให้ทีมหน้าจอ | EP-10 | 3 | low |


## dependency ที่ตัดออก

ของเดิมหลายเส้นผูกกันเพราะเรียงตามเลข ไม่ใช่เพราะต้องรอกันจริง

| ที่ตัด | เหตุผล | สายสั้นลง |
|---|---|---|
| contract สี่ใบ (`BE-0202`–`BE-0205`) ไม่ต้องรอกันเอง | ทุกใบขึ้นกับสเปค ABI ใบเดียว เขียนขนานกันได้ | 13 → 12 |
| งานตัดสินใจไม่รอโค้ด | ของเดิม `BE-0891` (นโยบายค่าธรรมเนียม PSP) รอ `BE-0805` (โค้ดการตีกลับ) ซึ่งกลับหัว | 12 → 11 |
| งาน *ปิดช่องว่าง* ไม่ห้อยท้ายสาย | ส่วนใหญ่เป็นการยืนยันและบันทึก ขึ้นกับ schema กับ idempotency พอ | 11 → 10 |
| `decodeLog` ไม่รอ reader | ต้องการ ABI ไม่ได้ต้องการ reader ที่เสร็จแล้ว | 10 → 9 |
| worker runtime กับ KMS ขนานกัน | คนละเรื่อง ที่ต้องรอทั้งคู่คือ broadcast | — |
| OTP ไม่รอ KMS | OTP ไม่ได้ใช้ KMS ที่ใช้คือการสร้าง wallet ของลูกค้า | — |
| คิว MANUAL_REVIEW เป็นของกลาง | เป็นเครื่องมือบนตาราง `operation` แหล่งทั้งสามแค่เขียนสถานะลงไป | — |
| EP-10 ขึ้นกับสิ่งที่มันทดสอบ | ของเดิมเรียงเป็นเส้นตรงตามเลข ทั้งที่แต่ละตัวทดสอบคนละอย่าง | 9 → 8 |

**สายที่เหลือ 8 ชั้น ตัดต่อไม่ได้แล้วโดยไม่เปลี่ยนเนื้องาน**

`BE-0001` ตั้ง repo → `BE-0002` รวม schema → `BE-0003` harness →
`BE-0401` ยืนยัน schema FEAT-02 → `BE-0402` ขอ OTP → `BE-0403` ยืนยัน OTP →
`BE-0404` สร้าง wallet → `BE-0405` GET /v1/me
