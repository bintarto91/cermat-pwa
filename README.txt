CERMAT — APLIKASI WEB / PWA (MVP FASE 3)
==========================================
ALAMAT LIVE: https://bintarto91.github.io/cermat-pwa/  (GitHub Pages, HTTPS)


CARA MENJALANKAN
1. Disarankan lewat server statis agar PWA (service worker + install) aktif:
     cd folder ini
     py -m http.server 8000
   lalu buka http://localhost:8000 di Chrome/Edge.
2. Bisa juga dibuka langsung sebagai index.html, tetapi service worker tidak aktif pada file://.
3. Untuk install: tombol "Pasang" di kanan atas / Profil → "Pasang ke layar utama",
   atau menu browser → Tambahkan ke Layar Utama (Chrome) / Share → Add to Home Screen (iOS).

YANG SUDAH LENGKAP
- 8 modul, 31 bab, 16 soal kuis (2 per modul), forum, konsultasi chat, chatbot FAQ + eskalasi tiket,
  webinar, podcast, profil, panel admin demo.
- PWA: manifest dengan ikon 192/512 + maskable, service worker cache versi cermat-v3,
  offline fallback ke halaman utama, notifikasi saat versi baru tersedia, tombol perbarui.
- Status jaringan (online/offline), aria-label pada navigasi, pesan untuk browser tanpa JavaScript.
- Kontrol privasi di Profil: unduh salinan data, hapus data perangkat, keluar cepat.

DATA & BATASAN
- Data demo (nama samaran, progres, skor, forum, tiket) hanya di localStorage browser perangkat ini.
  Tidak ada akun server, tidak ada sinkronisasi antarperangkat, tidak ada notifikasi push.
- Seluruh bab berstatus DRAFT v1 menunggu review ahli. Ini MVP, bukan aplikasi produksi medis.
- Versi produksi multi-pengguna memerlukan backend sesuai ERD/API Fase 2 + domain dan HTTPS
  (lihat panduan Fase 6). Belum dihitung sebagai bagian dari MVP ini.

BERKAS
- index.html      : aplikasi
- manifest.json   : konfigurasi PWA
- sw.js           : service worker
- icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png : ikon

REFERENSI MATERI
- Setiap bab menampilkan 2 sumber rujukan WHO/regulasi pada kartu 'Sumber rujukan'.
- Menu Profil → 'Daftar referensi materi' memuat 10 sumber (R1..R10).
- Daftar lengkap & pemetaan 31 bab: Fase_4_Produksi_Konten/Daftar_Referensi_CERMAT.xlsx
  dan Daftar_Referensi_per_Bab_CERMAT.docx/pdf.
- Referensi adalah dasar edukasi umum; semua bab tetap DRAFT v1 sampai review ahli.

STATUS AKHIR — 14 DESEMBER 2026
================================
SELESAI untuk cakupan MVP/PWA:
- 11 menu/view, 8 modul, 31 bab, 16 kuis, forum, konsultasi, chatbot, jadwal, admin
- 31 bab memuat 2 rujukan; menu Profil -> Daftar referensi materi (R1-R10)
- PWA installable (manifest + ikon), service worker cermat-v3, offline fallback
- Live: https://bintarto91.github.io/cermat-pwa/
- Uji internal pasca-deploy: 11/11 lolos, 0 error konsol

MASIH MENUNGGU MANUSIA (tidak diklaim selesai):
- Data survei/wawancara & validasi SRS 1.0
- Review/paraf ahli atas 31 bab (konten masih DRAFT v1)
- UAT remaja, kontak layanan lokal terverifikasi, tanda tangan BAST
