# คู่มือติดตั้งและรัน CU Bank

โปรเจกต์ประกอบด้วย 3 ส่วน: Backend (Express), Frontend (React) และ Cypress สำหรับทดสอบระบบผ่านหน้าจอจริง โดย Backend ต้องเชื่อมต่อ MongoDB ได้ก่อนใช้งาน

## 1. สิ่งที่ต้องเตรียม

- Node.js และ npm: `backend/package.json` กำหนด Node.js `>=20 <26`
- MongoDB ที่เข้าถึงได้ จะใช้ฐานข้อมูลในเครื่องหรือ MongoDB Atlas ก็ได้
- Terminal 3 หน้าต่าง เช่น PowerShell ใน VS Code

ตรวจสอบคำสั่ง:

```powershell
node --version
npm --version
```

คำสั่งด้านล่างให้เริ่มจากโฟลเดอร์หลัก `CU_Bank` ในแต่ละ Terminal

## 2. ตั้งค่า Backend

สร้างไฟล์ `backend/config/config.env` หากยังไม่มี แล้วกำหนดค่าดังนี้ โดยเปลี่ยน URI และ secret ให้เป็นของเครื่องที่ใช้งาน:

```dotenv
NODE_ENV=development
PORT=4000
MONGO_URI=mongodb://127.0.0.1:27017/cu_bank_test
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRE=30d
JWT_COOKIE_EXPIRE=30
```

ตัวอย่าง URI นี้ใช้ MongoDB ในเครื่อง จึงต้องเปิดบริการ MongoDB ก่อน หากใช้ Atlas ให้ใส่ connection string ของฐานข้อมูลนั้น และตั้งค่า database user กับ network access ให้เชื่อมต่อได้

ใช้ฐานข้อมูลสำหรับทดสอบ เพราะ Cypress สร้างบัญชีและทำธุรกรรมจริง ข้อมูลจะยังอยู่หลังทดสอบเสร็จ อย่าใช้ฐานข้อมูล production และอย่าเผยแพร่ไฟล์ `config.env` ที่มีรหัสลับ

## 3. Terminal 1: รัน Backend

```powershell
cd backend
npm ci
npm start
```

รอให้แสดงว่าเชื่อมต่อ MongoDB สำเร็จและ server ทำงานที่พอร์ต `4000` จากนั้นเปิด Terminal นี้ค้างไว้

- API: `http://localhost:4000/api/v1`
- ใช้ `npm run dev` แทน `npm start` ได้เมื่อต้องการให้ nodemon รีสตาร์ตเมื่อแก้ไฟล์
- ต้องรันจากโฟลเดอร์ `backend` เพื่อให้โปรแกรมอ่าน `./config/config.env` ได้

## 4. Terminal 2: รัน Frontend

เปิด Terminal ใหม่ที่โฟลเดอร์หลัก แล้วรัน:

```powershell
cd frontend
npm ci
npm start
```

รอ compile สำเร็จ แล้วเปิด `http://localhost:3000` โดยเปิด Terminal นี้ค้างไว้เช่นกัน

โปรเจกต์กำหนด URL ของ API และ CORS ไว้สำหรับ Frontend พอร์ต `3000` กับ Backend พอร์ต `4000` หากพอร์ตถูกใช้งานอยู่ ให้หยุดโปรแกรมที่ใช้พอร์ตนั้นก่อน ไม่เลือกเปลี่ยนพอร์ต Frontend อัตโนมัติ

## 5. Terminal 3: รัน Cypress

เปิด Terminal ใหม่ที่โฟลเดอร์หลัก หลัง Backend และ Frontend พร้อมใช้งานแล้ว:

```powershell
cd cypress
npm ci
npx cypress verify
```

### เปิดหน้าจอทดสอบเพื่อดูแต่ละขั้นตอน

```powershell
npm run test:open
```

1. เลือก **E2E Testing**
2. เลือกเบราว์เซอร์ แล้วกด **Start E2E Testing**
3. เลือก `spec.cy.js` เพื่อรันชุดทดสอบ scenarios S1–S8

### รันชุดทดสอบผ่าน Terminal

```powershell
npm test
```

คำสั่งนี้รันเฉพาะ `cypress/e2e/spec.cy.js` เมื่อจบจะแสดงจำนวน passing/failing หากมีเคสไม่ผ่าน คำสั่งจะคืน exit code ที่ไม่ใช่ 0 และบันทึกภาพไว้ใน `cypress/cypress/screenshots/` เมื่ออ้างจากโฟลเดอร์หลัก

