# CCTV & Router Monitor — ศูนย์ดาวน์โหลด (Download Portal)

หน้าเว็บไซต์สำหรับแจกจ่ายและดาวน์โหลดชุดติดตั้ง **CCTV & Router Monitor v1.0.0** ครบทุกแพลตฟอร์ม (Windows, Linux 24/7 Server และ Android APK) ออกแบบด้วยระบบดีไซน์จาก `ui-ux-pro-max` (OLED Dark + High-Contrast Light Mode)

## จุดเด่น
- ตรวจจับระบบปฏิบัติการของผู้ใช้อัตโนมัติ พร้อมปุ่มดาวน์โหลดตรงจาก GitHub Releases (`v1.0.0`)
- QR Code สแกนดาวน์โหลดไฟล์ `CCTV-Monitor-Mobile.apk` ลงมือถือ Android ได้ทันที
- แสดงขนาดไฟล์ครบทุกชุด พร้อมปุ่มคัดลอกคำสั่งติดตั้งทีละขั้นและป๊อปอัปขยาย QR Code
- รองรับ 2 ภาษา (ไทย / อังกฤษ), โหมดมืด OLED / โหมดสว่าง และหน้าคู่มือภาพประกอบ (`manual.html`)

## เปิดดูทดสอบในเครื่อง
```bash
node server.js
```
เปิดที่ `http://127.0.0.1:3006/`
