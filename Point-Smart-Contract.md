# Point smart contract · A / B / C / D

contract ของแต้มมีอยู่จริงแล้ว ไม่ต้องเขียนเอง หน้านี้คือสิ่งที่ทีม backend ต้องรู้ก่อนต่อของ

> **ต้องตัดสินก่อนอย่างอื่น** เลือกกติกา A B C D — ตั้งได้ **ครั้งเดียวต่อ token** เปลี่ยนทีหลังต้องสร้าง token ใหม่
> งาน [BE-0214](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0214) · เอกสารให้ฝ่ายธุรกิจเลือกอยู่ที่ `reference/point-contract/CHOOSE-BUSINESS.md`

| | |
|---|---|
| ของที่ได้รับ | `NewPointToken` · Factory v3 · `abi/NewPointToken.json` |
| ผลทดสอบที่บันทึกมา | **128 passing** · 14 ต.ค. 2026 |
| source SHA-256 | `1c7eda0949f950de6097b05f07b7ce0b275b3fe98d073c874c6e6d50e017e719` |
| `decimals` | **18** · 1 แต้ม = 10^18 base unit |
| deployment | direct ไม่ใช่ proxy · แก้ source แล้วไม่เปลี่ยน address เดิม |
| ตรวจรับแล้วหรือยัง | **ยัง** · [BE-0215](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0215) |

---

## สี่กติกา เทียบกัน

| หัวข้อ | A | B | C | D |
|---|---|---|---|---|
| Business ID | 1 | 2 | 3 | 4 |
| ตั้งอายุเมื่อไหร่ | ตอน configure ครั้งเดียว | ตอนออกแต้มแต่ละล็อต | ตอนออกแต้มแต่ละล็อต | ตอนแจกแต่ละครั้ง |
| ออกแต้มด้วย | `mint` | `mintLot` | `mintLot` | `mintInventory` แล้ว `sendToCustomer` |
| ตัดยอดเวลาโอน | วันร่วม | FEFO | FEFO | FEFO |
| เลือกล็อตเอง | ไม่มี | ไม่ได้ | ได้ | ได้ถ้า policy = USER_SELECT |
| ผู้รับต้องอนุญาตก่อน | ไม่ต้อง | ต้อง | ต้อง | ต้อง |
| ที่ `expireDate` พอดี | ยัง Active | ยัง Active | ยัง Active | **หมดอายุแล้ว** |
| หมดอายุแล้วลด supply | ไม่ลด | ไม่ลด | ไม่ลด | ไม่ลด |

**FEFO** = First Expiring First Out · ตัดล็อตที่หมดอายุก่อน ถ้าวันเท่ากันใช้ `lotId` ที่น้อยกว่า
**ต่างจาก FIFO ที่แผนเดิมออกแบบไว้** ซึ่งตัดตามลำดับที่ได้รับ สองอันนี้ให้ยอดคงเหลือต่างกันจริง

ตัวอย่างที่ทำให้เห็นความต่างระหว่างกติกา คนรับแต้ม 5 ต.ค. กับคนรับ 20 ธ.ค.

| | คนรับ 5 ต.ค. | คนรับ 20 ธ.ค. |
|---|---|---|
| A ตั้งไว้ 31 ธ.ค. | ได้ 87 วัน | **ได้ 11 วัน** |
| D 60 วันนับจากรับ | ได้ 60 วัน | **ได้ 60 วัน** |

---

## วงจรชีวิตของ token

```
Draft  ──deployPointToken──▶  ยังไม่มี business ยังไม่มีวัน · เตรียม inventory และ role ได้
  │
  └─configureBusiness──────▶  Configured  · ครั้งเดียว ย้อนไม่ได้
```

`Pending / Active / Expired` เป็นสถานะของ **แต้ม** คนละเรื่องกับ `Draft / Configured` ของโปรแกรม

### สร้าง token

