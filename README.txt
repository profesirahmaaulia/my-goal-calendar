MY GOAL CALENDAR — PWA Android

Isi: index.html, manifest.webmanifest, sw.js, ikon aplikasi.
Fitur: kalender bulanan, tambah kegiatan/target lintas kategori, checklist, progres bulanan otomatis, ringkasan kategori, ekspor cadangan JSON, permintaan izin notifikasi.

PENTING: Agar bisa diinstal sebagai aplikasi Android, unggah SELURUH isi folder ini ke hosting HTTPS (misalnya GitHub Pages atau Netlify). File HTML yang dibuka langsung dari folder/WhatsApp tidak dapat diinstal sebagai PWA dan service worker tidak aktif.

Setelah online:
1. Buka URL situs di Google Chrome Android.
2. Menu ⋮ → Instal aplikasi atau Tambahkan ke layar utama.
3. Buka aplikasi, tekan tombol Pengingat, lalu izinkan notifikasi.
4. Tambahkan kegiatan dan jam pengingat.

Catatan pengingat: versi ini memeriksa jam pengingat saat aplikasi terbuka/aktif. Notifikasi yang dijamin tetap berjalan ketika aplikasi tertutup memerlukan backend/push service atau aplikasi Android native dengan penjadwalan lokal. Data disimpan di browser/perangkat; gunakan Ekspor data untuk backup.
