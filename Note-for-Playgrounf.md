# LAAM Express — Database Playground: FR & Test Case Guide

> **For GitHub Wiki | Source-grounded study document**  
> Scope: `feature/database-mock`, `server/playground/scenarios.js`, `catalog.js`, `router.js` และ Sprint 1–2 Integration Tests (`server/test/us1-us3.integration.test.js`).  
> Language: คำอธิบายภาษาไทย พร้อมคำศัพท์เทคนิค / ข้อความ Expected ภาษาอังกฤษตาม Source Code.

## 1. จุดประสงค์และขอบเขตของเอกสาร

เอกสารนี้ใช้เพื่ออ่านและอธิบาย **FR-01–FR-10** และ **Prepared Test Cases ทั้ง 33 รายการ**: `TC-01`–`TC-32` บวก `TC-02A` (นับเป็น 33 เพราะเลข `TC-02A` เป็นรายการเพิ่มอีกหนึ่ง) ครอบคลุม General Database Tests ที่ `fr=null` ด้วย

**หลักการสำคัญ:** การมีโค้ด Test Case ไม่ได้ยืนยันว่าทุกครั้งที่รันจะ PASS; ผลจริงขึ้นกับ Schema, Privileges, Seed Data และ Environment ในเครื่องที่กำลังทดสอบ เอกสารนี้อธิบาย *สิ่งที่โค้ดทำและเงื่อนไขที่ตรวจ* ไม่ใช่ Execution Log ใหม่จากเครื่องของผู้ใช้

### 1.1 เส้นทางการทำงาน

```text
Browser: Database Playground
  → Express: POST /api/playground/run/:testId
  → Verify local request and Playground token
  → PostgreSQL client + BEGIN transaction
  → scenarios.js: fixed, parameterized SQL test logic
  → Compare expected / observed, assign verdict
  → ROLLBACK in finally (even on test error, if possible)
  → JSON: verdict, operation, source, transaction, evidence
```

### 1.2 การอ่าน Execution Result & Evidence

| Key | ความหมายและวิธีตีความ |
|---|---|
| `testId`, `fr`, `name`, `kind` | Test ID / FR Mapping / ชื่อ Test / ประเภท เช่น `query`, `integrity`, `trigger`, `permission` |
| `coverage` | `direct` พิสูจน์พฤติกรรมตรงประเด็น; `supporting` เป็นหลักฐานประกอบ; `limited` มีข้อจำกัดสำคัญ |
| `verdict` | `PASS` เมื่อโค้ดตรวจผ่าน, `ERROR` เมื่อรัน/ตรวจล้มเหลว, `NOT_IMPLEMENTED` เมื่อระบุว่ายังไม่มีกลไกบังคับใช้ |
| `operation` | `SUCCEEDED` คือ Operation สำเร็จ; `DENIED` คือ Database ปฏิเสธตามกรณีทดสอบ; `ERROR`, `NOT_IMPLEMENTED` ตามกรณี |
| `source` | `ACTUAL_POSTGRESQL`: Backend ใช้ PostgreSQL จริง ไม่ใช่การ Hardcode ผลใน Browser |
| `transaction` | `ROLLED_BACK`: Backend รายงานว่าจบด้วย Rollback; แนะนำดู `verdict`/`rollbackError` ร่วมด้วย |
| `durationMs`, `timestamp`, `executionId` | เวลาที่ใช้, เวลาทดสอบ และ ID สำหรับการตามรอย |
| `evidence.expected` | เงื่อนไขที่ Test คาดหวังจาก Source Code |
| `evidence.observed` | ข้อมูลจริง/SQLSTATE/Constraint หรือ Rows ที่ Test อ่านได้ใน Transaction |
| `evidence.note` | ข้อจำกัดหรือคำเตือน เช่น SQL scope ไม่ใช่ authenticated API |
| `evidence.error` | ข้อผิดพลาดเมื่อ `verdict=ERROR` |

**จำไว้:** `PASS | DENIED` เป็นผลที่ถูกต้องสำหรับ Negative Test เมื่อฐานข้อมูล *ปฏิเสธ* สิ่งผิดกฎตาม Expected; `PASS | SUCCEEDED` อาจหมายถึงข้อมูลถูกอัปเดต *ชั่วคราวใน Transaction* ก่อน Rollback

### 1.3 Helpers สำคัญใน `scenarios.js` (อ่านพอเข้าใจการทดสอบ)

- `add(id, fr, name, kind, run, coverage='direct')` — ลงทะเบียน Test Case ใน `cases[]`; เป็นข้อมูลที่ Playground ใช้สร้างปุ่ม
- `q(c, sql, args)` — เรียก `c.query(sql,args)` เพื่อ Execute Parameterized SQL ด้วย PostgreSQL Client ของ Transaction
- `rows(c,...)` — ส่งกลับ `result.rows` ทั้งหมด; `first(c,...)` — ส่งกลับ Row แรกหรือ `null`
- `sample(c)` — อ่าน Parcel ตัวอย่าง 1 Row ด้วย JOIN `parcel` + `orders` โดยเรียง `parcel_id`; **ไม่ได้การันตีว่าเป็น `LAAM001` ทุก Environment**
- `ensure(condition,message)` — ถ้า Condition เป็นเท็จจะ `throw Error` ส่งผลให้ Test กลายเป็น `ERROR`
- `fallback(value,message)` — ยืนยันว่ามี Fixture ที่ใช้ทดสอบ ไม่พบแล้วโยน Error
- `reject(c,sql,args,{code,match})` — สร้าง SAVEPOINT → รัน Operation ที่ควรถูกปฏิเสธ → Rollback to SAVEPOINT → ตรวจ SQLSTATE (`code`) หรือ Error Message (`match`) → คืน `observed` เป็น `{sqlstate,constraint,message,rejected:true}` หากตรงตามที่คาด
- `router.js` สร้าง Transaction ด้วย `BEGIN` และทำ `ROLLBACK` ใน `finally` หลังทดสอบ (รวมถึงกรณีใช้ `reject()` ที่ Rollback เฉพาะ Savepoint ระหว่างทาง)