```mermaid
sequenceDiagram
autonumber
actor O as Owner
participant App as Admin app
participant F as Point Factory
participant T as Point Token
participant R as Chain RPC
O->>App: ตั้งชื่อ Point และ symbol
App->>F: deployPointToken(name, symbol) ด้วย Factory owner
F->>T: สร้าง Point แบบ Draft
F-->>App: transaction hash
App->>R: รอ receipt และตรวจ TokenDeployed
R-->>App: token address ที่ยืนยันแล้ว
O->>App: ตั้งวันเริ่มและวันหมดอายุร่วมกันของ Point
App->>T: configureBusiness(A, abi.encode(startDate, expireDate)) ด้วย Token owner
T->>T: ตรวจ Draft และตั้ง business ได้ครั้งเดียว
App->>R: รอ configuration receipt
R-->>App: Configured
O->>App: เตรียม inventory ให้ Marketer เช่น 1000 แต้ม
App->>T: mintInventory(Marketer, 1000, issueId)
T->>T: เพิ่ม claim และเก็บแต้มจริงใน escrow
App->>R: รอ inventory receipt
App-->>O: สร้างและตั้งค่า Point พร้อมส่งแต้ม
Note over O,T: inventory ยังไม่ใช่ยอดแต้มที่ลูกค้าใช้ได้
```

### แจกแต้ม · แบบ A กับแบบ D ต่างกันตรงไหน

A ใช้วันร่วมที่ตั้งไว้แล้ว ส่ง config ว่าง

```mermaid
sequenceDiagram
autonumber
actor M as Marketer
participant App as App ส่งแต้ม
participant T as Point Token
participant R as Chain RPC
actor C as Customer
M->>App: เลือกผู้รับและจำนวน ใช้วันของ Point เดิม
M->>App: ยืนยันส่ง Point
App->>App: ตรวจสิทธิ์ผู้ส่งและผูก stable deliveryId
Note over App,T: ใช้ Token owner signer ส่งจาก inventory ของ Marketer
App->>T: sendToCustomer(Marketer, Customer, amount, deliveryConfig, deliveryId)
Note over App,T: deliveryConfig = emptyConfig
T->>T: ตรวจ Configured สิทธิ์ inventory และ deliveryId
T->>T: ใช้วันเริ่มและวันหมดอายุที่ตั้งไว้
T->>T: ก่อนวันเริ่มเป็น Pending หลังวันหมดอายุส่งไม่ได้
T->>T: หัก inventory และเพิ่มแต้มให้ Customer
Note over T,C: inventory 1000 เป็น 900 ลูกค้าได้รับ 100 และ supply คงเดิม
App->>R: รอ receipt ตรวจ status และ CustomerDelivered
R-->>App: ยืนยันผลรายการและ lotId
App->>T: อ่านยอดใช้ได้และวันที่ของ Point
T-->>App: ยอดและวันเริ่มกับวันหมดอายุจริง
App-->>M: ส่งสำเร็จ
App-->>C: แสดงแต้มที่ได้รับและวันใช้งาน
Note over App,T: หาก revert ยอดทั้งหมดคงเดิม ตรวจ receipt เดิมก่อน retry
```

D ส่ง `duration` แล้วเริ่มนับอายุตอน transaction สำเร็จ

