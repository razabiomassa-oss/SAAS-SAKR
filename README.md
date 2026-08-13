# SAKR Digital — Surat Angkutan Kayu Rakyat

Dashboard fullstack untuk manajemen penerimaan kayu dari masyarakat (SAKR), tracking armada GPS live, manajemen supplier, dan dokumen RJPBB.

## Fitur

- **Penerimaan Kayu (SAKR)** — formulir dokumen 7 bagian (wilayah angkutan, legalitas lahan, klasifikasi 32 jenis kayu, GPS asal kebun, logistik & armada, tujuan pengangkutan) dengan auto-hitung volume dan statistik real-time mengikuti filter aktif
- **Tracking** — peta satelit high-res interaktif (Leaflet + Esri World Imagery), GPS live posisi perangkat (`watchPosition`), marker kebun asal & truk armada, panel peringatan legalitas, deviasi jadwal, dan volume angkutan live
- **Supplier** — profil & identitas, legalitas lahan multi-entri, gambar polygon batas kebun langsung di peta satelit (luas hektar otomatis), manajemen supir & armada, tanda tangan digital (penyimpanan lokal / localStorage)
- **RJPBB** — profil & kapasitas pabrik, spesifikasi mesin, proyeksi keseimbangan bahan baku 5 tahun (surplus/defisit otomatis dari kontrak supplier), matriks sumber pasokan, export dokumen print-friendly

## Stack

- Vite + React 19 + TypeScript
- Tailwind CSS v4, framer-motion, lucide-react
- Leaflet + react-leaflet (peta satelit)
- Supabase (database dokumen SAKR) via Vercel Serverless Functions (`api/`)
- localStorage layer untuk Supplier & RJPBB (siap migrasi ke Supabase)

## Menjalankan Lokal

```bash
npm install
npm run dev
```

Salin `.env.example` menjadi `.env` lalu isi kredensial Supabase Anda:

```
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...
VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
```

## Build & Deploy

```bash
npm run build   # output di dist/
```

Deploy ke Vercel — API routes di folder `api/` otomatis menjadi serverless functions. Set environment variables yang sama di dashboard Vercel.

## Skema Database (Supabase)

- `sakr_dokumen` — dokumen SAKR lengkap (nomor seri, wilayah, pengirim, legalitas, daftar_kayu JSONB, GPS, armada, tujuan, nilai pembayaran)
- `sakr_stats` — konfigurasi statistik dashboard (months, payment_methods JSONB)