```js
// รูปแบบโค้ดสำหรับ negative test (ย่อจาก helper)
await q(c, 'SAVEPOINT expected_rejection');
// Try invalid SQL, catch PostgreSQL error
await q(c, 'ROLLBACK TO SAVEPOINT expected_rejection');
// Validate SQLSTATE or message and return rejection evidence
```

### 1.4 ตัวอย่างการตีความ JSON ที่อาจปรากฏ

```json
{
  "testId": "TC-02A",
  "fr": "FR-01",
  "verdict": "PASS",
  "operation": "DENIED",
  "source": "ACTUAL_POSTGRESQL",
  "transaction": "ROLLED_BACK",
  "evidence": {
    "observed": {
      "sqlstate": "23505",
      "constraint": "parcel_tracking_number_key",
      "rejected": true
    },
    "expected": "tracking_number UNIQUE violation"
  }
}
```

นี่เป็น **ตัวอย่างโครงสร้าง** ไม่ใช่ผลที่ดึงจากเครื่องของคุณจริง; ถ้า `constraint` ตรงกับ tracking_number และ `sqlstate=23505` แสดงว่าฐานข้อมูลปฏิเสธค่าซ้ำด้วย Unique Constraint ถูกตัว

### 1.5 SQLSTATE ที่ใช้บ่อย

| SQLSTATE | ความหมาย | Test Case ตัวอย่าง |
|---|---|---|
| `23505` | UNIQUE Violation | TC-02 / TC-02A |
| `23514` | CHECK Violation | TC-03 / TC-05 / TC-06 / TC-09 / TC-32 |
| `23503` | FOREIGN KEY Violation | TC-11 |
| `P0001` (อาจพบ) | PL/pgSQL Raise Exception ทั่วไป | Trigger-based rejects ที่ตรวจ `message` แทนระบุ code |

---

## 2. FR → BR และ Test Case Index

| FR | Functional Requirement | Related BR | Mapped TC |
|---|---|---|---|
| FR-01 | Track a parcel using its tracking number | BR-02, BR-07, BR-08 | TC-02, TC-02A, TC-13, TC-14 |
| FR-02 | View scheduled pickup appointments | BR-05 | TC-05, TC-15, TC-16 |
| FR-03 | Access contact details for assigned deliveries or pickups | BR-17 | TC-10, TC-17, TC-18 |
| FR-04 | Update parcel delivery status | BR-07, BR-08 | TC-07, TC-08, TC-19 |
| FR-05 | Confirm successful delivery | BR-09 | TC-06, TC-20 |
| FR-06 | Validate special parcel services | BR-04 | TC-04, TC-12, TC-21 |
| FR-07 | Manage COD transactions | BR-11, BR-12, BR-13 | TC-09, TC-22, TC-23, TC-24, TC-25 |
| FR-08 | Apply coupon discounts | BR-14, BR-15 | TC-26, TC-27, TC-28 |
| FR-09 | View employees working at each branch | BR-17 | TC-29, TC-30 |
| FR-10 | Record parcel payments | BR-03 (indirect) | TC-31, TC-32 |
| General | Table structure and integrity | — | TC-01, TC-03, TC-11 |

> **หมายเหตุ:** บาง TC มี `coverage=supporting` และไม่ได้ตรวจทั้ง Use Case; การ Mapping นี้ใช้ตาม `catalog.js` และ `scenarios.js` ไม่ได้เพิ่มตัวเลข FR เอง

---

## FR-01 — Track a parcel using its tracking number

**Related BR:** BR-02, BR-07, BR-08  
**Actor ตาม Catalog:** Customer  
**Database entities:** `parcel`, `orders`, `parcel_status_history`  

**หลักการทำงาน:** ลูกค้าใส่ Tracking Number และระบบค้นหา parcel พร้อมประวัติสถานะ  
**ขอบเขต:** Playground พิสูจน์ SQL/Constraint/Function เฉพาะส่วนของ FR นี้; การมี Use Case ใน Catalog ไม่ได้แปลว่า Frontend รองรับครบทุกขั้นตอนแล้ว

### TC-02 — Original duplicate tracking + order (ambiguous)

- **Coverage / Kind:** `limited / integrity`
- **Objective:** ทดสอบ Insert Parcel ที่ order_id และ tracking_number ซ้ำพร้อมกัน
- **โค้ดทำงานอย่างไร:** เลือก Fixture ที่จำเป็นด้วย `first()`/`sample()`/`fallback()` จากนั้นให้ `reject()` รัน SQL ผิดกฎภายใต้ SAVEPOINT; ตรวจ Error และคืน Evidence ที่อ่านได้
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
INSERT INTO parcel(order_id,tracking_number,parcel_type) VALUES($1,$2,$3);
```

- **Expected:** UNIQUE rejection; SQLSTATE 23505
- **อ่าน `evidence.observed`:** observed.rejected=true; sqlstate=23505; constraint อาจเป็น parcel_order_id_key
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** PASS พิสูจน์เพียงว่าเกิด UNIQUE violation ไม่สามารถยืนยัน tracking number โดยเฉพาะ; ดู TC-02A

### TC-02A — Tracking number UNIQUE independently

- **Coverage / Kind:** `direct / integrity`
- **Objective:** แก้ tracking_number ของ Parcel ที่สองให้ซ้ำกับ Parcel แรก โดยคง order_id ของตัวเอง
- **โค้ดทำงานอย่างไร:** เลือก Fixture ที่จำเป็นด้วย `first()`/`sample()`/`fallback()` จากนั้นให้ `reject()` รัน SQL ผิดกฎภายใต้ SAVEPOINT; ตรวจ Error และคืน Evidence ที่อ่านได้
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE parcel SET tracking_number=$1 WHERE parcel_id=$2;
```

