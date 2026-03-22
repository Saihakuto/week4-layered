# Week 4: Task Board - Layered Architecture

## ภาพรวม

โปรเจกต์นี้ใช้ **Layered (3-Tier) Architecture**:

### Layers:
1. **Presentation Layer** (`src/controllers/`)
   - จัดการ HTTP requests/responses
   - ตรวจสอบรูปแบบข้อมูลเข้า
   - จัดรูปแบบข้อมูลออก
2. **Business Logic Layer** (`src/services/`)
   - กฎทางธุรกิจและการตรวจสอบ
   - การประสานงาน workflow
   - การแปลงข้อมูล
3. **Data Access Layer** (`src/repositories/`)
   - การดำเนินการฐานข้อมูล
   - ประมวลผล queries
   - จัดเก็บข้อมูล

## โครงสร้างโปรเจกต์
```text
week4-layered/
├── src/
│   ├── controllers/    # Presentation Layer
│   ├── services/       # Business Logic Layer
│   ├── repositories/   # Data Access Layer
│   ├── models/         # Data Models
│   └── middleware/     # Express middleware
├── database/
├── public/
└── server.js
```

## การติดตั้ง
```bash
npm install
```

## การตั้งค่า

สร้างไฟล์ `.env`:
```env
NODE_ENV=development
PORT=3000
DB_PATH=./database/tasks.db
LOG_LEVEL=debug
```

## การรัน
```bash
# Development
npm run dev

# Production
npm start
```

## API Endpoints

### Tasks
- `GET /api/tasks` - ดึง tasks ทั้งหมด (พร้อมตัวกรอง)
- `GET /api/tasks/:id` - ดึง task ตาม ID
- `POST /api/tasks` - สร้าง task ใหม่
- `PUT /api/tasks/:id` - อัพเดท task
- `DELETE /api/tasks/:id` - ลบ task

### Statistics
- `GET /api/tasks/stats` - ดึงสถิติ tasks

### Actions
- `PATCH /api/tasks/:id/next-status` - เลื่อนไปสถานะถัดไป

## กฎทางธุรกิจ
1. ชื่อ task ต้องมี 3-100 ตัวอักษร
2. งาน HIGH priority ต้องมีรายละเอียด
3. ไม่สามารถเปลี่ยนงาน DONE กลับไปเป็น TODO
4. สถานะที่ใช้ได้: TODO, IN_PROGRESS, DONE
5. ระดับความสำคัญที่ใช้ได้: LOW, MEDIUM, HIGH

## ข้อดีของ Layered Architecture
✅ **Maintainability** - แก้ไข layers ที่ต้องการได้ง่าย  
✅ **Testability** - ทดสอบแต่ละ layer ได้อิสระ  
✅ **Reusability** - Layers สามารถนำกลับมาใช้ได้  
✅ **Separation of Concerns** - หน้าที่ชัดเจน  
✅ **Team Collaboration** - ทีมต่างๆ ทำงานใน layers ต่างกันได้

## Trade-offs
❌ **Complexity** - มีไฟล์และโครงสร้างมากขึ้น  
❌ **Performance** - มี overhead จาก layers  
❌ **Over-engineering** - อาจมากเกินไปสำหรับโปรเจกต์เล็ก

---

## 📝 เฉลยแบบฝึกหัด 1: Layer Decision Tree

**คำถาม: โค้ดต่อไปนี้ควรอยู่ใน Layer ไหน? เพราะอะไร?**

**1. `const tasks = await database.all('SELECT * FROM tasks')`**
- [ ] Controller
- [ ] Service
- [x] Repository
- **เหตุผล:** เป็นการดำเนินการกับฐานข้อมูล (Database) โดยตรงและการเขียน Query SQL หน้าที่นี้คือ Data Access Layer อย่างชัดเจน

**2. `if (title.length < 3) throw new Error('Title too short')`**
- [ ] Controller
- [x] Service
- [ ] Repository
- **เหตุผล:** เป็นการตรวจสอบความถูกต้องของข้อมูล (Validation) ตามกฎของระบบ ซึ่งจัดเป็น Business Logic จึงควรอยู่ใน Service Layer หรือ Model

**3. `res.status(201).json({ success: true, data: task })`**
- [x] Controller
- [ ] Service
- [ ] Repository
- **เหตุผล:** เป็นการจัดการกับ HTTP Response และจัดรูปแบบข้อมูลส่งกลับไปยัง Client ซึ่งเป็นหน้าที่หลักของ Presentation Layer

**4. `if (priority === 'HIGH' && !description) throw new Error(...)`**
- [ ] Controller
- [x] Service
- [ ] Repository
- **เหตุผล:** เป็นเงื่อนไขและกฎทางธุรกิจ (Business Rules) ว่าถ้าสำคัญมากต้องมีคำอธิบาย หน้าที่คิดและตัดสินใจแบบนี้เป็นของ Business Logic Layer

**5. `const taskData = { title: req.body.title, description: req.body.description }`**
- [x] Controller
- [ ] Service
- [ ] Repository
- **เหตุผล:** เป็นการแกะข้อมูล (Extract data) ที่แนบมากับ HTTP Request (`req.body`) หน้าที่ในการรับสารจากผู้ใช้ต้องอยู่ใน Presentation Layer

---

## เทคโนโลยีที่ใช้
- Node.js 20+
- Express.js 4.18+
- SQLite3 5.1+
- dotenv

## ผู้พัฒนา
**ทวีชัย ทิใจ**