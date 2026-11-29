# Financial Freedom — Aplikasi Roadmap Deposito

Aplikasi web keluarga untuk memantau perjalanan menuju **financial freedom: return deposito bersih Rp10 juta/bulan** (deposito Rp2 miliar).

## Isi aplikasi
- **Beranda** — total aset likuid, progress deposito (target antara Rp1 M, utama Rp2 M), saham (target Rp250 jt), kas, posisi aset & utang (total aset, sisa utang, ekuitas, DER), jadwal pembayaran utang, dan grafik riwayat aset likuid.
- **Update** — form update bulanan (deposito, saham, kas, tabungan bulan ini) dan penanda status pembayaran utang (Lunas / batalkan). Semua tersimpan ke Google Sheets.
- **Rencana** — rencana besar (menghidupkan TOTA Cafe & Resto, kolam renang, peternakan ayam digital), potensi sewa tanah & bangunan (estimasi + patokan formula Pergub Sumut 12/2024 + pembanding pasar), dan status penawaran sewa berjalan beserta simulasi dampaknya ke deposito.

## Sumber data
Google Sheets **"Tracker Keuangan Bulanan"** (folder Drive *Financial Freedom*), dijembatani oleh Google Apps Script Web App (`Code.gs` di folder proyek lokal `~/workspace/financial-freedom-app/`). Aplikasi dibuka dengan **kode akses keluarga** (tersimpan di Script Properties sebagai `SYNC_KEY`, dimasukkan sekali per perangkat).

## Teknologi
Satu file `index.html` (HTML/CSS/JS murni, tanpa build), di-host di GitHub Pages.
