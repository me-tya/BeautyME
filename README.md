# BeautyME v1.7 🎀

Beauty diary: katalog harga, stok & EXP/PAO, analitik belanja, OCR screenshot dan bukti pembelian.

## GitHub Pages
Settings → Pages → Deploy from a branch → main → / (root).

## Firebase (project terpisah)
1. Di https://console.firebase.google.com buat project BeautyME dan daftarkan Web app.
2. Authentication → Sign-in method → Google → Enable. Authentication → Settings → Authorized domains: tambahkan `me-tya.github.io`.
3. Buat Cloud Firestore database (production mode). Salin isi `firestore.rules` ke Firestore → Rules → Publish. Rules hanya mengizinkan pemilik UID mengakses data sendiri. Jangan menambahkan allow read/write publik.
4. Opsional: pasang field exemption dalam firestore.indexes.json melalui Firebase CLI untuk menghindari indexing body chunk yang tidak diperlukan.
5. Salin konfigurasi Web app (apiKey, authDomain, projectId, appId, messagingSenderId) ke BeautyME → Pengaturan → Konfigurasi Firebase. Agar semua perangkat otomatis mengetahui project yang sama, isi objek konfigurasi publik dalam firebase-config.js; jangan memasukkan service-account key.
6. Masuk Google. Jika cloud masih kosong, konfirmasi penyalinan data lokal. Jika cloud sudah berisi data, data cloud dimuat tanpa menimpa cloud dengan seed. Gunakan akun Google yang sama di perangkat lain.

## Sinkronisasi dan privasi
Data lokal lama tetap tersedia saat keluar akun. Cloud dipisahkan per UID. Foto produk dan bukti transaksi disimpan sebagai potongan JSON di Firestore, tanpa Cloud Storage. Limit implementasi ini 4 MB JSON UTF-8 dan 24 potongan. Kompres foto atau ekspor backup bila mendekati limit. Firestore transaksi membandingkan revisi server sebelum menulis; potongan yang berubah saja ditulis, sehingga tidak otomatis menimpa revisi lebih baru. Saat konflik, backup JSON perubahan lokal, kemudian muat ulang cloud dan lakukan rekonsiliasi manual. Perubahan offline disimpan dalam cache tab/akun jika storage browser cukup; klik Sinkron sekarang atau sambungkan kembali internet. Jangan bersihkan data browser sebelum perubahan tersinkron. Gunakan ekspor JSON secara berkala. Belum ada pengujian live terhadap project Firebase pemilik.

## Data pribadi
Repository publik tidak memuat stok keluarga, foto, atau bukti belanja pribadi. Impor JSON melalui menu yang sesuai.
