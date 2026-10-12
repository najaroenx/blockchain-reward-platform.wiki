# ข้อเท็จจริงจากระบบเดิม · ใครปิดข้อไหน

สิบสามข้อนี้อ่านจาก source ของระบบเดิมจริง ไม่ใช่การคาดเดา
ตารางนี้คือเหตุผลที่แต่ละ pack มีกฎที่มันมี ถ้าใครเสนอให้ตัดกฎข้อไหนออก ให้กลับมาดูว่ามันปิดข้อไหนอยู่

| ข้อ | ไฟล์ในระบบเดิม | สิ่งที่พบ | ปิดที่ |
|---|---|---|---|
| F1 | redeemVoucher.handler.ts | อ่าน isUsed บรรทัด 45 · burn บรรทัด 321 · เขียน isUsed บรรทัด 328 → ช่องให้ request ที่สองอ่านค่าเดิม | 110510 |
| F2 | redeemVoucher.handler.ts | ไฟล์ 1147 บรรทัด · grep FOR UPDATE = 0 ครั้ง · grep idempot = 0 ครั้ง | 1103 |
| F3 | Coupon.json · blockchain.service.ts | contract.redeem(typeId, amount) — burn ตามประเภทและจำนวน chain ไม่รู้ว่า code ไหนถูกใช้ | 0711 |
| F4 | blockchain.service.ts | autoMintIfNeeded เสก THB ด้วย admin key เมื่อยอดไม่พอ | 1012 |
| F5 | delistMarketplaceListing.handler.ts | หา listing ไม่เจอแล้วเซ็ต ownerId = merchantId เอง → ข้ามการตรวจความเป็นเจ้าของ | 0908 |
| F6 | createOTP.handler.ts | คืนค่า OTP กลับมาใน response พร้อมคอมเมนต์ // For testing purposes | 02 |
| F7 | templink.controller.ts | endpoint send-otp เขียนทับเบอร์โทรด้วยค่าจาก body | 02 |
| F8 | Vault.json · blockchain.service.ts | มี lockFunds releaseFundsPartial returnFunds ครบ · grep ทั้ง repo ไม่เจอผู้เรียกเลย | 1012 |
| F9 | external-coupon.controller.ts | endpoint redeem เป็น @Public() ไม่มี auth guard | 0311 |
| F10 | redeemVoucher.handler.ts | ระบบถอดรหัส private key ของลูกค้าเองเพื่อเซ็น | 0201 |
| F11 | external-coupon.controller.ts | มี path /redeem-ais แยกอีกเส้นสำหรับพาร์ทเนอร์ | 1103 |
| F12 | auth.service.ts | bcrypt(password,10) · Wallet.createRandom() · encryptKey สองครั้ง · เก็บ AES string ลง DB · คืน 201 ไม่มี token | 020103 |
| F13 | schema.prisma | ตาราง wallet เก็บ key ที่เข้ารหัสด้วย AES ไว้ในฐานข้อมูล | 0201 |

## ข้อที่ล็อกแล้ว

| ข้อ | เนื้อหา | บังคับที่ |
|---|---|---|
| L1 | deploy contract ใหม่ทั้งหมด ไม่ reuse ของเดิม | ทุก pack |
| L2 | api / worker / indexer เป็นคนละ process ตั้งแต่วันแรก | 1314 |
| L3 | numeric(78,0) base units ทั้งระบบ · ส่งบน wire เป็น string | 0405061012 |
| L4 | ไม่ migrate ข้อมูลจากระบบเดิมเลย · ลูกค้าเริ่มจากศูนย์ | ไม่มี pack ไหนต้องรองรับ |
| L5 | ระบบใหม่ใช้ signer address ของตัวเอง ไม่งั้น nonce ชนกัน | 0114 |
| L6 | ตาราง wallet ไม่มีคอลัมน์ private key ไม่มีวันมี | 0201 |
| L7 | idempotency fingerprint ห้ามใช้ salt / secret / HMAC | 021213 |
| L8 | indexer รัน instance เดียว · cursor ขยับใน transaction เดียวกับ chain_event | 14 |

ดูคำอธิบายแบบยาวที่ [สถาปัตยกรรม](Architecture)
