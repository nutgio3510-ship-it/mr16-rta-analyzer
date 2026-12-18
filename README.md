# MR16 RTA Analyzer (Android APK Project - Offline 100%)

โปรเจกต์แยกต่างหากสำหรับสร้างไฟล์ `.apk` บน GitHub Actions (ไม่กระทบระบบ POS เดิม)

## วิธีสร้างไฟล์ .APK
1. สร้าง Repository ใหม่บน GitHub ชื่อ `mr16-rta-analyzer`
2. อัปโหลดไฟล์ทั้งหมดในชุดนี้ขึ้น Repository (อย่าลืมโฟลเดอร์ `.github/workflows/build-apk.yml`)
3. ไปที่แท็บ **Actions** รอให้ระบบ Build ขึ้นเครื่องหมายถูกสีเขียว (3-5 นาที)
4. ดาวน์โหลดไฟล์ `MR16-RTA-Analyzer-APK` จากส่วน **Artifacts** แตกไฟล์แล้วติดตั้ง `app-debug.apk` บนมือถือได้เลย