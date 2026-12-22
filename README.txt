PROGRAM BELAJAR 14 HARI — PWA
================================

ISI PAKET
- index.html                 Aplikasi lengkap dengan materi 14 hari
- manifest.webmanifest       Identitas dan konfigurasi instalasi PWA
- sw.js                      Service Worker untuk cache/offline
- icons/                     Ikon aplikasi

PENTING
PWA harus dibuka dari alamat HTTPS (atau localhost saat pengembangan).
Membuka index.html langsung dari file manager tidak akan mengaktifkan
fitur instalasi PWA dan Service Worker.

CARA MENJALANKAN
1. Ekstrak folder Program_Belajar_PWA.
2. Unggah seluruh isi folder (index.html, manifest.webmanifest, sw.js,
   dan folder icons) ke hosting statis yang mendukung HTTPS.
3. Buka alamat HTTPS tersebut dari perangkat.

CONTOH HOSTING
- GitHub Pages
- Netlify
- Cloudflare Pages
Hosting harus menyajikan file manifest.webmanifest dan sw.js dari domain
yang sama dengan index.html.

CARA PASANG DI IPHONE
1. Buka URL HTTPS aplikasi menggunakan Safari.
2. Tekan tombol Share (ikon kotak dengan panah ke atas).
3. Pilih Add to Home Screen / Tambahkan ke Layar Utama.
4. Jika tersedia, aktifkan Open as Web App.
5. Tekan Add.
Catatan: iPhone/iPad umumnya tidak menampilkan prompt instalasi otomatis
seperti Chrome Android. Instalasi dilakukan melalui menu Share Safari.

CARA PASANG DI ANDROID
1. Buka URL HTTPS menggunakan Chrome.
2. Tekan tombol Pasang Aplikasi jika muncul, atau menu ⋮ > Install app /
   Tambahkan ke layar utama.
3. Ikuti instruksi yang muncul.

MODE OFFLINE
- Buka aplikasi saat online untuk pertama kali agar seluruh file inti
  tersimpan di cache.
- Setelah itu, aplikasi dapat dibuka kembali tanpa koneksi internet.
- Progres tersimpan pada penyimpanan browser/perangkat masing-masing.
  Progres tidak otomatis tersinkron antara iPhone dan Android.
- Jangan menghapus data situs/browser jika ingin mempertahankan progres.

PEMBARUAN
Jika ada perubahan aplikasi, versi cache perlu dinaikkan pada baris
CACHE_NAME di sw.js, misalnya dari v1 menjadi v2, lalu unggah ulang.
