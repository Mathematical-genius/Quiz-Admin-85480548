MKM QUIZ V28 — Full / Admin + Student
วิธีติดตั้ง GitHub Pages: แตก ZIP และอัปโหลดไฟล์/โฟลเดอร์ทั้งหมดให้ index.html อยู่ที่ root (หรือ publishing source เดิม) เปิด Settings > Pages > Deploy from a branch > main / (root)
ใช้ Firebase project และ appId เดิมจาก V27.6 ไม่ต้องสร้างฐานข้อมูลใหม่
เปิดผ่าน HTTPS หรือ localhost (ES modules ไม่รองรับ file:// โดยทั่วไป) สำหรับเปิดไฟล์เดี่ยวแบบเดิม ใช้รุ่น Single HTML
ห้ามเอา ZIP Full ไปทับ ZIP Student หรือกลับกันใน repo เดียวโดยไม่ลบไฟล์เก่าที่ไม่ใช้; ใช้ repo แยกสำหรับครูและนักเรียน
ภาพตัวละครและ CSS เป็นไฟล์ภายใน repo; Formula engine และ Live renderer โหลดแบบ on-demand
ไลบรารี Firebase, Tailwind, MathJax และเครื่องมือ CDN ยังต้องใช้อินเทอร์เน็ต
Full: เก็บการทำงาน Admin และ Student เดิม คีย์ AI ในแอปเดิมไม่ใช่ความลับเมื่อเผยแพร่ขึ้นเว็บ ให้จำกัดคีย์/ใช้ Backend proxy และ Firebase Security Rules; ห้ามพึ่งการซ่อนหน้าจอเป็นการอนุญาตสิทธิ์