```mermaid
sequenceDiagram
autonumber
actor M as Marketer
participant App as App ส่งแต้ม
participant T as Point Token
participant R as Chain RPC
actor C as Customer
M->>App: เลือกผู้รับ จำนวน และตั้งอายุครั้งนี้ เช่น 60 วัน
App->>App: แปลง 60 วันเป็น duration = 60 x 24 x 3600 วินาที
App-->>M: แสดงผู้รับ จำนวน และอายุก่อนยืนยัน
M->>App: ยืนยันส่ง Point
App->>App: ตรวจสิทธิ์ผู้ส่งและผูก stable deliveryId
Note over App,T: Marketer ที่ได้รับสิทธิ์ลงนาม ใช้ inventory ของตัวเอง
App->>T: sendToCustomer(Marketer, Customer, amount, deliveryConfig, deliveryId)
Note over App,T: deliveryConfig = abi.encode(duration)
T->>T: ตรวจ Configured สิทธิ์ inventory และ deliveryId
T->>T: ตรวจ duration > 0
T->>T: startDate = block.timestamp ตอน execute
T->>T: expireDate = startDate + duration
T->>T: หัก inventory และเพิ่มแต้มให้ Customer
Note over T,C: inventory 1000 เป็น 900 ลูกค้าได้รับ 100 และ supply คงเดิม
App->>R: รอ receipt ตรวจ status และ CustomerDelivered
R-->>App: ยืนยันผลรายการและ lotId
App->>T: อ่านยอดใช้ได้และวันของล็อต
T-->>App: ยอดและวันเริ่มกับวันหมดอายุจริง
App-->>M: ส่งสำเร็จ
App-->>C: แสดงแต้มที่ได้รับและวันใช้งาน
Note over M,C: ครั้งถัดไปตั้งอายุใหม่ได้ โดยไม่แก้ล็อตเดิม
Note over T,C: โอนต่อไม่เริ่มอายุใหม่ และใช้ไม่ได้เมื่อถึง expireDate
Note over App,T: หาก revert ยอดทั้งหมดคงเดิม ตรวจ receipt เดิมก่อน retry
```

---

## ยอดสามตัวที่ห้ามสับสน

| query | คืออะไร | เอาไปทำอะไร |
|---|---|---|
| `balanceOf(account)` | ledger ทั้งหมด **รวมยอดหมดอายุ** | อย่าเอาไปโชว์ลูกค้า |
| `availableBalanceOf(account)` | เฉพาะ Active ที่โอนได้ | **ตัวนี้คือยอดที่โชว์** |
| `inventoryBalanceOf(account)` | ยอดรอแจกในคลัง | ฝั่งร้าน ไม่ใช่ฝั่งลูกค้า |

`balanceOf(address ของ token เอง)` คือ escrow ของคลัง · `totalSupply()` รวมทั้ง escrow และ ledger

**`walletLotIds` ไม่ใช่ประวัติ** เป็น working index ที่มีขอบเขต 256 entries และอาจมี Expired
ที่ยังไม่ prune ค้างอยู่ ประวัติจริงเป็นหน้าที่ของฐานข้อมูลเรา

---

## ข้อจำกัดที่ต้องออกแบบรอบ

| ข้อ | รายละเอียด | งานที่รับมือ |
|---|---|---|
| **256 ล็อตต่อกระเป๋า** | เกินแล้วรับล็อตใหม่ไม่ได้ · `WalletLotLimit` · Pending นับรวม | [BE-0518](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0518) |
| **ผู้รับต้องอนุญาตก่อน** | B/C/D · `allowSender` คนละเรื่องกับ `approve` | [BE-0515](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0515) |
| **คลังแยกจากกระเป๋า** | แจกแล้ว supply ไม่เปลี่ยน · คืนแต้มไม่กลับเข้าคลัง | [BE-0513](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0513) |
| **contract ไม่ออกคูปอง** | `burn` / `redeemFEFO` ตัดแต้มอย่างเดียว ระบบต้องออกคูปองต่อเอง | [BE-0519](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0519) |
| **decimals 18** | ต้องตกลงว่าแต้มเศษส่วนมีจริงไหม | [BE-0592](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0592) |
| **ตัดยอดใช้ FEFO เสมอ** | C/D USER_SELECT เลือกล็อตได้เฉพาะตอนโอน ตอนซื้อคูปองยังตัด FEFO | [BE-0519](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0519) |
| **ไม่ burn ตอนหมดอายุ** | ไม่ต้องมี cron · ตรงกับที่ FEAT-06 ออกแบบไว้ | — |

---

## กันทำซ้ำ · operationId

contract มีกลไกของตัวเอง ใช้ `caller + operationId` และผูก selector กับ payload ทั้งหมด

