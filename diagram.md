# 🗺️ System Architecture Diagram: สถาปัตยกรรมและประเภทของแพลตฟอร์มระบบให้บริการ

เอกสารนี้แสดงแผนภาพสถาปัตยกรรม (System Architecture) ตามเนื้อหาบทเรียนสัปดาห์ที่ 3 
รายวิชา CSI204 โดยใช้ **Mermaid Diagram** ในการวาดแผนผัง

> 💡 หากเปิดไฟล์นี้บน **GitHub** ระบบจะ render ภาพ diagram ให้อัตโนมัติ
> หรือดูตัวอย่างผ่านเว็บไซต์ https://mermaid.live โดยคัดลอกโค้ดในกรอบด้านล่างไปวาง

---

## 1. องค์ประกอบหลักของสถาปัตยกรรมแพลตฟอร์มดิจิทัล

```mermaid
graph TD
    A[ผู้ใช้ - Users<br/>End Users + Developers] --> B[ตัวกลางเชื่อมโยง<br/>Orchestration Layer<br/>API Gateway / Message Queue]
    B --> C[ทรัพยากร - Resources<br/>ข้อมูล / API / บริการ / เครื่องมือ]
    B --> D[โครงสร้างพื้นฐาน - Infrastructure<br/>Cloud / เซิร์ฟเวอร์ / ฐานข้อมูล / เครือข่าย]
    C --> D
```

---

## 2. เปรียบเทียบรูปแบบสถาปัตยกรรม (Architectural Patterns)

### 2.1 Monolithic Architecture

```mermaid
graph LR
    A[ผู้ใช้งาน] --> B[Application เดียว]
    subgraph B [Monolithic App]
        direction TB
        B1[UI Layer]
        B2[Business Logic]
        B3[Data Access Layer]
        B1 --> B2 --> B3
    end
    B --> C[(Database)]
```

### 2.2 Microservices Architecture

```mermaid
graph TD
    A[ผู้ใช้งาน] --> B[API Gateway]
    B --> C[User Service]
    B --> D[Product Service]
    B --> E[Order Service]
    B --> F[Payment Service]
    C --> G[(User DB)]
    D --> H[(Product DB)]
    E --> I[(Order DB)]
    F --> J[(Payment DB)]
```

### 2.3 Serverless Architecture

```mermaid
graph LR
    A[ผู้ใช้งาน] --> B[API Gateway]
    B --> C[Lambda Function 1]
    B --> D[Lambda Function 2]
    B --> E[Lambda Function 3]
    C --> F[(Managed Database)]
    D --> F
    E --> F
```

### 2.4 Event-Driven Architecture

```mermaid
graph LR
    A[ผู้ใช้คลิก/สั่งซื้อ] --> B[Event Producer]
    B --> C{Event Queue / Message Broker}
    C --> D[Notification Service]
    C --> E[Order Processing Service]
    C --> F[Analytics Service]
```

---

## 3. ประเภทของแพลตฟอร์มระบบให้บริการ (Platform Types Overview)

```mermaid
graph TD
    A[แพลตฟอร์มระบบให้บริการ] --> B[Cloud Platform<br/>AWS / Azure / GCP]
    A --> C[Web Platform<br/>CMS / E-commerce / Web Framework]
    A --> D[Mobile Applications<br/>iOS / Android / Cross-Platform]
    A --> E[Social Media Platforms<br/>Facebook / LINE / TikTok API]
    A --> F[Developer Platform - PaaS<br/>GitHub / Firebase / Stripe]

    B --> B1[IaaS - EC2]
    B --> B2[PaaS - Elastic Beanstalk]
    B --> B3[SaaS - Gmail]
```

---

## 4. สถาปัตยกรรมกรณีศึกษา: SMEs E-Commerce Platform

```mermaid
graph TD
    subgraph Client["🖥️ Client Layer"]
        A[Web Browser - React/Next.js]
        B[Mobile App - Flutter/React Native]
    end

    subgraph Gateway["🌐 Gateway Layer"]
        C[CDN / Caching]
        D[API Gateway]
    end

    subgraph Backend["⚙️ Backend Layer"]
        E[Auth Service]
        F[Product Service]
        G[Order Service]
        H[Payment Service]
    end

    subgraph Data["🗄️ Database Layer"]
        I[(MySQL - Transactional Data)]
        J[(MongoDB/Redis - Log, Session, Recommendation)]
    end

    subgraph External["🔗 External Services"]
        K[Payment Gateway]
        L[LINE Messaging API]
        M[Email Service]
    end

    A --> C --> D
    B --> C
    D --> E --> I
    D --> F --> I
    D --> G --> I
    D --> H --> K
    G --> L
    G --> M
    F --> J
```

---

## 5. การเชื่อมต่อระบบกับ LINE (ตอบคำถามท้ายบท)

```mermaid
sequenceDiagram
    participant Customer as ลูกค้า
    participant LINE as LINE Official Account
    participant Backend as Backend Service
    participant DB as Database

    Customer->>LINE: ส่งข้อความสอบถามสินค้า
    LINE->>Backend: Webhook ส่งข้อมูลมาที่ระบบ
    Backend->>DB: ค้นหาข้อมูลสินค้า/สถานะคำสั่งซื้อ
    DB-->>Backend: ส่งข้อมูลกลับ
    Backend->>LINE: ตอบกลับผ่าน LINE Messaging API
    LINE-->>Customer: แสดงข้อความตอบกลับ

    Note over Backend,LINE: ใช้ LINE Notify สำหรับแจ้งเตือน<br/>สถานะคำสั่งซื้อแบบอัตโนมัติ
```

---

## 📌 สรุป

| Diagram | อธิบายอะไร |
|---|---|
| องค์ประกอบหลักของสถาปัตยกรรม | ความสัมพันธ์ระหว่าง Users, Resources, Orchestration Layer, Infrastructure |
| Monolithic vs Microservices vs Serverless vs Event-Driven | เปรียบเทียบรูปแบบสถาปัตยกรรมหลัก 4 แบบ |
| ประเภทของแพลตฟอร์ม | ภาพรวม Cloud, Web, Mobile, Social Media, Developer Platform |
| กรณีศึกษา E-Commerce | สถาปัตยกรรมแบบเต็มของระบบร้านค้าออนไลน์ SMEs |
| การเชื่อมต่อ LINE | Sequence Diagram อธิบายการทำงานร่วมกับ LINE Messaging API |
