# Wholesale Shop

ที่ทำงานหลักของระบบร้านขายส่ง (แอป Flutter + หลังบ้าน + Supabase)

## เอกสาร (อ่านก่อนเริ่มงาน)

| ไฟล์ | เนื้อหา |
|------|---------|
| [docs/SPEC.md](./docs/SPEC.md) | รีไควเมนต์ / ฟีเจอร์ |
| [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) | สแตก + ค่าใช้จ่าย |
| [docs/decisions.md](./docs/decisions.md) | คำตอบธุรกิจที่ล็อกแล้ว |
| [docs/AGENTS.md](./docs/AGENTS.md) | คู่มือ agent |

สำเนาอ่านเร็วที่ root: `SPEC.md`, `ARCHITECTURE.md`, `decisions.md`, `AGENTS.md`

## โครงสร้างที่จะมี

```
wholesale-shop/
  docs/           # สเปกและเอกสาร
  supabase/       # migrations, config
  apps/
    mobile/       # Flutter (staff + customer)
    admin/        # หลังบ้านเว็บ (ภายหลัง)
```

## Setup เร็ว

1. อ่าน `docs/SPEC.md` + `docs/ARCHITECTURE.md`
2. มีโปรเจกต์ Supabase Free แล้วใส่ค่าใน `.env` (ดู `.env.example`)
3. (ถัดไป) สร้างแอป Flutter ใน `apps/mobile`

## สแตกที่ล็อก

- Mobile: Flutter (iOS + Android) แอปเดียวแบ่ง role
- Backend: Supabase (Auth + Postgres + Storage)
- ราคา: ตาม member level ที่ร้านตั้ง (แบบ A) — ลูกค้าไม่เห็น level
