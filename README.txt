PANDUAN UPLOAD & INSTALL (Dandiy_official PWA)
=============================================

Isi paket:
- index.html          (halaman utama + registrasi Service Worker & meta PWA)
- manifest.json       (konfigurasi nama, warna, ikon, tampilan standalone)
- sw.js               (Service Worker untuk cache offline)
- icons/icon-192.png  (ikon aplikasi 192x192)
- icons/icon-512.png  (ikon aplikasi 512x512)

Cara 1: Install Langsung di Android (Gratis, Tanpa APK)
1. Ekstrak seluruh isi ZIP ini ke satu folder.
2. Upload folder tersebut ke Netlify Drop (https://app.netlify.com/drop), Vercel, atau GitHub Pages.
3. Buka link HTTPS yang didapat menggunakan Google Chrome di HP Android.
4. Ketuk menu titik tiga (⋮) di pojok kanan atas -> pilih "Tambahkan ke layar utama" atau "Install app".

Cara 2: Ubah Jadi File .APK Menggunakan PWABuilder
1. Setelah PWA online di link HTTPS (dari Cara 1), buka https://www.pwabuilder.com.
2. Tempel URL HTTPS Anda -> klik Start.
3. Pilih menu "Package For Stores" -> "Android" -> Download file .apk / .aab.
