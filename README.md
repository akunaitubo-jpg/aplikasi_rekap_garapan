# Rekap Garapan — dashboard read-only
1. Upload isi folder ini ke repository GitHub.
2. Buat project Vercel dari repository, Framework Preset Other.
3. Di Google Cloud, aktifkan Google Sheets API dan buat service account. Bagikan spreadsheet Rekap Garapan kepada email service account sebagai Viewer.
4. Di Vercel Settings > Environment Variables, isi SHEET_ID dengan ID spreadsheet Rekap Garapan (bukan spreadsheet Data Outlet ARC), dan GOOGLE_SERVICE_ACCOUNT_JSON dengan isi JSON credential service account. Jangan commit credential ke GitHub.
5. Deploy ulang. Dashboard mengambil data Log_Kerja A:R dan Master A:Z. Filter berasal dari nilai aktual Log_Kerja; Master dibaca tetapi belum dipakai untuk normalisasi. Baris pertama diasumsikan header, ID wajib terisi. Durasi memakai kolom K dalam detik; revisi dihitung jika kolom M > 0. Refresh setiap 60 detik, bukan push realtime.
PENTING: endpoint dan dashboard tidak memiliki login. Aktifkan proteksi akses deployment Vercel sebelum memakai data internal; tanpa proteksi, siapa pun yang dapat membuka URL dapat membaca data. Jangan gunakan deployment publik untuk data sensitif.
Belum diuji dengan spreadsheet asli atau deployment Vercel. Tidak ada data contoh.