- **Expected:** tracking_number UNIQUE violation; SQLSTATE 23505
- **อ่าน `evidence.observed`:** observed.constraint ต้องมีคำว่า tracking_number; observed.rejected=true
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** ควรใช้เป็นหลักฐาน BR-02 แทน TC-02

### TC-13 — Lookup parcel by tracking number

- **Coverage / Kind:** `direct / query`
- **Objective:** ค้น Parcel จาก tracking number และ JOIN Order เพื่อดึง service_type
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT p.tracking_number,p.current_status,o.service_type FROM parcel p JOIN orders o ON o.order_id=p.order_id WHERE p.tracking_number=$1;
```

- **Expected:** Matches selected tracking number
- **อ่าน `evidence.observed`:** observed.tracking_number ตรงค่า sample; มี current_status, service_type
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** Query เลือกตัวอย่างจาก DB ปัจจุบัน ไม่จำเป็นต้องเป็น LAAM001 เสมอ

### TC-14 — Chronological parcel history

- **Coverage / Kind:** `direct / query`
- **Objective:** ดึงประวัติ Parcel และตรวจว่า timestamp ไม่ย้อนลำดับ
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT h.status,h.timestamp,h.location,h.employee_id FROM parcel_status_history h WHERE h.parcel_id=$1 ORDER BY h.timestamp,h.status_history_id;
```

- **Expected:** Chronological history with status, timestamp, location, employee ID
- **อ่าน `evidence.observed`:** observed เป็น array history อย่างน้อย 1 row และ timestamp เรียงจากเก่าไปใหม่
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** ตัว Playground TC-14 เรียง ascending; Repository ของหน้า Tracking จัดใหม่ไปเก่า จึงไม่ควรสับสน


## FR-02 — View scheduled pickup appointments

**Related BR:** BR-05  
**Actor ตาม Catalog:** Pickup Rider  
**Database entities:** `pickup`, `employee`, `orders`  

**หลักการทำงาน:** ผู้ขับรถรับพัสดุเห็นนัดรับงานตาม employee_id และลำดับวันเวลา  
**ขอบเขต:** Playground พิสูจน์ SQL/Constraint/Function เฉพาะส่วนของ FR นี้; การมี Use Case ใน Catalog ไม่ได้แปลว่า Frontend รองรับครบทุกขั้นตอนแล้ว

### TC-05 — Require inspection before successful pickup

- **Coverage / Kind:** `supporting / constraint`
- **Objective:** ตั้ง pickup_result=Successful ทั้งที่ inspection_status=Pending
- **โค้ดทำงานอย่างไร:** เลือก Fixture ที่จำเป็นด้วย `first()`/`sample()`/`fallback()` จากนั้นให้ `reject()` รัน SQL ผิดกฎภายใต้ SAVEPOINT; ตรวจ Error และคืน Evidence ที่อ่านได้
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE pickup SET inspection_status='Pending',pickup_result='Successful' WHERE pickup_id=$1;
```

- **Expected:** Pickup inspection CHECK rejection; SQLSTATE 23514
- **อ่าน `evidence.observed`:** observed.sqlstate=23514 และ rejected=true
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** Supporting FR-02 เพราะทดสอบคุณภาพการรับงาน ไม่ใช่การแสดงนัดหมายโดยตรง

### TC-15 — View assigned pickup appointments

- **Coverage / Kind:** `direct / query`
- **Objective:** เลือก employee_id ที่มี pickup แล้วดึงนัดหมายเฉพาะพนักงานนั้น
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT pickup_id,employee_id,appointment_date,appointment_time,pickup_result FROM pickup WHERE employee_id=$1 ORDER BY appointment_date,appointment_time;
```

- **Expected:** Only selected employee appointments
- **อ่าน `evidence.observed`:** observed เป็น array มี employee_id เดียวกันและวันเวลาไม่ว่าง
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** เป็น SQL-level schedule test; API token/role ต้องตรวจผ่าน Integration Tests แยก

### TC-16 — Rider with no assignments receives empty schedule

- **Coverage / Kind:** `direct / boundary`
- **Objective:** ค้นหา Pickup ด้วย employee_id ตัวอย่างที่ไม่มีการมอบหมาย
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT pickup_id FROM pickup WHERE employee_id=$1; -- $1=2147483647
```

- **Expected:** Empty array; no error
- **อ่าน `evidence.observed`:** observed=[] และ verdict=PASS
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** พิสูจน์ขอบเขต Query ว่าไม่มีงานคืน empty ไม่ใช่ error; ไม่ได้จำลอง login rider จริง


## FR-03 — Access contact details for assigned deliveries or pickups

**Related BR:** BR-17  
**Actor ตาม Catalog:** Pickup/Delivery Rider  
**Database entities:** `pickup`, `delivery`, `orders`, `parcel`, `employee`  

**หลักการทำงาน:** ผู้ขับรถเห็นข้อมูลติดต่อของงานที่ได้รับมอบหมาย โดย API ต้องตรวจ token, role และ assignment  
**ขอบเขต:** Playground พิสูจน์ SQL/Constraint/Function เฉพาะส่วนของ FR นี้; การมี Use Case ใน Catalog ไม่ได้แปลว่า Frontend รองรับครบทุกขั้นตอนแล้ว

### TC-10 — Basic database role privileges

- **Coverage / Kind:** `supporting / permission`
- **Objective:** ตรวจสิทธิ์ SELECT/UPDATE ของ laam_tracking_reader และ SELECT orders ของ laam_pickup_rider
- **โค้ดทำงานอย่างไร:** อ่านสิทธิ์จาก PostgreSQL Metadata ด้วย `first()` แล้ว `ensure()` ตรวจ Boolean ให้ตรงกับที่คาด
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT has_table_privilege('laam_tracking_reader','parcel','SELECT') AS tracking_select, has_table_privilege('laam_tracking_reader','parcel','UPDATE') AS tracking_update, has_table_privilege('laam_pickup_rider','orders','SELECT') AS rider_orders_select;
```

