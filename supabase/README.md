# Supabase setup

## สร้างโปรเจกต์ (Free)

1. เปิด https://supabase.com/dashboard
2. Sign in (GitHub / email)
3. **New project**
   - Name: `wholesale-shop`
   - Database password: เก็บไว้ในที่ปลอดภัย (ไม่ใส่ git)
   - Region: เลือกใกล้ เช่น `Southeast Asia (Singapore)`
   - Plan: **Free**
4. รอโปรเจกต์พร้อม (~1–2 นาที)
5. ไปที่ **Project Settings → API** คัดลอก:
   - Project URL → `SUPABASE_URL`
   - `anon` `public` key → `SUPABASE_ANON_KEY`
   - `service_role` key → `SUPABASE_SERVICE_ROLE_KEY` (ใช้เฉพาะ backend/admin อย่าใส่ในแอปลูกค้า)
6. คัดลอก `.env.example` เป็น `.env` แล้ววางค่า

## CLI (หลังติดตั้ง `supabase`)

```bash
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase db pull   # หรือเริ่มจาก migrations ใน repo นี้ทีหลัง
```

## สถานะใน repo นี้

ดูไฟล์ `PROJECT.md` ในโฟลเดอร์นี้ หลังสร้างโปรเจกต์บน dashboard แล้ว