| สถานการณ์ | contract ตอบ |
|---|---|
| id เดิม payload เดิม ที่เคยสำเร็จ | `AlreadyProcessed` |
| id เดิม payload หรือ action ต่าง | `OperationConflict` |
| id เดิม คนละ caller | เป็นคนละรายการ ทำได้ปกติ |

**contract ไม่คืนผลลัพธ์ที่ cache ไว้** ต่างจาก `idempotency_key` ของเราที่เก็บ `response_body`
ได้ `AlreadyProcessed` แล้วยังต้องไปอ่าน receipt เดิมเองอยู่ดี

**กับดัก** — error ของสิทธิ์มาก่อนการตรวจ id ถ้าถูกถอนสิทธิ์ระหว่าง retry จะได้
`OwnableUnauthorizedAccount` หรือ `SenderNotAllowed` แทน สรุปจาก error อย่างเดียวไม่ได้

id ที่ใช้ `issueId` ตอน mint · `deliveryId` ตอนแจก · `transferId` ตอนโอน custom ·
`redemptionId` ตอนตัดยอด · งาน [BE-0516](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0516)

**`transfer` / `transferFrom` มาตรฐานไม่มี operationId** กันซ้ำที่ชั้น contract ไม่ได้

---

## ฟังก์ชันที่เปลี่ยนยอดและสิทธิ์

| Function | ใครเรียก | เงื่อนไข |
|---|---|---|
| `configureBusiness(business, config)` | Owner | Draft เท่านั้น · ครั้งเดียว |
| `setMarketer(account, allowed)` | Owner | มีผลกับ direct delivery เฉพาะ D |
| `mintInventory(account, value, issueId)` | Owner | Draft หรือ Configured · supply เพิ่ม |
| `mint(to, value, issueId)` | Owner | **A เท่านั้น** |
| `mintLot(to, value, start, expiry, issueId)` | Owner | **B/C เท่านั้น** |
| `sendToCustomer(inv, customer, value, config, deliveryId)` | Owner หรือ D Marketer | ย้าย escrow · supply ไม่เปลี่ยน |
| `allowSender(sender, allowed)` | **ผู้รับ** | ไม่ใช่ ERC20 approve |
| `transfer` · `transferFrom` | เจ้าของยอด · spender | A ใช้วันร่วม · B/C/D ใช้ FEFO · ไม่มี operationId |
| `transferFEFO(to, value, transferId)` | เจ้าของยอด | ห้ามจำนวนศูนย์ ห้ามส่งให้ตัวเอง |
| `transferLots(to, allocations, transferId)` | เจ้าของยอด | **C หรือ D USER_SELECT เท่านั้น** · allocations เรียง lotId ไม่ซ้ำ |
| `burn(from, value, redemptionId)` | Owner | ตัดเฉพาะ Active · ลด supply |
| `redeemFEFO(from, value, redemptionId)` | Owner | กลไกเดียวกับ burn |

---

## config ที่ส่งจริง

| Operation | Business | ABI encoding | ขนาด |
|---|---|---|---|
| `configureBusiness` | A | `uint256 startDate, uint256 expireDate` | 64 bytes |
| `configureBusiness` | B | `uint8 policy = 0` | 32 bytes |
| `configureBusiness` | C | `uint8 policy = 1` | 32 bytes |
| `configureBusiness` | D | `uint8 policy = 0` หรือ `1` | 32 bytes |
| `sendToCustomer` | A | ว่าง `0x` | 0 bytes |
| `sendToCustomer` | B/C | `uint256 startDate, uint256 expireDate` | 64 bytes |
| `sendToCustomer` | D | `uint256 durationSeconds` | 32 bytes |

วันเป็น Unix seconds · A และ B/C ต้องมี `startDate < expireDate` และ expiry หลังเวลาที่ execute
D ต้อง duration มากกว่าศูนย์ · บวกแล้ว overflow จะ revert ด้วย arithmetic panic

---

## Event ที่ indexer ต้องอ่าน