- **Expected:** tracking_select=true; tracking_update=false; rider_orders_select=false
- **อ่าน `evidence.observed`:** observed มี boolean ทั้งสามค่าและต้องตรงตาม expected
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** เป็นการอ่าน PostgreSQL privilege metadata ไม่ใช่สวมบท login/authorization API

### TC-17 — Assigned rider contact lookup

- **Coverage / Kind:** `direct / query`
- **Objective:** เลือก Pickup+Order ที่มี employee_id และค้น sender_phone ด้วยเงื่อนไข assignment ทั้งสาม ID
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT o.sender_phone AS phone,p.employee_id FROM pickup p JOIN orders o ON o.pickup_id=p.pickup_id WHERE p.employee_id=$1 AND p.pickup_id=$2 AND o.order_id=$3;
```

- **Expected:** Phone retrieved only for assigned task
- **อ่าน `evidence.observed`:** observed.assigned=true; observed.phone="[REDACTED]"; employee_id
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** เบอร์ถูก redact ใน Evidence; SQL scope เท่านั้น ไม่ได้พิสูจน์ HTTP authentication

### TC-18 — Unassigned rider cannot retrieve task contact

- **Coverage / Kind:** `direct / security`
- **Objective:** ใช้ employee_id ที่ไม่ตรงกับ pickup assignment แล้ว Query เบอร์
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT o.sender_phone FROM pickup p JOIN orders o ON o.pickup_id=p.pickup_id WHERE p.employee_id=$1 AND p.pickup_id=$2 AND o.order_id=$3; -- $1=2147483647
```

- **Expected:** Zero rows from assignment-scoped SQL
- **อ่าน `evidence.observed`:** observed.rows=0
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** พิสูจน์ SQL filtering ไม่ใช่แสดงผล HTTP 401/403/404; ดู Sprint US3 Integration Test


## FR-04 — Update parcel delivery status

**Related BR:** BR-07, BR-08  
**Actor ตาม Catalog:** Authorized Employee  
**Database entities:** `parcel`, `parcel_status_history`, `employee`  

**หลักการทำงาน:** ควบคุมลำดับสถานะและบันทึกประวัติให้สอดคล้องกัน  
**ขอบเขต:** Playground พิสูจน์ SQL/Constraint/Function เฉพาะส่วนของ FR นี้; การมี Use Case ใน Catalog ไม่ได้แปลว่า Frontend รองรับครบทุกขั้นตอนแล้ว

### TC-07 — Reject invalid status transition

- **Coverage / Kind:** `direct / trigger`
- **Objective:** เปลี่ยน Order Created ไป Delivered โดยข้ามลำดับ
- **โค้ดทำงานอย่างไร:** เลือก Fixture ที่จำเป็นด้วย `first()`/`sample()`/`fallback()` จากนั้นให้ `reject()` รัน SQL ผิดกฎภายใต้ SAVEPOINT; ตรวจ Error และคืน Evidence ที่อ่านได้
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE parcel SET current_status='Delivered' WHERE parcel_id=$1;
```

- **Expected:** Invalid transition rejected
- **อ่าน `evidence.observed`:** observed.message มี Invalid status transition และ rejected=true
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** Reject ผ่าน Trigger; รหัส SQLSTATE อาจเป็น P0001 ตาม RAISE EXCEPTION ไม่ต้องอ้างว่าเป็น 23514

### TC-08 — Update parcel status and history atomically

- **Coverage / Kind:** `direct / function`
- **Objective:** เลือก Parcel ที่ Order Created; เรียก Function เป็น Picked Up แล้วเปรียบเทียบจำนวน History ก่อน/หลัง
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT update_parcel_status($1,$2,$3,$4); -- tracking, 'Picked Up', 'Nonthaburi Branch', employee_id
```

- **Expected:** Picked Up and exactly one new history row; rolled back
- **อ่าน `evidence.observed`:** observed.beforeHistory=N, current_status=Picked Up, history_count=N+1
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** การตรวจเป็น successful update ระหว่าง transaction แล้ว rollback หลังทดสอบ; ไม่ได้ทดสอบ failed history INSERT หรือ concurrent clients

### TC-19 — Role cannot directly update parcel status

- **Coverage / Kind:** `supporting / permission`
- **Objective:** ตรวจสิทธิ์ UPDATE parcel ของ Tracking Reader
- **โค้ดทำงานอย่างไร:** อ่านสิทธิ์จาก PostgreSQL Metadata ด้วย `first()` แล้ว `ensure()` ตรวจ Boolean ให้ตรงกับที่คาด
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT has_table_privilege('laam_tracking_reader','parcel','UPDATE') AS can_update;
```

- **Expected:** Tracking reader cannot UPDATE parcel
- **อ่าน `evidence.observed`:** observed.can_update=false
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** ทดสอบ privilege metadata ไม่ได้ SET ROLE แล้ว UPDATE จริง


## FR-05 — Confirm successful delivery

**Related BR:** BR-09  
**Actor ตาม Catalog:** Delivery Rider  
**Database entities:** `delivery`, `parcel`  

**หลักการทำงาน:** ยืนยัน Delivered โดยต้องมีหลักฐานและวันที่ส่ง  
**ขอบเขต:** Playground พิสูจน์ SQL/Constraint/Function เฉพาะส่วนของ FR นี้; การมี Use Case ใน Catalog ไม่ได้แปลว่า Frontend รองรับครบทุกขั้นตอนแล้ว

### TC-06 — Delivered requires proof

- **Coverage / Kind:** `direct / constraint`
- **Objective:** พยายามปิดงาน Delivered แต่ proof_of_delivery เป็น NULL
- **โค้ดทำงานอย่างไร:** เลือก Fixture ที่จำเป็นด้วย `first()`/`sample()`/`fallback()` จากนั้นให้ `reject()` รัน SQL ผิดกฎภายใต้ SAVEPOINT; ตรวจ Error และคืน Evidence ที่อ่านได้
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE delivery SET delivery_status='Delivered',delivery_date=now(),proof_of_delivery=NULL WHERE delivery_id=$1;
```

