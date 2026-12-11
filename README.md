# FileDrop

Berbagi file sementara: upload file, dapat link untuk dibagikan, dan file otomatis terhapus setelah masa berlakunya habis. Dibangun dengan Next.js 14 (App Router), Tailwind CSS, dan Supabase (Postgres + Storage).

## Fitur

- Upload langsung dari browser ke Supabase Storage lewat *signed upload URL* (file tidak lewat server Next.js).
- Masa berlaku link: 1 jam, 24 jam (default), atau 7 hari.
- Link hapus pribadi: token hapus hanya diberikan sekali saat upload; yang disimpan di database hanya hash SHA-256-nya.
- Download lewat signed URL yang berlaku 60 detik, dengan penghitung jumlah download.
- Batas ukuran file, pemblokiran ekstensi berbahaya (`.exe`, `.bat`, `.sh`, `.apk`, dll.), dan rate limit 10 upload / 10 menit per IP.
- Pembersihan file kedaluwarsa otomatis via Vercel Cron (`/api/cleanup`, setiap hari 00:00 UTC).

## Menjalankan secara lokal

Butuh Node.js 18+ dan sebuah project Supabase.

1. Buat **bucket private** di Supabase Storage bernama `filedrop` (atau nama lain, lalu sesuaikan `SUPABASE_BUCKET_NAME`).
2. Jalankan `supabase/migration.sql` di SQL Editor Supabase.
3. Salin konfigurasi lalu isi nilainya:

   ```bash
   cp .env.example .env.local
   ```

4. Install dan jalankan:

   ```bash
   npm install
   npm run dev
   ```

   Buka http://localhost:3000.

## Konfigurasi

| Variable | Keterangan |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | URL project Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | anon key Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | service role key, **hanya dipakai di server**; jangan pernah diekspos ke client |
| `SUPABASE_BUCKET_NAME` | nama bucket Storage (default `filedrop`) |
| `MAX_FILE_SIZE_MB` | batas ukuran yang ditegakkan server (default `50`) |
| `NEXT_PUBLIC_MAX_FILE_SIZE_MB` | batas ukuran yang ditampilkan/dicek di UI; samakan dengan `MAX_FILE_SIZE_MB` |
| `CRON_SECRET` | secret untuk `/api/cleanup` (header `Authorization: Bearer <CRON_SECRET>`) |
| `APP_URL`, `NEXT_PUBLIC_APP_URL` | ada di `.env.example` tapi belum dipakai kode; link share dibuat dari origin browser (`window.location.origin`) |

## API

| Method & path | Fungsi |
|---|---|
| `POST /api/upload` | body `{ filename, mimeType, sizeBytes, expiry }` → `{ signedUploadUrl, storagePath, shareSlug, token }` |
| `GET /api/download/:slug` | → `{ downloadUrl }`; 404 jika tidak ada, 410 jika kedaluwarsa |
| `POST /api/delete` | body `{ slug, token }` → hapus file dan metadata |
| `GET`/`POST /api/cleanup` | hapus semua file kedaluwarsa; butuh `CRON_SECRET` |

Halaman: `/` (upload), `/f/:slug` (download), `/delete/:slug` (hapus).

## Deploy

Siap untuk Vercel: set semua environment variable di atas di dashboard Vercel. `vercel.json` sudah mendaftarkan cron untuk `/api/cleanup`; Vercel otomatis mengirim `CRON_SECRET` sebagai bearer token.

## Catatan

Rate limit disimpan di memori proses, jadi di lingkungan serverless batasnya berlaku per instance, bukan global.
