MONEYFLOW — PWA OFFLINE

ISI FOLDER
- index.html: aplikasi
- manifest.webmanifest: identitas aplikasi untuk instalasi
- sw.js: cache agar shell aplikasi dapat dibuka offline
- icons/: ikon aplikasi

CARA MENJALANKAN
1. Upload seluruh isi folder ini ke hosting statis yang mendukung HTTPS, misalnya Netlify atau Vercel.
2. Buka URL HTTPS dari Chrome Android.
3. Pilih menu browser > "Tambahkan ke layar utama" atau "Install app".
4. Setelah aplikasi berhasil dibuka sekali dan aset tercache, aplikasi dapat dibuka offline.

CATATAN
- PWA membutuhkan HTTPS (atau localhost) agar service worker aktif. Membuka index.html langsung dari file manager tidak mengaktifkan instalasi/offline PWA.
- Data transaksi disimpan di localStorage browser pada perangkat tersebut.
- Buat backup JSON secara berkala melalui menu Backup. Ekspor CSV tersedia untuk spreadsheet.
- Jika data browser dihapus, data aplikasi dapat hilang. Pulihkan dari file backup JSON.
- Versi awal ini menyimpan data lokal, tanpa akun, sinkronisasi cloud, atau enkripsi khusus.