- **Expected:** Proof CHECK rejection; SQLSTATE 23514
- **อ่าน `evidence.observed`:** observed.sqlstate=23514 และ rejected=true
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** ยืนยันเงื่อนไข proof; Schema มีข้อกำหนด delivered_date แยกอีกตัว

### TC-20 — Valid successful delivery with proof

- **Coverage / Kind:** `direct / write`
- **Objective:** อัปเดต Delivery เป็น Delivered พร้อม delivery_date และ proof_of_delivery
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE delivery SET delivery_status='Delivered',delivery_date=now(),proof_of_delivery='DEMO-TEST-SIGNATURE' WHERE delivery_id=$1 RETURNING delivery_id,delivery_status,delivery_date,proof_of_delivery;
```

- **Expected:** Delivered with proof/date; transaction rolled back
- **อ่าน `evidence.observed`:** observed.delivery_status=Delivered; proof_of_delivery มีค่า; delivery_date มีค่า
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** PASS คือรับค่าที่ถูกต้องใน Transaction ไม่ได้เก็บ Delivered ถาวร


## FR-06 — Validate special parcel services

**Related BR:** BR-04  
**Actor ตาม Catalog:** Counter Staff  
**Database entities:** `orders`, `parcel`  

**หลักการทำงาน:** Chilled/Frozen ต้องใช้ Express และป้องกันเปลี่ยน Order เป็น Standard ภายหลัง  
**ขอบเขต:** Playground พิสูจน์ SQL/Constraint/Function เฉพาะส่วนของ FR นี้; การมี Use Case ใน Catalog ไม่ได้แปลว่า Frontend รองรับครบทุกขั้นตอนแล้ว

### TC-04 — Reject Chilled on Standard

- **Coverage / Kind:** `direct / trigger`
- **Objective:** เลือก Parcel ของ Order บริการ Standard แล้วเปลี่ยน Parcel Type เป็น Chilled
- **โค้ดทำงานอย่างไร:** เลือก Fixture ที่จำเป็นด้วย `first()`/`sample()`/`fallback()` จากนั้นให้ `reject()` รัน SQL ผิดกฎภายใต้ SAVEPOINT; ตรวจ Error และคืน Evidence ที่อ่านได้
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE parcel SET parcel_type='Chilled' WHERE parcel_id=$1;
```

- **Expected:** Service trigger rejects invalid combination
- **อ่าน `evidence.observed`:** observed.message มี require Express; rejected=true
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** ยืนยันกรณีไม่ถูกต้องสำหรับ BR-04; ไม่จำเป็นต้องมี SQLSTATE เฉพาะเพราะตรวจข้อความ

### TC-12 — Prevent downgrading Express for Chilled

- **Coverage / Kind:** `direct / trigger`
- **Objective:** เริ่มจาก Order Express; เปลี่ยน Parcel เป็น Chilled แล้วลองลดบริการ Order เป็น Standard
- **โค้ดทำงานอย่างไร:** เลือก Fixture ที่จำเป็นด้วย `first()`/`sample()`/`fallback()` จากนั้นให้ `reject()` รัน SQL ผิดกฎภายใต้ SAVEPOINT; ตรวจ Error และคืน Evidence ที่อ่านได้
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE parcel SET parcel_type='Chilled' WHERE parcel_id=$1;
UPDATE orders SET service_type='Standard' WHERE order_id=$2;
```

- **Expected:** Order service trigger rejects downgrade
- **อ่าน `evidence.observed`:** observed.rejected=true; message มี require Express
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** สอง Operation อยู่ใน Test Transaction เดียว; การ Update เป็น Chilled ก่อนหน้าเป็นการเตรียมเคส

### TC-21 — Accept Chilled + Express combination

- **Coverage / Kind:** `direct / write`
- **Objective:** เลือก Parcel ของ Express Order แล้วเปลี่ยนประเภทเป็น Chilled
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE parcel SET parcel_type='Chilled' WHERE parcel_id=$1 RETURNING parcel_id,parcel_type;
```

- **Expected:** Accepted by trigger; rolled back
- **อ่าน `evidence.observed`:** observed.parcel_type=Chilled
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** Positive counterpart ของ TC-04/TC-12; ยอมรับก่อน rollback


## FR-07 — Manage COD transactions

**Related BR:** BR-11, BR-12, BR-13  
**Actor ตาม Catalog:** Finance Staff  
**Database entities:** `cod`, `orders`, `parcel`, `delivery`  

**หลักการทำงาน:** ตรวจยอดเก็บเงิน COD และ Settlement รวมถึงการยกเลิกเมื่อล้มเหลว  
**ขอบเขต:** Playground พิสูจน์ SQL/Constraint/Function เฉพาะส่วนของ FR นี้; การมี Use Case ใน Catalog ไม่ได้แปลว่า Frontend รองรับครบทุกขั้นตอนแล้ว

### TC-09 — Require COD settlement date

- **Coverage / Kind:** `direct / constraint`
- **Objective:** พยายามตั้ง Settled แต่ settlement_date เป็น NULL
- **โค้ดทำงานอย่างไร:** เลือก Fixture ที่จำเป็นด้วย `first()`/`sample()`/`fallback()` จากนั้นให้ `reject()` รัน SQL ผิดกฎภายใต้ SAVEPOINT; ตรวจ Error และคืน Evidence ที่อ่านได้
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE cod SET settlement_status='Settled',collected_date=now(),settlement_date=NULL,settlement_amount=1 WHERE cod_id=$1;
```

- **Expected:** Settlement CHECK rejection; SQLSTATE 23514
- **อ่าน `evidence.observed`:** observed.sqlstate=23514 และ rejected=true
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** ทดสอบบังคับมีวันที่ Settlement ไม่ได้พิสูจน์กำหนด 2 วันทำการของ BR-12

### TC-22 — Retrieve COD collection and settlement

- **Coverage / Kind:** `direct / query`
- **Objective:** JOIN cod → orders → parcel เพื่ออ่านยอดและสถานะที่เชื่อมกัน
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT c.cod_id,c.order_id,c.cod_amount,c.collected_amount,c.settlement_amount,c.settlement_status,p.tracking_number FROM cod c JOIN orders o ON o.order_id=c.order_id LEFT JOIN parcel p ON p.order_id=o.order_id ORDER BY c.cod_id LIMIT 5;
```

