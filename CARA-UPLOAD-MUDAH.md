# 🚀 CARA UPLOAD PALING MUDAH (Tanpa Terminal/Git)

---

## Metode: Upload langsung ke GitHub via Browser

### LANGKAH 1 — Buat Akun & Repository

1. Buka **[github.com](https://github.com)** → Daftar / Login
2. Klik tombol **+** (pojok kanan atas) → **New repository**
3. Isi:
   - Repository name: **rpp-kokurikuler-kbc**
   - Pilih: **Public**
   - ✅ Centang **"Add a README file"**
4. Klik **Create repository**

---

### LANGKAH 2 — Upload File Satu Per Satu

Di halaman repository yang baru dibuat:

1. Klik tombol **"Add file"** → **"Upload files"**
2. Dari platform ini, download semua file yang dibutuhkan
3. Upload file-file berikut ke GitHub:

#### File di Root (drag langsung):
```
index.html
package.json
tsconfig.json
vite.config.ts
vercel.json
.gitignore
```

4. Klik **"Commit changes"**

---

### LANGKAH 3 — Buat Folder & Upload File di dalamnya

GitHub tidak bisa buat folder kosong, jadi cara membuat folder adalah:

1. Klik **"Add file"** → **"Create new file"**
2. Di kolom nama file, ketik: **src/App.tsx**
3. Paste isi file `src/App.tsx`
4. Klik **"Commit changes"**

Ulangi untuk setiap file:

#### Folder `src/` :
```
src/App.tsx
src/main.tsx
src/index.css
```

#### Folder `src/components/` :
```
src/components/AIGenerator.tsx
src/components/ContohLengkap.tsx
src/components/DocumentPreview.tsx
src/components/FormSection.tsx
src/components/Header.tsx
src/components/KelasSelector.tsx
src/components/KokurikulerForm.tsx
src/components/ProgressBar.tsx
src/components/TemaSelector.tsx
```

#### Folder `src/data/` :
```
src/data/aiTemplates.ts
src/data/panduanKurikulum.ts
```

#### Folder `src/types/` :
```
src/types/kokurikuler.ts
```

#### Folder `src/utils/` :
```
src/utils/cn.ts
src/utils/exportWord.ts
```

#### Folder `public/` :
```
public/robots.txt
```

---

### LANGKAH 4 — Deploy ke Vercel

1. Buka **[vercel.com](https://vercel.com)**
2. Klik **"Sign Up"** → **"Continue with GitHub"**
3. Authorize Vercel
4. Klik **"Add New..."** → **"Project"**
5. Cari **rpp-kokurikuler-kbc** → Klik **"Import"**
6. Di halaman konfigurasi:
   - Framework Preset: **Vite** (otomatis terdeteksi)
   - Build Command: **npm run build**
   - Output Directory: **dist**
7. Klik **"Deploy"**
8. Tunggu 1-2 menit → **Selesai!** 🎉

---

## ⚡ METODE PALING CEPAT: Upload ZIP

### Langkah 1 — Download dari platform ini
Klik tombol download/export di platform ini untuk mendapatkan semua file.

### Langkah 2 — Extract ZIP dan bersihkan
Pastikan struktur folder seperti ini:
```
rpp-kokurikuler-kbc/
├── .gitignore
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── vercel.json
├── public/
│   └── robots.txt
└── src/
    ├── App.tsx
    ├── main.tsx
    ├── index.css
    ├── components/ (9 file .tsx)
    ├── data/ (2 file .ts)
    ├── types/ (1 file .ts)
    └── utils/ (2 file .ts)
```

⛔ Pastikan TIDAK ADA folder `node_modules/` dan `dist/`

### Langkah 3 — Upload ke GitHub
1. Buka repository di GitHub
2. Klik **"Add file"** → **"Upload files"**
3. Drag semua file dan folder sekaligus
4. Commit

### Langkah 4 — Deploy ke Vercel
(Sama seperti di atas)

---

## 🔧 JIKA VERCEL GAGAL BUILD

### Error umum & solusi:

**1. "Cannot find module"**
→ Pastikan `package.json` sudah ter-upload dengan benar

**2. "Build failed"**
→ Pastikan semua file di folder `src/` sudah lengkap

**3. Halaman blank**
→ Pastikan `vercel.json` ada di root repository

---

**Total file yang harus ada: 27 file**
