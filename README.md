# เพชรพระอุมา — หนังสือเสียง

AI-generated Thai audiobook ใช้ ElevenLabs Dialogue V3

## โครงสร้าง
```
src/
  text-original/  — text ต้นฉบับ (ไทยโบราณ)
  text-fixed/     — text แก้แล้ว (ไทยปัจจุบัน)
  audio/          — MP3 files จาก TTS
episodes/         — ตอนที่แบ่งแล้ว (text + audio)
web/              — web player สำหรับฟัง
```

## วิธีทำ
1. แก้ text ไทยโบราณ → ไทยปัจจุบัน (เติมสระ/วรรณยุกต์)
2. แบ่งตอนละ ~30 นาที จบแบบไม่ขาด
3. Gen เสียง ElevenLabs dialogue-v3 voice Brian
4. สร้าง web player
5. ทำไปเรื่อยๆ จนจบเล่ม (11 บท)

## Progress
- [ ] บทที่ 1
- [ ] บทที่ 2
- [ ] บทที่ 3
- [ ] บทที่ 4
- [ ] บทที่ 5
- [ ] บทที่ 6
- [ ] บทที่ 7
- [ ] บทที่ 8
- [ ] บทที่ 9
- [ ] บทที่ 10
- [ ] บทที่ 11