- **Expected:** COD summary rows with linked orders
- **อ่าน `evidence.observed`:** observed เป็น array ไม่ว่าง แสดง cod_amount, collected_amount, settlement_amount, settlement_status
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** LEFT JOIN parcel อาจให้ tracking_number=null เมื่อ Order ยังไม่มี Parcel

### TC-23 — Valid COD collection and settlement

- **Coverage / Kind:** `direct / write`
- **Objective:** เลือก COD ที่ cod_amount>0 แล้วกรอกยอดรับ ยอดส่ง วันที่ และ Settled
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE cod SET collected_amount=cod_amount,collected_date=now(),settlement_amount=cod_amount,settlement_date=now(),settlement_status='Settled' WHERE cod_id=$1 RETURNING cod_id,collected_amount,settlement_amount,settlement_status,settlement_date;
```

- **Expected:** Valid settlement stored; rolled back
- **อ่าน `evidence.observed`:** observed.settlement_status=Settled, collected_amount/settlement_amount มีค่า
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** ไม่ตรวจ business-day deadline; นั่นคือ TC-25 NOT_IMPLEMENTED

### TC-24 — Failed delivery cancels uncollected pending COD

- **Coverage / Kind:** `direct / trigger`
- **Objective:** เลือก COD Pending ที่ยังไม่เก็บเงิน และ Delivery ที่เกี่ยวข้อง; เปลี่ยน Delivery เป็น Failed
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE delivery SET delivery_status='Failed' WHERE delivery_id=$1;
SELECT settlement_status FROM cod WHERE cod_id=$2;
```

- **Expected:** Cancelled after failed delivery event; rolled back
- **อ่าน `evidence.observed`:** observed.settlement_status=Cancelled
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** อิง Trigger ที่ Implement; ไม่ได้พิสูจน์นโยบาย final-attempt ทุกกรณี

### TC-25 — Two-business-day COD settlement policy

- **Coverage / Kind:** `direct / policy`
- **Objective:** นับ COD record ที่มี collected_date และ settlement_date เท่านั้น
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT COUNT(*)::int AS rows_with_dates FROM cod WHERE settlement_date IS NOT NULL AND collected_date IS NOT NULL;
```

- **Expected:** Requires business-day calendar and deadline checks
- **อ่าน `evidence.observed`:** observed.rows_with_dates เป็นจำนวน; verdict=NOT_IMPLEMENTED
- **Verdict:** Source Code กำหนด `verdict=NOT_IMPLEMENTED` โดยตรง แม้ SQL COUNT จะรันสำเร็จ; **ห้ามนับเป็น PASS**
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** สำคัญ: การมีวันที่ไม่เท่ากับบังคับ Settlement ภายใน 2 วันทำการ จึงไม่ใช่ PASS


## FR-08 — Apply coupon discounts

**Related BR:** BR-14, BR-15  
**Actor ตาม Catalog:** Customer/Counter Staff  
**Database entities:** `orders`, `coupon`  

**หลักการทำงาน:** จัดเก็บ Coupon และ Membership Discount ของ Order  
**ขอบเขต:** Playground พิสูจน์ SQL/Constraint/Function เฉพาะส่วนของ FR นี้; การมี Use Case ใน Catalog ไม่ได้แปลว่า Frontend รองรับครบทุกขั้นตอนแล้ว

### TC-26 — Apply one valid coupon to an order

- **Coverage / Kind:** `direct / write`
- **Objective:** เลือก Coupon Active ในช่วงวันที่ใช้งาน แล้วผูก coupon_id ให้ Order
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE orders SET coupon_id=$1 WHERE order_id=$2 RETURNING order_id,coupon_id;
```

- **Expected:** One coupon FK attached; rolled back
- **อ่าน `evidence.observed`:** observed.order_id, coupon_id, code ของ Coupon
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** ไม่คิดยอดส่วนลดใหม่จากข้อมูล Coupon; ทดสอบการผูก FK ที่ถูกต้อง

### TC-27 — Order has at most one coupon FK

- **Coverage / Kind:** `supporting / structure`
- **Objective:** อ่าน metadata ว่า orders มี scalar coupon_id หนึ่ง Column และมี FK จริง
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT column_name,data_type FROM information_schema.columns WHERE table_name='orders' AND column_name='coupon_id';
SELECT COUNT(*)::int AS n FROM pg_constraint WHERE conrelid='orders'::regclass AND contype='f' AND pg_get_constraintdef(oid) ILIKE '%coupon_id%';
```

- **Expected:** Single scalar coupon_id FK prevents simultaneous multiple coupon references
- **อ่าน `evidence.observed`:** observed.column และ observed.foreignKeys>=1
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** เปลี่ยน Coupon เดิมเป็นตัวอื่นยังทำได้ ไม่ได้มี Test API ปฏิเสธการ Stack Coupon

### TC-28 — Coupon with membership discount

- **Coverage / Kind:** `supporting / write`
- **Objective:** เก็บ coupon_id และ membership_discount_amount=5 ใน Order เดียวกัน
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
UPDATE orders SET coupon_id=$1,membership_discount_amount=5 WHERE order_id=$2 RETURNING order_id,coupon_id,membership_discount_amount;
```

- **Expected:** Both fields stored; rolled back
- **อ่าน `evidence.observed`:** observed.coupon_id มีค่าและ membership_discount_amount=5
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** ไม่ได้ Implement หรือพิสูจน์สูตรคำนวณส่วนลดรวม


