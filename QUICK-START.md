# 🚀 วิธีอัปโหลดไปยัง GitHub Pages (ฉบับย่อ)

## ขั้นตอนที่ 1: สร้าง Repository

1. ไปที่ https://github.com/new
2. ตั้งชื่อ repository เช่น `food-delivery`
3. เลือก **Public**
4. คลิก **Create repository**

## ขั้นตอนที่ 2: อัปโหลดไฟล์

1. คลิก **uploading an existing file**
2. **ลากทุกไฟล์** ในโฟลเดอร์ `food-delivery-complete` มาวาง
   - ต้องอัปโหลดทั้งโฟลเดอร์ `images/` ด้วย!
3. พิมพ์ข้อความ: "Initial commit"
4. คลิก **Commit changes**

## ขั้นตอนที่ 3: เปิดใช้ GitHub Pages

1. ไปที่ **Settings** (ในเมนูบนสุด)
2. เลื่อนลงหา **Pages** (เมนูด้านซ้าย)
3. ตั้งค่า:
   - **Source:** Deploy from a branch
   - **Branch:** main
   - **Folder:** / (root)
4. คลิก **Save**

## ขั้นตอนที่ 4: เข้าชมเว็บไซต์

รอ 1-2 นาที แล้วเปิด:
```
https://[username].github.io/[repository-name]/
```

ตัวอย่าง:
```
https://johndoe.github.io/food-delivery/
```

---

## ✅ เช็คลิสต์

- [ ] อัปโหลดไฟล์ HTML ทั้งหมด (12 ไฟล์)
- [ ] อัปโหลด main.css และ main.js
- [ ] อัปโหลดโฟลเดอร์ images/ (14 รูป)
- [ ] อัปโหลด README.md
- [ ] เปิดใช้ GitHub Pages
- [ ] ทดสอบเว็บไซต์

---

## 🐛 ถ้ามีปัญหา

### รูปภาพไม่แสดง
- ตรวจสอบว่าอัปโหลดโฟลเดอร์ `images/` แล้ว
- ลอง hard reload: Ctrl + Shift + R

### CSS ไม่โหลด
- รอ 2-3 นาที แล้วลองใหม่
- ล้าง cache ของ browser

### หน้าเว็บว่างเปล่า
- ตรวจสอบว่าชื่อไฟล์ `index.html` เป็นตัวพิมพ์เล็กทั้งหมด

---

## 📞 ติดต่อ

หากมีปัญหา ติดต่อ:
- 📧 eprrequiem@gmail.com
- 📱 065-921-9022
