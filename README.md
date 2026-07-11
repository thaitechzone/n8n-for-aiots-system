# n8n for AIoT System 🤖🌐

ระบบ **Automation สำหรับงาน AI + IoT** ที่รันบน **Docker Desktop** แบบ localhost
รวม 4 บริการหลักเข้าด้วยกัน ให้รับ-ส่งข้อมูลจากอุปกรณ์ IoT, ประมวลผลด้วย workflow
และเปิดรับ webhook จากอินเทอร์เน็ตได้ทันที

---

## 📑 สารบัญ

1. [ภาพรวมระบบ](#1-ภาพรวมระบบ)
2. [สถาปัตยกรรม & การไหลของข้อมูล](#2-สถาปัตยกรรม--การไหลของข้อมูล)
3. [รายละเอียดแต่ละบริการ](#3-รายละเอียดแต่ละบริการ)
4. [โครงสร้างไฟล์โปรเจกต์](#4-โครงสร้างไฟล์โปรเจกต์)
5. [ขั้นตอนการติดตั้ง (ทีละขั้น)](#5-ขั้นตอนการติดตั้ง-ทีละขั้น)
6. [การเข้าใช้งานหลังติดตั้ง](#6-การเข้าใช้งานหลังติดตั้ง)
7. [การเชื่อมต่อภายในระบบ](#7-การเชื่อมต่อภายในระบบ)
8. [คำสั่งที่ใช้บ่อย](#8-คำสั่งที่ใช้บ่อย)
9. [การแก้ปัญหาเบื้องต้น](#9-การแก้ปัญหาเบื้องต้น)

---

## 1. ภาพรวมระบบ

ระบบนี้ประกอบด้วย 4 บริการ (containers) ที่ทำงานร่วมกันบน Docker network เดียวกัน:

| บริการ | Image | Port (localhost) | หน้าที่ |
|--------|-------|------------------|---------|
| **n8n** | `n8nio/n8n` | `5678` | Workflow automation — สร้าง logic เชื่อมต่อ API/ฐานข้อมูล/AI |
| **Node-RED** | `nodered/node-red` | `1880` | เขียน flow แบบ visual สำหรับงาน IoT |
| **Mosquitto** | `eclipse-mosquitto:2` | `1883`, `9001` | MQTT Broker — ตัวกลางรับ-ส่งข้อมูลอุปกรณ์ IoT |
| **Ngrok** | `ngrok/ngrok` | `4040` | Tunnel เปิด n8n สู่อินเทอร์เน็ตเพื่อรับ webhook |

**แนวคิดหลัก:** อุปกรณ์ IoT ส่งข้อมูลผ่าน MQTT → Node-RED / n8n ประมวลผล →
เชื่อมต่อบริการภายนอก (AI, LINE, Google Sheet ฯลฯ) โดย n8n เปิดรับ webhook
จากภายนอกผ่าน Ngrok

---

## 2. สถาปัตยกรรม & การไหลของข้อมูล

```
                          ☁️  INTERNET
                              │
              (HTTPS Webhook) │  https://<โดเมน>.ngrok-free.app
                              ▼
                        ┌───────────┐
                        │   Ngrok   │  :4040 (inspector)
                        └─────┬─────┘
                              │ tunnel → n8n:5678
                              ▼
      ┌──────────────────────────────────────────────┐
      │            Docker network: aiot_net           │
      │                                               │
      │   ┌─────────┐        ┌────────────┐           │
      │   │   n8n   │◄──────►│  Node-RED  │           │
      │   │  :5678  │        │   :1880    │           │
      │   └────┬────┘        └──────┬─────┘           │
      │        │                    │                 │
      │        │   MQTT pub/sub     │                 │
      │        ▼                    ▼                 │
      │        ┌────────────────────────┐             │
      │        │      Mosquitto         │             │
      │        │  :1883 (TCP) :9001(WS) │             │
      │        └───────────┬────────────┘             │
      └────────────────────┼──────────────────────────┘
                           │ MQTT 1883
                           ▼
                  📟 IoT Devices (ESP32, Sensor ฯลฯ)
```

**เส้นทางข้อมูลตัวอย่าง:**

- **ขาเข้าจาก IoT:** อุปกรณ์ → `publish` MQTT ไปที่ Mosquitto → Node-RED/n8n `subscribe` มาประมวลผล
- **ขาเข้าจากภายนอก:** บริการภายนอก (เช่น LINE, Webhook) → Ngrok → n8n → สั่งงานต่อ
- **ขาออกสู่ IoT:** n8n/Node-RED → `publish` MQTT → อุปกรณ์ที่ `subscribe` อยู่ทำงาน

---

## 3. รายละเอียดแต่ละบริการ

### 🔵 n8n — Workflow Automation
- เครื่องมือสร้าง automation แบบ low-code เชื่อม API, ฐานข้อมูล, AI, และบริการต่าง ๆ
- ข้อมูล/credential ถูกเก็บใน volume `n8n_data` (คงอยู่แม้ลบ container)
- ตัวแปรสำคัญ:
  - `WEBHOOK_URL` — ทำให้ n8n สร้าง URL ของ webhook เป็นโดเมน Ngrok อัตโนมัติ
  - `N8N_ENCRYPTION_KEY` — กุญแจเข้ารหัส credential (**ห้ามเปลี่ยนภายหลัง**)
  - `N8N_BASIC_AUTH_*` — ล็อกอินป้องกันการเข้าถึง

### 🔴 Node-RED — IoT Flow Programming
- เขียน flow แบบลากวางเพื่อจัดการข้อมูล IoT, MQTT, HTTP
- เก็บ flow ไว้ใน volume `nodered_data`
- เหมาะกับงานระดับ device เช่น อ่าน sensor, แปลงข้อมูล, ควบคุมอุปกรณ์

### 🟢 Mosquitto — MQTT Broker
- ตัวกลาง (broker) มาตรฐานสำหรับ IoT รองรับ pub/sub
- เปิด 2 ช่องทาง: `1883` (MQTT ปกติ) และ `9001` (MQTT over WebSocket)
- ค่าเริ่มต้น `allow_anonymous true` เพื่อความสะดวกตอน dev
  (โปรดตั้ง user/password ก่อนใช้งานจริง)

### 🟠 Ngrok — Public Tunnel
- เปิด n8n (ที่รันใน localhost) ให้อินเทอร์เน็ตเข้าถึงได้ผ่าน HTTPS
- จำเป็นสำหรับ webhook จากบริการภายนอก (LINE, Stripe, GitHub ฯลฯ)
- มีหน้า inspector ที่ `http://localhost:4040` ดู request ที่วิ่งผ่านได้

---

## 4. โครงสร้างไฟล์โปรเจกต์

```
n8n-for-aiots-system/
├── docker-compose.yml          # นิยาม 4 services ทั้งหมด
├── .env.example                # เทมเพลตตัวแปร (คัดลอกเป็น .env)
├── .env                        # ค่าจริง (ไม่ commit — อยู่ใน .gitignore)
├── .gitignore
├── README.md                   # เอกสารฉบับนี้
├── mosquitto/
│   └── config/
│       └── mosquitto.conf      # การตั้งค่า MQTT broker
└── n8n/
    └── files/                  # โฟลเดอร์แชร์ไฟล์เข้า/ออกจาก n8n (mount ที่ /files)
```

**Docker Volumes** (เก็บข้อมูลถาวร):
`n8n_data`, `nodered_data`, `mosquitto_data`, `mosquitto_log`

---

## 5. ขั้นตอนการติดตั้ง (ทีละขั้น)

### ✅ ข้อกำหนดเบื้องต้น
- ติดตั้ง **Docker Desktop** และเปิดโปรแกรมให้สถานะเป็น *Running* (ไอคอนวาฬมุมขวาล่าง)
- ตรวจสอบเวอร์ชัน:
  ```bash
  docker --version
  docker compose version
  ```

---

### ขั้นที่ 1️⃣ — เตรียมบัญชี Ngrok
1. สมัคร/ล็อกอินที่ https://dashboard.ngrok.com
2. คัดลอก **Authtoken** จากเมนู *Your Authtoken*
3. สร้าง **Static Domain** (ฟรี 1 โดเมน) ที่ *Domains → Create Domain*
   จะได้ค่า เช่น `happy-cat-123.ngrok-free.app` (จำไว้ใช้ในขั้นถัดไป)

---

### ขั้นที่ 2️⃣ — สร้างไฟล์ `.env`
คัดลอกจากเทมเพลต:
```bash
cp .env.example .env
```

เปิดไฟล์ `.env` แล้วกรอกค่า:
```env
NGROK_AUTHTOKEN=<authtoken ที่คัดลอกมา>
NGROK_DOMAIN=happy-cat-123.ngrok-free.app     # ไม่ต้องใส่ https://
N8N_ENCRYPTION_KEY=<คีย์สุ่ม ดูขั้นถัดไป>
N8N_BASIC_AUTH_PASSWORD=<ตั้งรหัสผ่านของคุณ>
```

---

### ขั้นที่ 3️⃣ — สุ่ม Encryption Key ของ n8n
คีย์นี้ใช้เข้ารหัส credential **ตั้งครั้งเดียว ห้ามเปลี่ยนภายหลัง**

```bash
openssl rand -hex 24
```

> บน Windows PowerShell (ไม่มี openssl):
> ```powershell
> -join ((48..57)+(97..102) | Get-Random -Count 48 | ForEach-Object {[char]$_})
> ```

นำค่าที่ได้ไปใส่ใน `N8N_ENCRYPTION_KEY` ในไฟล์ `.env`

---

### ขั้นที่ 4️⃣ — เริ่มระบบ
รันคำสั่งในโฟลเดอร์โปรเจกต์:
```bash
docker compose up -d
```
Docker จะดาวน์โหลด image ทั้งหมด (ครั้งแรกใช้เวลาสักครู่) แล้วรัน 4 containers

---

### ขั้นที่ 5️⃣ — ตรวจสอบสถานะ
```bash
docker compose ps          # ทุกบริการควรขึ้น "running / Up"
docker compose logs -f n8n ngrok
```
- ใน log ของ **ngrok** ควรเห็นบรรทัด `started tunnel` ชี้ไปยังโดเมนของคุณ
- ใน **Docker Desktop** จะเห็น stack `n8n-for-aiots-system` พร้อม 4 containers สีเขียว

---

## 6. การเข้าใช้งานหลังติดตั้ง

| ปลายทาง | URL |
|---------|-----|
| n8n (ภายในเครื่อง) | http://localhost:5678 |
| n8n (สาธารณะ / webhook) | https://&lt;NGROK_DOMAIN&gt; |
| Node-RED | http://localhost:1880 |
| Ngrok Inspector | http://localhost:4040 |
| MQTT Broker | `localhost:1883` (จากเครื่อง host) |

> 🔗 Webhook ที่สร้างใน n8n จะมี URL เป็น
> `https://<NGROK_DOMAIN>/webhook/...` โดยอัตโนมัติ พร้อมรับ request จากภายนอก

---

## 7. การเชื่อมต่อภายในระบบ

ภายใน Docker network แต่ละบริการเรียกกันด้วย **ชื่อ service** (ไม่ใช่ localhost):

| จาก | ไปยัง | Host | Port |
|-----|-------|------|------|
| n8n / Node-RED | MQTT Broker | `mosquitto` | `1883` |
| Ngrok | n8n | `n8n` | `5678` |
| เครื่อง host (เช่น MQTTX) | MQTT Broker | `localhost` | `1883` |

**ตัวอย่างตั้งค่า MQTT node ใน n8n / Node-RED:**
- Host: `mosquitto`
- Port: `1883`
- Authentication: ปิด (ค่าเริ่มต้น anonymous)

---

## 8. คำสั่งที่ใช้บ่อย

```bash
docker compose up -d          # เริ่มระบบ (เบื้องหลัง)
docker compose ps             # ดูสถานะ containers
docker compose logs -f n8n    # ดู log แบบ realtime
docker compose restart n8n    # restart เฉพาะบริการ
docker compose pull           # อัปเดต image เป็นเวอร์ชันล่าสุด
docker compose down           # หยุดระบบ (ข้อมูลใน volume ยังอยู่)
docker compose down -v        # หยุด + ลบ volume (ล้างข้อมูลทั้งหมด ⚠️)
```

---

## 9. การแก้ปัญหาเบื้องต้น

| อาการ | สาเหตุ / วิธีแก้ |
|-------|----------------|
| ngrok ไม่ขึ้น tunnel | ตรวจ `NGROK_AUTHTOKEN` และ `NGROK_DOMAIN` ใน `.env` ให้ถูกต้อง |
| Webhook เป็น URL `localhost` | ตรวจว่า `WEBHOOK_URL` ตั้งเป็นโดเมน ngrok แล้ว restart n8n |
| Port ชนกัน (5678/1880/1883) | มีโปรแกรมอื่นใช้ port อยู่ — ปิด หรือแก้ port ฝั่งซ้ายใน `docker-compose.yml` |
| credential ใน n8n เปิดไม่ได้ | `N8N_ENCRYPTION_KEY` ถูกเปลี่ยน — ต้องใช้คีย์เดิมเสมอ |
| อุปกรณ์เชื่อม MQTT ไม่ได้ | จากภายนอกใช้ `localhost:1883`; ตรวจ firewall / Docker Desktop รันอยู่ |
| ต้องการล้างเริ่มใหม่ | `docker compose down -v` แล้ว `docker compose up -d` |

---

> 💡 **หมายเหตุด้านความปลอดภัย:** ค่าเริ่มต้นตั้งไว้เพื่อความสะดวกในการพัฒนาบน localhost
> ก่อนใช้งานจริงควร: เปิด Basic Auth ของ n8n, ตั้ง user/password ให้ MQTT,
> และเก็บไฟล์ `.env` เป็นความลับ (ไม่ commit ขึ้น git)
