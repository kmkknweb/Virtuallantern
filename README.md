# แสงแห่งศรัทธา 2570
1. แตก ZIP แล้วอัปโหลดไฟล์และโฟลเดอร์ทั้งหมดไป GitHub repository โดย index.html อยู่ระดับบนสุด
2. Settings > Pages > Deploy from a branch > main / root > Save
3. เปิด script.google.com สร้างโปรเจกต์ วาง backend/Code.gs ใน Code.gs แล้ว Run setup อนุญาตสิทธิ์ ดู URL ตารางและโฟลเดอร์ใน Execution log
4. Deploy > New deployment > Web app > Execute as Me > Who has access Anyone. คัดลอก URL /exec ใส่ config.js แล้ว commit
5. ตรวจสอบหน้าเว็บว่าดึงข้อมูลได้จริง (การเรียกข้าม origin อาจถูกจำกัดโดย Google หรือเบราว์เซอร์ ต้องทดสอบก่อนเปิดจริง) ตรวจสอบ QR และบัญชีด้วยแอปธนาคารก่อนเปิดรับเงิน
6. Run openDonations เพื่อเปิดรับ; closeDonations เพื่อปิด
7. ฝ่ายการเงินใช้ Google Sheets ส่วนตัว: เปิดสลิปด้วย https://drive.google.com/open?id= ตาม Slip ID ตรวจยอดจริงกับธนาคาร ตรวจเลขอ้างอิงไม่ซ้ำ กรอก Bank reference แล้วเปลี่ยน Status เป็น APPROVED หรือ REJECTED หากไม่ผ่าน ห้ามแชร์ตารางหรือโฟลเดอร์สลิปสาธารณะ
8. ผู้บริจาคเก็บรหัสติดตามส่วนตัวเพื่อออกใบอนุโมทนา PNG หลังอนุมัติ

ข้อจำกัด: ยังไม่ได้ทดสอบ deployment จริง ไม่มีหน้าผู้ดูแลแยก ใช้ Sheets โดยตรง ไม่มีการตรวจสลิปกับธนาคารอัตโนมัติ ไม่มี rate limit/CAPTCHA สำหรับการอัปโหลดสาธารณะ ควรเพิ่มก่อนประชาสัมพันธ์วงกว้าง และกำหนดนโยบายเก็บ/ลบสลิปและข้อมูลส่วนบุคคล ใบอนุโมทนาไม่ใช่เอกสารลดหย่อนภาษี
