# 🏗️ สถาปัตยกรรมและประเภทของแพลตฟอร์มระบบให้บริการ

เอกสารสรุปความรู้ประกอบการเรียน รายวิชา **CSI204 ดิจิทัลแพลตฟอร์มสำหรับพัฒนาซอฟต์แวร์**
แผนการเรียนครั้งที่ 3: สถาปัตยกรรมและประเภทของแพลตฟอร์มระบบให้บริการ

---

## 📌 รายละเอียดเอกสาร

| หัวข้อ | รายละเอียด |
|---|---|
| **หัวข้อบทเรียน** | สถาปัตยกรรมและประเภทของแพลตฟอร์มระบบให้บริการ |
| **รายวิชา** | CSI204 ดิจิทัลแพลตฟอร์มสำหรับพัฒนาซอฟต์แวร์ |
| **สัปดาห์ที่** | 3 |
| **Workshop** | #1 - Project Documentation with GitHub |

---

## 🎯 วัตถุประสงค์ของการเรียนรู้

1. ศึกษาและวิเคราะห์สถาปัตยกรรมของแพลตฟอร์มระบบให้บริการ
2. ระบุและเข้าใจความแตกต่างระหว่างประเภทของแพลตฟอร์มระบบให้บริการ เช่น 
   ระบบคลาวด์ เว็บ โมบายแอปพลิเคชัน โซเชียลมีเดีย
3. ฝึกใช้เครื่องมือ Git, GitHub, SourceTree และ Markdown ในการจัดทำเอกสาร
4. ฝึกออกแบบและสื่อสารสถาปัตยกรรมระบบด้วย Mermaid Diagram

---

## 📚 เนื้อหาที่ครอบคลุม

### 1. ความหมายของแพลตฟอร์มดิจิทัล
แพลตฟอร์มดิจิทัลคือโครงสร้างที่เชื่อมโยงผู้ใช้และทรัพยากร เช่น ผู้พัฒนา API และบริการในระบบ 
รวมถึงเครื่องมือต่างๆ เพื่อสนับสนุนการพัฒนาและการดำเนินงานอย่างมีประสิทธิภาพ

**องค์ประกอบหลัก:** ผู้ใช้ (Users) | ทรัพยากร (Resources) | ตัวกลางเชื่อมโยง (Orchestration Layer) | โครงสร้างพื้นฐาน (Infrastructure)

### 2. รูปแบบสถาปัตยกรรมที่นิยมใช้

| รูปแบบ | จุดเด่น | ตัวอย่างการใช้งาน |
|---|---|---|
| Monolithic | พัฒนาง่าย ดีบักง่าย | ระบบขนาดเล็ก, Prototype |
| Microservices | ขยายตัวง่าย แยกทีมพัฒนาได้ | Netflix, Amazon, Grab |
| Serverless | ประหยัดค่าใช้จ่าย ขยายตัวอัตโนมัติ | AWS Lambda, Google Cloud Functions |
| Event-Driven | ตอบสนองเร็ว รองรับ Real-time | ระบบแจ้งเตือน, ระบบจัดการคำสั่งซื้อ |

### 3. ประเภทของแพลตฟอร์มระบบให้บริการ

- ☁️ **Cloud Platform** — AWS, Microsoft Azure, Google Cloud Platform (IaaS/PaaS/SaaS)
- 🌐 **Web Platform** — CMS (WordPress), E-commerce (Shopify), Web Framework (React, Django)
- 📱 **Mobile Applications** — iOS/Android, Cross-Platform (Flutter, React Native)
- 💬 **Social Media Platforms** — Facebook Graph API, LINE Messaging API, TikTok API
- 🛠️ **Developer Platform (PaaS)** — GitHub, Firebase, Supabase, Stripe, Twilio

### 4. กรณีศึกษา: การเลือกใช้แพลตฟอร์มสำหรับ SMEs E-Commerce

วิเคราะห์ Software Architecture ตามองค์ประกอบหลัก 3 ส่วน:
- **Frontend Architecture** — Component-Based / SPA
- **Backend Architecture** — Monolithic → Microservices
- **Database Architecture** — Relational (MySQL) + NoSQL (MongoDB/Redis)

### 5. Software Architecture Design Principles

Separation of Concerns, Single Responsibility, Modularity, Loose Coupling, 
High Cohesion, Scalability, Reusability, Security, Flexibility, Testability, Maintainability

---

## ❓ คำถามท้ายบท

**คำถาม 1:** ถ้ามีความต้องการจะพัฒนาระบบที่เชื่อมโยงกับ LINE จะทำอย่างไร?

**คำถาม 2:** แนวทางการวิเคราะห์สถาปัตยกรรมของแพลตฟอร์มระบบให้บริการ ควรคิดตามกรอบแนวคิดใดบ้าง?
(ดูคำตอบและการวิเคราะห์โดยละเอียดในไฟล์ [Analysis & Design](./analysis-design.md))

---

## 📄 เอกสารประกอบ

- 📊 [Analysis & Design](./analysis-design.md) — วิเคราะห์กรณีศึกษาสถาปัตยกรรม E-Commerce และตอบคำถามท้ายบท
- 🗺️ [System Architecture Diagram](./diagram.md) — แผนภาพ Mermaid ของรูปแบบสถาปัตยกรรมต่างๆ

---

## 🌐 Live Demo

🔗 เว็บไซต์: [https://username.github.io/ชื่อ-repo/](https://username.github.io/ชื่อ-repo/)

---

## 🛠️ เครื่องมือที่ใช้จัดทำเอกสารนี้

| เครื่องมือ | วัตถุประสงค์ |
|---|---|
| Git / GitHub | Version Control และจัดเก็บเอกสาร |
| SourceTree | GUI สำหรับจัดการ Git Commit/Push |
| Markdown | จัดรูปแบบเอกสาร README และเอกสารประกอบ |
| Mermaid Diagram | วาดแผนภาพสถาปัตยกรรมระบบ |
| GitHub Pages | เผยแพร่เอกสารเป็นเว็บไซต์สาธารณะ |
