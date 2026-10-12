# Definition of Done

ใช้ร่วมกันทุก issue · ติ๊กครบก่อนขอ review

- [ ] `acceptance.sql` ที่เกี่ยวข้องผ่าน และถ้า task นี้เพิ่มกฎใหม่ ได้เพิ่มข้อใหม่เข้าไปแล้ว
- [ ] มี unit test และ integration test ทั้งเส้นทางสำเร็จและเส้นทางที่ต้องถูกปฏิเสธ
- [ ] `openapi.yaml` อัปเดตแล้วและ validate ผ่าน
- [ ] ถ้าแตะเงินหรือแต้ม มีการตรวจข้ามภาษาของสูตรนั้น
- [ ] idempotency เป็นสเตตเมนต์แรกของ transaction และไม่มี `try/catch` ครอบ ตาม `R1`
- [ ] `raw_tx` ลงตารางก่อน broadcast ตาม `R2`
- [ ] ไม่เพิ่มคอลัมน์ที่ `trg_no_secret_columns` ห้าม ตาม `L6`
- [ ] ยอดและจำนวนใช้ `numeric(78,0)` ส่งบน wire เป็น string ตาม `L3`
- [ ] ไม่มี password, OTP, private key หรือค่าที่สื่อถึงความลับ ปรากฏใน log หรือใน response
- [ ] CI เขียวทั้งหมด และมีคนรีวิวอย่างน้อยหนึ่งคน

## รหัสผ่านและการยืนยันตัวตน

- merchant_admin เก็บรหัสผ่านเป็น argon2id เท่านั้น บังคับด้วย CHECK (password_hash LIKE '$argon2id$%') · bcrypt หรือ plaintext เข้าฐานข้อมูลไม่ได้
- ลูกค้าไม่มีรหัสผ่านเลย ยืนยันด้วย OTP เพื่อไม่เปิดช่องทางกู้คืนเพิ่ม
- อีเมลเดียวกันที่พิมพ์ต่างกันสมัครซ้ำไม่ได้ บังคับด้วย uq_admin_email บน email_normalized
- login ที่ล้มเหลวต้องตอบเหมือนกันทุกกรณี ไม่บอกว่าอีเมลมีอยู่หรือรหัสผ่านผิด
- มี login_attempt login_lockout และ phone_throttle ครบ ทุกเส้นทางที่เดาได้ต้องมีเพดาน

## ความลับและกุญแจ

- ตาราง wallet ไม่มีคอลัมน์ private key secret mnemonic seed หรือ cipher · trg_no_secret_columns ปฏิเสธที่ชั้น DDL ทุกตาราง
- OTP เก็บเป็น HMAC-SHA256(pepper, challenge_id || ':' || code) โดย pepper อยู่ใน KMS ตารางเก็บแค่ pepper_ref
- ไม่คืนค่า OTP ใน response ไม่ว่ากรณีใด และคำตอบของ request OTP เหมือนกันทุกกรณี
- secret ของ webhook endpoint ไม่อยู่ในฐานข้อมูล · ลายเซ็นใส่ timestamp เพื่อกัน replay
- การเซ็น tx เกิดที่ KMS เท่านั้น ระบบไม่เคยถือ key ที่ถอดรหัสได้

## ความถูกต้องของข้อมูลและการกดซ้ำ

- ทุก endpoint ที่เปลี่ยนสถานะรับ Idempotency-Key และเป็นสเตตเมนต์แรกของ transaction
- fingerprint ของ idempotency ห้ามใช้ salt secret หรือ HMAC ต้องเป็น hash ที่คำนวณซ้ำได้
- ของชิ้นเดียวกันจองซ้อนไม่ได้ บังคับด้วย partial unique index ไม่ใช่ SELECT มาเช็คก่อน
- ยอดที่บวกกันได้ใช้ advisory lock ต่อบัญชี เข้าคิวกันแทนการล็อกทั้งตาราง
- กฎที่มีความหมายเป็นชุด ตรวจด้วย deferred constraint trigger ตอน COMMIT
- ledger_entry ต้องรวมกันได้ศูนย์ต่อหนึ่ง operation และยอดคงเหลือต้องเท่ากับผลรวม ledger ของบัญชีนั้น
- ยอดคงเหลือไม่มี setter จะเพิ่มยอดต้องเขียน ledger คู่กัน ไม่งั้นไม่ commit

## การทำงานบน chain

- raw_tx ต้องอยู่ในตารางก่อน broadcast บังคับด้วย ck_rawtx_before_broadcast
- nonce ของ signer ตัวหนึ่งใช้ซ้ำไม่ได้ บังคับด้วย uq_signer_nonce
- indexer รัน instance เดียว และ cursor ขยับใน transaction เดียวกับ chain_event
- reorg ตรวจด้วย hash ไม่ใช่นับความลึก · สายโซ่ที่ขาดเก็บลงฐานข้อมูลไม่ได้
- status ของ operation ไม่เดินหน้าทางเดียว client ต้องใช้ eventSeq เป็นตัวเทียบ

## การทดสอบที่ต้องมีก่อนขึ้นจริง

- รวม acceptance.sql ทั้ง 14 ชุดให้รันบน schema เดียวแล้วผ่านครบ 366 ข้อ
- unit test ของทุก service ที่มีเงื่อนไข ยังไม่มีเลยในชุดนี้
- integration test ยิงผ่าน HTTP จริงเพื่อยืนยันว่า error จาก trigger ถูกแปลงเป็นรหัสที่ถูกต้อง
- e2e เดิน journey จนจบบน testnet และรันใน CI ทุกคืน
- ตรวจข้ามภาษาสำหรับทุกสูตรที่อยู่ทั้งในโค้ดและในฐานข้อมูล