## FR-09 — View employees working at each branch

**Related BR:** BR-17  
**Actor ตาม Catalog:** Manager/Admin  
**Database entities:** `employee`, `branch`  

**หลักการทำงาน:** แสดงพนักงานตาม Branch และจำกัดสิทธิ์อ่าน Column  
**ขอบเขต:** Playground พิสูจน์ SQL/Constraint/Function เฉพาะส่วนของ FR นี้; การมี Use Case ใน Catalog ไม่ได้แปลว่า Frontend รองรับครบทุกขั้นตอนแล้ว

### TC-29 — Employees by branch JOIN

- **Coverage / Kind:** `direct / query`
- **Objective:** เลือก Branch ตัวอย่าง และ JOIN employee กับ branch เพื่อดึงรายชื่อพนักงานใน Branch
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT e.employee_id,e.name,e.role,b.branch_name FROM employee e JOIN branch b ON b.branch_id=e.branch_id WHERE b.branch_id=$1 ORDER BY e.employee_id;
```

- **Expected:** Employees working at selected branch
- **อ่าน `evidence.observed`:** observed เป็น array ชื่อ/role/branch_name อย่างน้อยหนึ่งรายการ
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** ตรวจ SQL Query ไม่ใช่ Manager/Admin login endpoint แบบเต็ม

### TC-30 — Role restrictions for employee directory

- **Coverage / Kind:** `supporting / permission`
- **Objective:** ตรวจว่า laam_pickup_rider อ่าน employee.name ได้ แต่ employee.email ไม่ได้
- **โค้ดทำงานอย่างไร:** อ่านสิทธิ์จาก PostgreSQL Metadata ด้วย `first()` แล้ว `ensure()` ตรวจ Boolean ให้ตรงกับที่คาด
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
SELECT has_column_privilege('laam_pickup_rider','employee','name','SELECT') AS rider_name, has_column_privilege('laam_pickup_rider','employee','email','SELECT') AS rider_email;
```

- **Expected:** Rider may read name but not email
- **อ่าน `evidence.observed`:** observed.rider_name=true; rider_email=false
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** เป็น PostgreSQL Column Privilege ไม่ใช่ HTTP 403


## FR-10 — Record parcel payments

**Related BR:** BR-03 (indirect)  
**Actor ตาม Catalog:** Counter/Finance Staff  
**Database entities:** `payment`, `orders`  

**หลักการทำงาน:** จัดเก็บ Payment ของ Order ที่มีอยู่จริง และปฏิเสธยอดติดลบ  
**ขอบเขต:** Playground พิสูจน์ SQL/Constraint/Function เฉพาะส่วนของ FR นี้; การมี Use Case ใน Catalog ไม่ได้แปลว่า Frontend รองรับครบทุกขั้นตอนแล้ว

### TC-31 — Record a valid order payment

