# DepoTrack – Depo & Envanter Takip

Next.js 14 (App Router) • Supabase PostgreSQL • Prisma • Tailwind CSS • shadcn/ui • Server Actions

Apple / Linear tarzı, kurumsal, responsive.

### Özellikler
- Malzeme CRUD, stok +/- , arama/filtre
- Kritik Stok Uyarıları – Dashboard üstünde
- Öğrenci Talep Sistemi – `StudentRequest`, teslim edince stoktan otomatik düşer
- Sağ Sipariş/Eksik Paneli – kritik stoklar otomatik listelenir, CSV export
- Tam responsive (mobil + masaüstü)

---

## 1. Kurulum

```bash
# 1. Next.js projesi
npx create-next-app@latest depo-envanter --typescript --tailwind --eslint --app
cd depo-envanter

# 2. shadcn/ui init
npx shadcn-ui@latest init -d

# 3. Gerekli paketler
npm install prisma @prisma/client zod sonner @tanstack/react-query zustand lucide-react class-variance-authority tailwind-merge tailwindcss-animate jspdf jspdf-autotable xlsx

npm install -D tsx @types/jspdf

# 4. Prisma init
npx prisma init
```

`prisma/schema.prisma` dosyasını bu repodaki versiyon ile değiştirin.

## 2. Supabase Veritabanı

1. https://supabase.com → New Project
2. Project Settings → Database → Connection string → **Transaction / Session Pooler**
   - `DATABASE_URL` = Pooler (6543, pgbouncer=true)
   - `DIRECT_URL` = Direct (5432)
3. `.env.local` oluştur:
```
DATABASE_URL="postgresql://postgres.xxx:xxx@aws-0-eu-central-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.xxx:xxx@aws-0-eu-central-1.pooler.supabase.com:5432/postgres"
```
4. Şemayı push et:
```
npx prisma db push
npm run db:seed   # örnek veriler
npm run dev
```

http://localhost:3000

## 3. Proje Yapısı

```
app/
  layout.tsx          # Sol menü / Orta içerik / Sağ Order Panel
  page.tsx            # Dashboard + Kritik Stok Uyarıları
  malzemeler/page.tsx # Malzeme tablosu CRUD
  talepler/page.tsx   # Öğrenci Talepleri
components/
  critical-stock-alerts.tsx
  material-table.tsx
  order-panel.tsx
  material-form.tsx
  request-form.tsx
  ui/  # shadcn
lib/actions/materials.ts  # Tüm Server Actions
prisma/schema.prisma
```

## 4. Vercel & GitHub Deploy

```bash
git init
git add .
git commit -m "feat: DepoTrack initial"
gh repo create depo-envanter --public --source=. --push
```
Vercel:
1. vercel.com → Add New → Import Git Repository
2. Framework: **Next.js** (otomatik)
3. Environment Variables:
   - `DATABASE_URL` = Supabase Pooler URL
   - `DIRECT_URL` = Supabase Direct URL
4. Deploy

İlk deploy sonrası Supabase'de şemayı push etmek için local'den:
```
npx prisma db push
```
Veya Vercel Build Command'ına `prisma migrate deploy` ekleyebilirsiniz.

Prisma Accelerate kullanmıyorsanız, Vercel Serverless için Pooler URL şarttır.

---

MIT