| Event | Parameters |
|---|---|
| `TokenDeployed` (Factory) | `tokenAddress, name, symbol, deployer` |
| `BusinessConfigured` | `uint8 business indexed, bytes config` |
| `InventoryMinted` | `account indexed, value, issueId indexed` |
| `CustomerMinted` | `account indexed, value, issueId indexed` |
| `CustomerDelivered` | `inventoryAccount indexed, customer indexed, value, lotId, deliveryId indexed` |
| `LotCreated` | `lotId indexed, startDate, expireDate` |
| `LotMinted` | `account indexed, lotId indexed, value, issueId indexed` |
| `LotTransferred` | `from indexed, to indexed, lotId indexed, value` |
| `LotRedeemed` | `account indexed, lotId indexed, value` |
| `CustomerRedeemed` | `account indexed, value, redemptionId indexed` |
| `MarketerPermissionUpdated` | `marketer indexed, allowed` |
| `SenderPermission` | `recipient indexed, sender indexed, allowed` |
| `Transfer` · `Approval` · `OwnershipTransferred` | ERC20 / Ownable มาตรฐาน |

เวลาของ D ต้องอ่านจาก block ของ receipt ร่วมกับ `getLotDates` ไม่ใช่เดาจากเวลาที่ส่ง

---

## Error ที่ต้องแปลงเป็นข้อความคน

| กลุ่ม | Error |
|---|---|
| สถานะโปรแกรม | `NotConfigured` · `AlreadyConfigured` · `InvalidBusiness` · `InvalidConfiguration` · `UnsupportedBusiness` |
| ยอดไม่พอ | `InsufficientAvailableBalance` · `InsufficientInventory` · `ERC20InsufficientBalance` · `ERC20InsufficientAllowance` |
| วันและล็อต | `InvalidDateRange` · `InvalidLot` · `PointExpired` · `PointNotStarted` · `WalletLotLimit` · `InvalidAllocations` · `ManualSelectionDisabled` |
| สิทธิ์ | `OwnableUnauthorizedAccount` · `SenderNotAllowed` · `InventorySourceNotAllowed` |
| กันซ้ำ | `AlreadyProcessed` · `OperationConflict` |
| ค่าไม่ถูกต้อง | `InvalidAccount` · `InvalidAmount` · `ERC20Invalid*` |

**ห้ามปล่อย error ดิบออก API** ทุกตัวต้องมีรหัสและข้อความที่บอกว่าต้องทำอะไรต่อ

---

## งานที่เกี่ยวข้อง

| Sprint | งาน |
|---|---|
| 2 | [BE-0214](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0214) เลือก A/B/C/D · [BE-0592](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0592) decimals |
| 3 | [BE-0215](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0215) ตรวจรับ contract |
| 4 | [BE-0216](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0216) deploy · [BE-0217](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0217) configureBusiness |
| 7 | [BE-0512](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0512) ปรับโมเดลแต้ม · [BE-0513](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0513) คลัง · [BE-0514](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0514) Marketer · [BE-0515](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0515) allowSender · [BE-0516](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0516) operationId · [BE-0518](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0518) เพดาน 256 |
| 8 | [BE-0517](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0517) กระทบยอด · [BE-0593](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0593) นโยบายคืนแต้ม |
| 15 | [BE-0519](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0519) ตัดแต้มซื้อคูปอง |

## ที่มา

`reference/point-contract/point-smart-contract.html` · ตรวจจากบอร์ด Miro live เมื่อ 14 ต.ค. 2026
ภาพ sequence ทั้งแปดในเอกสารต้นทางเรนเดอร์จาก Mermaid source ของ Miro โดยตรง

เอกสารต้นทางระบุเองว่า **ไม่ได้รันชุด 128 เคสซ้ำ** และ **ไม่ได้ deploy ขึ้น chain** ในรอบที่ทำเอกสาร
ตัวเลขทดสอบเป็นผลของรอบก่อนหน้าที่บันทึกไว้ — นี่คือเหตุผลที่ต้องมี [BE-0215](https://github.com/najaroenx/blockchain-reward-platform/issues?q=BE-0215)
