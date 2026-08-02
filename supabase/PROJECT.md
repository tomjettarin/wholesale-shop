# Supabase project status

Status: **รอสร้างบน Dashboard** (ต้องล็อกอินบัญชี Supabase ของคุณ)

## ทำตอนนี้ (2–5 นาที)

1. เปิด https://supabase.com/dashboard และล็อกอิน
2. กด **New project**
   - **Name:** `wholesale-shop`
   - **Database password:** สร้างรหัสแข็งแรง แล้วเก็บไว้ (ไม่ใส่ git)
   - **Region:** `Southeast Asia (Singapore)` แนะนำ
   - **Plan:** Free
3. รอจนโปรเจกต์ Ready
4. ไป **Project Settings → API** คัดลอกค่าใส่ `.env` ใน root ของ repo นี้:

```bash
cp .env.example .env
# แก้ค่า SUPABASE_URL / SUPABASE_ANON_KEY / SUPABASE_SERVICE_ROLE_KEY
```

5. (ออพชัน) ออก access token ที่ https://supabase.com/dashboard/account/tokens  
   แล้วรันในเทอร์มินัล:

```bash
export SUPABASE_ACCESS_TOKEN=sbp_xxx
supabase link --project-ref YOUR_REF
```

หรือ `supabase login` แล้วทำตามลิงก์ในเบราว์เซอร์

## หลังคุณสร้างเสร็จ

ส่งมาในแชทได้เลย:
- Project URL (หรือ project ref)
- บอกว่าใส่ `.env` แล้ว (ไม่ต้องแปะ service_role key ในแชท)

จะไปขั้นถัดไป: สร้าง schema / migrations ตาม SPEC