ชุด regression สำหรับการ reload หน้าแยกต่างหาก รันได้ด้วย:

```powershell
npm run test:reload
```

เทสสร้างบัญชีใหม่ผ่าน API และใช้ UI สำหรับ login กับธุรกรรมที่ทดสอบ จึงไม่ต้องสมัครบัญชีด้วยตัวเองก่อนรัน ผลทดสอบล้มเหลวอาจหมายถึงพฤติกรรมแอปไม่ตรง expected result ให้ดู assertion และภาพหน้าจอประกอบ

## 6. การรันครั้งถัดไปและหยุดโปรแกรม

หลังติดตั้ง dependencies แล้ว ครั้งถัดไปเปิด 3 Terminal และรันตามลำดับ:

| ลำดับ | โฟลเดอร์ | คำสั่ง |
| --- | --- | --- |
| 1 | `backend` | `npm start` |
| 2 | `frontend` | `npm start` |
| 3 | `cypress` | `npm run test:open` หรือ `npm test` |

ไม่จำเป็นต้องรัน `npm ci` ทุกครั้ง ใช้เมื่อเพิ่งดาวน์โหลดโปรเจกต์หรือมีการเปลี่ยน dependencies/lockfile เมื่อต้องการหยุด server ให้กด `Ctrl+C` ใน Terminal ของแต่ละส่วน และปิดหน้าต่าง Cypress

## 7. แก้ปัญหาที่พบบ่อย

### ไม่มี Node.js หรือเรียก `node` / `npm` ไม่ได้

หากพบข้อความ `node is not recognized`, `npm is not recognized` หรือ `The term 'node' is not recognized` ให้ทำดังนี้:

1. ดาวน์โหลดตัวติดตั้ง Windows จาก [เว็บไซต์ Node.js](https://nodejs.org/en/download) โดยเลือกเวอร์ชันที่ตรงกับเงื่อนไขของโปรเจกต์ `>=20 <26`
2. ติดตั้งให้ครบ รวม npm และตัวเลือกเพิ่ม Node.js ลงใน `PATH`
3. ปิดและเปิด VS Code กับ Terminal ใหม่ เพื่อโหลด `PATH` ที่อัปเดต
4. ตรวจสอบอีกครั้ง:

```powershell
node --version
npm --version
```

เมื่อทั้งสองคำสั่งแสดงเลขเวอร์ชันแล้ว จึงเริ่มขั้นตอนติดตั้ง dependencies และรันโปรแกรมได้ หากติดตั้งแล้วแต่ยังเรียกไม่ได้ ให้ตรวจว่าโฟลเดอร์ติดตั้ง Node.js อยู่ใน `PATH` โดยตำแหน่งปกติบน Windows คือ `C:\Program Files\nodejs\` และเปิด Terminal ใหม่หลังแก้ไข

### ปัญหาระหว่างรันโปรแกรม

| อาการ | วิธีตรวจสอบ |
| --- | --- |
| Backend เชื่อมต่อฐานข้อมูลไม่ได้ | ตรวจ `MONGO_URI`, บริการ MongoDB หรือสิทธิ์และ network access ของ Atlas |
| Login หรือธุรกรรมเรียก API ไม่ได้ | ตรวจว่า Backend ยังทำงานที่พอร์ต `4000` และ Frontend อยู่ที่ `http://localhost:3000` |
| `EADDRINUSE` หรือพอร์ตถูกใช้งาน | หยุด server ตัวเดิมที่ใช้พอร์ต `3000`/`4000` แล้วรันใหม่ |
| Cypress แจ้งว่าเข้า baseUrl ไม่ได้ | รอ Frontend compile เสร็จ และลองเปิด `http://localhost:3000` เองก่อน |
| ไม่พบ Cypress binary | รัน `npx cypress install` แล้ว `npx cypress verify` จากโฟลเดอร์ `cypress` |
| Cypress/Electron เปิดไม่ขึ้นในบาง environment | ล้างตัวแปรด้วยคำสั่งด้านล่างใน Terminal ปัจจุบัน แล้วลองเปิดใหม่ |

```powershell
Remove-Item Env:ELECTRON_RUN_AS_NODE -ErrorAction SilentlyContinue
npm run test:open
```

หาก PowerShell บล็อก `npm.ps1` สามารถเรียก `npm.cmd` แทน `npm` และ `npx.cmd` แทน `npx` ในคำสั่งข้างต้นได้
