# 🚀 Panduan Deploy ke Vercel

## Perencanaan Kokurikuler — Kurikulum Berbasis Cinta (KBC)

---

## Prasyarat

1. **Akun GitHub** — [github.com](https://github.com)
2. **Akun Vercel** — [vercel.com](https://vercel.com) (gratis, login dengan GitHub)
3. **Node.js 18+** — [nodejs.org](https://nodejs.org) (untuk development lokal)

---

## Cara 1: Deploy Langsung dari GitHub (Direkomendasikan)

### Langkah 1 — Upload ke GitHub

```bash
# 1. Buat repository baru di GitHub (misal: rpp-kokurikuler-kbc)

# 2. Clone atau inisialisasi repository
git init
git add .
git commit -m "Initial commit - RPP Kokurikuler KBC"

# 3. Hubungkan dengan remote repository
git remote add origin https://github.com/USERNAME/rpp-kokurikuler-kbc.git
git branch -M main
git push -u origin main
```

### Langkah 2 — Hubungkan ke Vercel

1. Buka [vercel.com/new](https://vercel.com/new)
2. Klik **"Import Git Repository"**
3. Pilih repository **rpp-kokurikuler-kbc**
4. Vercel akan otomatis mendeteksi framework **Vite**
5. Pastikan konfigurasi:

   | Setting | Nilai |
   |---------|-------|
   | Framework Preset | **Vite** |
   | Build Command | `npm run build` |
   | Output Directory | `dist` |
   | Install Command | `npm install` |

6. Klik **"Deploy"**
7. Tunggu 1-2 menit sampai deploy selesai ✅

### Langkah 3 — Akses Aplikasi

Setelah deploy berhasil, aplikasi bisa diakses di:
```
https://rpp-kokurikuler-kbc.vercel.app
```

> **Catatan:** Nama subdomain bisa disesuaikan di Settings → Domains

---

## Cara 2: Deploy via Vercel CLI

### Langkah 1 — Install Vercel CLI

```bash
npm install -g vercel
```

### Langkah 2 — Login

```bash
vercel login
```

### Langkah 3 — Deploy

```bash
# Di folder project
vercel

# Ikuti pertanyaan:
# ? Set up and deploy? → Y
# ? Which scope? → (pilih akun Anda)
# ? Link to existing project? → N
# ? Project name? → rpp-kokurikuler-kbc
# ? Directory? → ./
# ? Override settings? → N
```

### Langkah 4 — Deploy ke Production

```bash
vercel --prod
```

---

## Cara 3: Deploy Manual (Upload dist)

### Langkah 1 — Build Lokal

```bash
# Install dependencies
npm install

# Build project
npm run build
```

### Langkah 2 — Upload

1. Buka [vercel.com/new](https://vercel.com/new)
2. Drag & drop folder **`dist/`** ke halaman Vercel
3. Tunggu deploy selesai ✅

---

## ⚙️ Konfigurasi yang Sudah Disiapkan

### `vercel.json`
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

File ini memastikan:
- ✅ Vercel menggunakan Vite sebagai framework
- ✅ Build command: `npm run build`
- ✅ Output dari folder `dist/`
- ✅ SPA routing (semua URL diarahkan ke `index.html`)

---

## 🔄 Auto Deploy (CI/CD)

Setelah terhubung dengan GitHub, setiap **push ke branch `main`** akan otomatis trigger deploy baru di Vercel.

```bash
# Setiap kali ada perubahan:
git add .
git commit -m "Update fitur XYZ"
git push origin main
# → Vercel otomatis deploy ulang!
```

---

## 🌐 Custom Domain (Opsional)

1. Buka **Vercel Dashboard** → Project → **Settings** → **Domains**
2. Tambahkan domain kustom (misal: `rpp.madrasah.sch.id`)
3. Ikuti instruksi DNS:
   - **CNAME**: `rpp` → `cname.vercel-dns.com`
   - Atau **A Record**: `76.76.21.21`
4. SSL otomatis aktif ✅

---

## 📋 Troubleshooting

### Build Gagal?
```bash
# Pastikan build lokal berhasil dulu:
npm install
npm run build
```

### Error "Module not found"?
```bash
# Hapus node_modules dan install ulang:
rm -rf node_modules package-lock.json
npm install
npm run build
```

### Halaman Blank setelah Deploy?
- Pastikan `vercel.json` sudah ada di root project
- Cek apakah `outputDirectory` di Vercel = `dist`
- Pastikan `index.html` ada di folder `dist/` setelah build

### Environment Variables?
Aplikasi ini **tidak memerlukan** environment variable apapun karena semua data disimpan di browser (localStorage).

---

## 📁 Struktur Project

```
rpp-kokurikuler-kbc/
├── index.html              # Entry point HTML
├── package.json            # Dependencies
├── tsconfig.json           # TypeScript config
├── vite.config.ts          # Vite config
├── vercel.json             # Vercel deploy config
├── DEPLOY.md               # Panduan ini
└── src/
    ├── App.tsx             # Komponen utama
    ├── main.tsx            # Entry point React
    ├── index.css           # Global styles + Tailwind
    ├── components/
    │   ├── AIGenerator.tsx       # AI Generator RPP
    │   ├── ContohLengkap.tsx     # Contoh dokumen
    │   ├── DocumentPreview.tsx   # Preview & cetak
    │   ├── FormSection.tsx       # Komponen form
    │   ├── Header.tsx            # Header navigasi
    │   ├── KelasSelector.tsx     # Selector kelas
    │   ├── KokurikulerForm.tsx   # Form utama RPP
    │   ├── ProgressBar.tsx       # Progress kelengkapan
    │   └── TemaSelector.tsx      # Selector tema
    ├── data/
    │   ├── aiTemplates.ts        # Template AI & generator
    │   └── panduanKurikulum.ts   # Panduan kurikulum resmi
    ├── types/
    │   └── kokurikuler.ts        # TypeScript types
    └── utils/
        ├── cn.ts                 # Utility class merger
        └── exportWord.ts         # Export ke MS Word
```

---

## ✅ Checklist Sebelum Deploy

- [ ] `npm run build` berhasil tanpa error
- [ ] `vercel.json` ada di root project
- [ ] Repository sudah di-push ke GitHub
- [ ] Akun Vercel sudah terhubung dengan GitHub

---

**Selamat! Aplikasi RPP Kokurikuler KBC siap digunakan oleh guru-guru Madrasah 🎉**