- **Coverage / Kind:** `direct / write`
- **Objective:** INSERT Payment ที่ชี้ Order ที่มีอยู่ พร้อมยอด 25 และ Paid
- **โค้ดทำงานอย่างไร:** ใช้ `first()` หรือ `rows()` สำหรับ Query/Mutation แล้ว `ensure()` ตรวจค่าที่อ่านกลับมาใน Transaction ก่อน Router จะ Rollback
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
INSERT INTO payment(order_id,payment_method,payment_amount,payment_date,payment_status) VALUES($1,'Cash',25,now(),'Paid') RETURNING payment_id,order_id,payment_method,payment_amount,payment_status;
```

- **Expected:** Payment FK linked to existing order; rolled back
- **อ่าน `evidence.observed`:** observed.order_id ตรง Order เดิม, payment_amount=25, payment_status=Paid
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** Insert สำเร็จใน Transaction ก่อน Rollback ไม่ได้เพิ่ม Payment ถาวร

### TC-32 — Reject negative payment

- **Coverage / Kind:** `direct / constraint`
- **Objective:** พยายาม INSERT Payment ที่ payment_amount=-10
- **โค้ดทำงานอย่างไร:** เลือก Fixture ที่จำเป็นด้วย `first()`/`sample()`/`fallback()` จากนั้นให้ `reject()` รัน SQL ผิดกฎภายใต้ SAVEPOINT; ตรวจ Error และคืน Evidence ที่อ่านได้
- **SQL / Logic สำคัญจาก `scenarios.js`:**

```sql
INSERT INTO payment(order_id,payment_method,payment_amount,payment_status) VALUES($1,'Cash',-10,'Paid');
```

- **Expected:** Negative amount CHECK violation; SQLSTATE 23514
- **อ่าน `evidence.observed`:** observed.sqlstate=23514 และ rejected=true
- **สรุป PASS:** ถ้าโค้ด `ensure()` / `reject()` ทั้งหมดผ่าน จะได้ `verdict=PASS` (ยกเว้น Test ที่ระบุสถานะพิเศษ)
- **ข้อจำกัด / จุดที่อาจารย์ถาม:** Test ปฏิเสธยอดติดลบ ไม่ใช่การตรวจ Payment Flow ทุกช่องทาง

---

## 13. General Database Tests (ไม่ผูก FR โดยตรง)

### TC-01 — Required database tables exist

**Objective:** ตรวจว่ามีครบ 11 ตารางใน public schema  
**SQL:**

```sql
SELECT tablename AS table_name FROM pg_catalog.pg_tables WHERE schemaname='public' AND tablename=ANY($1) ORDER BY tablename;
```

**Expected:** 11 required public tables  
**Evidence:** observed เป็น array ชื่อตาราง 11 รายการ และจำนวนต้องเท่ากับ 11  
**ข้อควรรู้:** เป็น General Test ไม่ได้ผูก FR โดยตรง

### TC-03 — Reject negative shipping fee

**Objective:** ลองกำหนดค่าจัดส่งติดลบ  
**SQL:**

```sql
UPDATE orders SET shipping_fee=-10 WHERE order_id=$1;
```

**Expected:** CHECK violation; SQLSTATE 23514  
**Evidence:** observed.sqlstate=23514 และ rejected=true  
**ข้อควรรู้:** General Integrity Test (fr=null)

### TC-11 — Reject nonexistent customer FK

**Objective:** พยายาม INSERT Order โดย customer_id=-99999 ที่ไม่มีอยู่  
**SQL:**

```sql
INSERT INTO orders(customer_id,service_type) VALUES(-99999,'Standard');
```

**Expected:** Foreign key rejection; SQLSTATE 23503  
**Evidence:** observed.sqlstate=23503 และ rejected=true  
**ข้อควรรู้:** General Test ไม่ใช่ FR-09; อธิบาย FK orders.customer_id → customer.customer_id

---

## 14. Sprint 1–2 Integration Tests: แตกต่างจาก Playground อย่างไร?

ไฟล์ที่ใช้: `server/test/us1-us3.integration.test.js` (Source Code ของโปรเจกต์)

| Sprint Test | ตรวจเรื่อง | ทำไมต่างจาก Playground |
|---|---|---|
| US1 | Parcel Tracking API, Current Status/History และ unknown tracking response | ทดสอบการตอบสนอง HTTP + Database Repository ไม่ใช่แค่ SQL Query |
| Authentication/Role | Missing Token/Invalid Token ตอบ 401, Non-Rider Role ตอบ 403 | ทดสอบ Middleware และ API ซึ่ง TC-10/19/30 ตรวจเพียง PostgreSQL Privilege |
| US2 | Pickup Rider เห็น Assignment Scope และ Schedule ตามข้อมูลจริง | ทดสอบ API Endpoint รวมการจัดรูปข้อมูล ไม่ใช่ TC-15/16 Query โดยตรง |
| US3 | Assigned Rider ได้ Contact; Other Rider/forged task ไม่ควรอ่านได้ | ทดสอบ HTTP Authorization ครบกว่า TC-17/18 ซึ่งพิสูจน์เพียง Assignment-Scoped SQL |

> **ข้อควรระวัง:** เอกสารนี้อธิบายที่มาของโค้ดและเงื่อนไขของ Test ไม่ใช่รายงานตัวเลข PASS ของการรัน Integration Test ล่าสุดจากเครื่องผู้ใช้ ต้องแนบ Execution Log จริงเมื่อยืนยันผล

## 15. วิธีอธิบาย Evidence ต่อหน้าอาจารย์

1. **FR/BR:** “This is FR-xx, supported by BR-xx...”
2. **Test Objective:** “We try a valid/invalid operation to test [table / constraint / function]...”
3. **Expected vs Observed:** ชี้ที่ `evidence.expected`, แล้วชี้ `evidence.observed` (Row/Boolean/SQLSTATE/Constraint)
4. **Verdict vs Operation:** อธิบายว่าทำไม `PASS|SUCCEEDED` หรือ `PASS|DENIED` จึงถูกต้อง
5. **Scope/Caveat:** ชี้ `coverage`/`note` ว่าเป็น SQL-level, supporting หรือ limited; อย่า Claim ว่า Full Application ทำครบหากยังไม่มี API Evidence
6. **Transaction:** ชี้ `source=ACTUAL_POSTGRESQL`, `transaction=ROLLED_BACK`; การเปลี่ยนใน Playground เป็นการทดสอบชั่วคราว ไม่ใช่บันทึกธุรกิจถาวร

### คำถามที่ควรตอบได้

- ทำไม TC-02 ถึง PASS แต่ยังต้องมี TC-02A? → เพราะ TC-02 ซ้ำทั้ง `order_id` และ Tracking Number ทำให้ Constraint ที่ปฏิเสธอาจไม่ใช่ Tracking Number
- ทำไม `PASS | DENIED` ไม่ขัดแย้งกัน? → Test ตั้งใจให้ Database ปฏิเสธ Invalid Operation ตาม Expected
- ทำไม TC-08 แสดง Picked Up แต่ใน DB ยังเป็น Order Created? → ข้อมูลภายใน Transaction ผ่านการตรวจแล้ว แต่ Router Rollback หลังจบทดสอบ
- ทำไม TC-25 ไม่ใช่ PASS? → ยังไม่มี Business Day Calendar / Deadline Enforcement ของ COD แม้จะมีคอลัมน์วันที่
- TC-17/18 พิสูจน์ Authentication หรือยัง? → ไม่; พิสูจน์ Scoped SQL ต้องใช้ Sprint US3 Integration Test สำหรับ HTTP Authorization
- TC-27/28 พิสูจน์ Coupon Discount Formula ไหม? → ไม่; พิสูจน์การจัดเก็บ / FK เท่านั้น

## 16. Source References

- [`server/playground/catalog.js`](https://github.com/ploynapatL/LAAM-Express-Project/blob/feature/database-mock/server/playground/catalog.js)
- [`server/playground/scenarios.js`](https://github.com/ploynapatL/LAAM-Express-Project/blob/feature/database-mock/server/playground/scenarios.js)
- [`server/playground/router.js`](https://github.com/ploynapatL/LAAM-Express-Project/blob/feature/database-mock/server/playground/router.js)
- [`server/test/us1-us3.integration.test.js`](https://github.com/ploynapatL/LAAM-Express-Project/blob/feature/database-mock/server/test/us1-us3.integration.test.js)
- [`database/schema.sql`](https://github.com/ploynapatL/LAAM-Express-Project/blob/feature/database-mock/database/schema.sql)
- [`database/seed.sql`](https://github.com/ploynapatL/LAAM-Express-Project/blob/feature/database-mock/database/seed.sql)
- [`Database Playground User Guide`](https://github.com/ploynapatL/LAAM-Express-Project/blob/feature/database-mock/client/features/database_mock/HowToUsePlayground.md)

**Documentation status:** อิงการตรวจโค้ดบน Branch `feature/database-mock`; ไม่ได้สร้าง Execution Log ใหม่หรือแก้ Database ของผู้ใช้
