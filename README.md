# ANTRIAN.COM — Project (Frontend + Vercel Node.js OTP Backend)

## Struktur File
- `index.html` — Antarmuka responsif mobile (Pengunjung & Pemilik Usaha)
- `package.json` — Konfigurasi dependensi `nodemailer` untuk Vercel
- `api/send-otp.js` — Serverless function Vercel untuk membuat & mengirim OTP via SMTP
- `api/verify-otp.js` — Serverless function Vercel untuk verifikasi OTP ke Supabase
- `supabase/migrations/001_email_otps.sql` — Skrip SQL pembuatan tabel `email_otps`

## Langkah Setup
1. **Upload Logo:** Letakkan file `1000790250.png` sejajar dengan `index.html`.
2. **Supabase:** Jalankan isi `supabase/migrations/001_email_otps.sql` di SQL Editor.
3. **Vercel Environment Variables:**
   - `SUPABASE_URL`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `OTP_SECRET`
   - `SMTP_HOST` (mis. `smtp.gmail.com`)
   - `SMTP_PORT` (`587`)
   - `SMTP_USER` (email pengirim)
   - `SMTP_PASS` (App Password jika pakai Gmail)
4. **Redeploy** proyek di Vercel.
