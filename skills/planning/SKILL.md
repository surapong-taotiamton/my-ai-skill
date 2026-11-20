---
name: planning
description: ใช้เมื่อผู้ใช้ต้องการวางแผนงาน หรือเมื่อคำสั่งมีขอบเขตใหญ่ เพื่อแปลงความต้องการให้เป็นแผนงาน (Execution Plan) ที่เป็นขั้นตอนย่อย พร้อมเกณฑ์การตรวจสอบ (Acceptance & Verification Criteria) ในทุกๆ Step ก่อนเริ่มลงมือทำ
---

# Planning and Task Breakdown Skill

## When to Use
- เมื่อมี Spec หรือความต้องการของฟีเจอร์ใหม่ที่ชัดเจน แต่ต้องการแตกงานเป็นก้อนย่อย
- เมื่อคำสั่งหรือภารกิจมีความซับซ้อน/ขอบเขตใหญ่เกินกว่าจะรันจบในครั้งเดียว
- เมื่อต้องการลำดับความสำคัญของงาน (Dependencies) และกำหนดจุดตรวจสอบคุณภาพ (Checkpoints)

---

## The 5-Step Planning Process

เมื่อถูกเรียกใช้งาน ให้ดำเนินการวางแผนตามขั้นตอนดังนี้ **(ห้ามเริ่มแก้ไขไฟล์หรือเขียนโค้ดจนกว่าแผนงานจะได้รับการอนุมัติ)**:

### Step 1: Read-Only Analysis (วิเคราะห์บริบท)
- วิเคราะห์เป้าหมายและข้อจำกัดของระบบ
- วาดผังความสัมพันธ์ (Dependency Graph) ลำดับว่าอะไรต้องทำก่อน-หลัง
- ระบุจุดเสี่ยง ความไม่แน่นอน หรือจุดที่อาจพังได้ง่าย (Risks & Bottlenecks)

### Step 2: Vertical Slicing (แบ่งงานตาม Feature Vertical)
- **หลีกเลี่ยงการตัดงานแบบแนวนอน (Horizontal):** เช่น *ทำ DB ให้หมด -> ทำ API ทั้งหมด -> ทำ UI ทั้งหมด*
- **เน้นการตัดงานแบบแนวตั้ง (Vertical Slice):** เช่น *ทำ User Registration (DB + API + UI)* เพื่อให้แต่ละ Step มีผลลัพธ์ที่ทำงานได้จริงและทดสอบได้

### Step 3: Define Tasks & Verification Criteria
ทุกๆ Task ในแผนงาน ต้องระบุรายละเอียด 3 ส่วนหลักให้ครบถ้วน:
1. **Description:** สรุปสิ่งที่ต้องทำใน Step นี้
2. **Acceptance Criteria:** เงื่อนไขความสำเร็จของฟังก์ชัน
3. **Verification Method:** วิธีการตรวจวัดคุณภาพจริง (เช่น Unit test, Linting, Exit Code 0, API Call)

### Step 4: Add Checkpoints & Rollback Strategy
- กำหนดจุด Checkpoint ทุกๆ 2-3 Tasks เพื่อรีวิวผลลัพธ์โดยรวม
- กำหนดขั้นตอนการถอยกลับ (Rollback/Fallback) หากการตรวจสอบใน Step นั้นล้มเหลว


### Step 5: Write plan to file

- ทำการนำผลลัพธ์ที่ทำการ plan เขียนลงไฟล์ที่ผู้ใช้กำหนด หากทำการสร้างไฟล์ใหม่ที่ folder : plan/[วันที่ปัจจุบัน format YYYY-MM-DD]-[ลำดับที่ในวันนั้นโดยเริ่มจาก 001]-[ชื่อ plan แบบไม่มีเว้นวรรค].md
- ให้ระบุใน plan เสมอว่า เมื่อทำ task ใน plan สำเร็จแล้วให้กลับมาอัพเดทด้วยว่าทำ task ไหนเสร็จแล้ว
- เมื่อเขียน plan เสร็จแล้วถือว่าเสร็จงานแล้ว ไม่ต้องทำการถาม User ว่าต้องการ review อะไร หรือ ต้องการให้เริ่มงาน
---

## Output Template
- ใช้ภาษาไทยเป็นหลัก
- ให้แสดงผลลัพธ์แผนงานตามโครงสร้าง Markdown ด้านล่างนี้เสมอ:

```markdown
# 🎯 Feature / Task Implementation Plan

> **Objective:** [สรุปเป้าหมายหลักใน 1-2 ประโยค]  
> **Key Risks:** [จุดที่ต้องระวังหรืออาจทำให้ระบบหยุดชะงัก]

---

## 📋 Execution Steps

### Task 1: [ชื่อขั้นตอนย่อย เช่น DB Schema & Data Model]
- **Description:** [รายละเอียดงานที่ต้องทำ]
- **Dependencies:** None
- **Acceptance Criteria:**
  - [ ] [เงื่อนไขความสำเร็จ 1]
  - [ ] [เงื่อนไขความสำเร็จ 2]
- **Verification Commands:**
  - [ ] **Automated:** `[คำสั่งรัน test / lint / build]`
  - [ ] **Manual/Log Check:** `[วิธีการเช็ค log หรือ endpoint status]`
- **Rollback:** [คำสั่งหรือวิธีคืนค่าหากขั้นตอนล้มเหลว]

---

### Task 2: [ชื่อขั้นตอนย่อยถัดไป]
...

---

## 🏁 Quality Gate Checkpoints
- [ ] **Checkpoint 1 (After Tasks 1-2):** รัน Integration Test และยืนยันว่าการเชื่อมต่อระบบพื้นฐานทำงานได้ครบถ้วน

```