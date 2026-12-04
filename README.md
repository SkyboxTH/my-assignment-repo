# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์ ประกอบด้วย Frontend (แสดงผลหน้าเว็บ) และ Backend (ตรวจสอบสถานะผ่าน API) ทำงานด้วย Docker Compose

## สมาชิกผู้พัฒนา
- นาย อภิสิทธิ์ ก้องเวหน (รหัสนักศึกษา 6714952016)

## โครงสร้างโปรเจกต์
```
.
├── docker-compose.yml
├── config/
│   └── servers.json      # รายการเซิร์ฟเวอร์ที่ต้องการตรวจสอบ
├── backend/
│   ├── Dockerfile
│   └── monitor.py        # API ตรวจสอบสถานะ (/status)
├── frontend/
│   ├── Dockerfile
│   ├── app.py            # เว็บแอปแสดงผล
│   └── templates/
│       └── index.html
└── images/               # ภาพผลการทดสอบ
```

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
   ```bash
   git clone https://github.com/ชื่อผู้ใช้/ชื่อrepo.git
   cd ชื่อrepo
   ```
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการตรวจสอบใน `config/servers.json`
   ```json
   [
       { "name": "Server 1", "host": "example.com", "port": 80 },
       { "name": "Server 2", "host": "example.org", "port": 443 }
   ]
   ```
3. รันคำสั่ง
   ```bash
   docker compose up --build -d
   ```
4. เปิดเบราว์เซอร์ที่ http://localhost:8080

## การแก้ไขรายการเซิร์ฟเวอร์
แก้ไฟล์ `config/servers.json` แล้วรีสตาร์ท Backend

```bash
docker compose restart backend
```

## การหยุดระบบ
```bash
docker compose down
```

## ผลการทดสอบการทำงาน

### สถานะระบบตอนปกติ (Online)
<img width="780" height="723" alt="dashboard-online" src="https://github.com/user-attachments/assets/78eb1b48-3cf6-4eba-9894-3e258023194f" />


### สถานะระบบตอนจำลองการล่ม (Offline)
<img width="977" height="615" alt="dashboard-offline" src="https://github.com/user-attachments/assets/a1274d94-2a4c-4c1b-9042-c952f2d20cf5" />



## หลักการทำงาน
1. ผู้ใช้เปิดหน้าเว็บที่ `localhost:8080` (Frontend)
2. Frontend เรียก API `/status` ของ Backend
3. Backend อ่านรายการเซิร์ฟเวอร์จาก `config/servers.json` แล้วลองเชื่อมต่อแต่ละตัว (timeout 3 วินาที)
4. ผลลัพธ์ `Online` (สีเขียว) หรือ `Offline` (สีแดง) ถูกแสดงบนหน้าเว็บ
