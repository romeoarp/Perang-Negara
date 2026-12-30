# Perang Negara

Game strategi perang real-time di peta dunia asli. Pilih negaramu, kirim seluruh pasukan ke negara lain, dan kalahkan negara-negara AI yang cerdas.

- **Taklukkan Dunia (kampanye):** buka peta dunia, geser dan zoom, lalu ketuk wilayah mana pun yang mau dijajah, dengan urutan bebas. Setiap wilayah berisi kota-kota aslinya (misalnya Jawa Tengah: Semarang, Kendal, Demak, Kudus, …). Ada 31 wilayah provinsi Indonesia dan 167 negara (negara mini digabung dengan tetangganya), total 198 wilayah. Wilayah yang dikuasai berubah biru dan tersimpan.
- **Peta kawasan:** Asia Tenggara & Pasifik, Eropa, atau Dunia.
- **Perang dalam satu negara:** 17 negara dipecah per provinsi atau negara bagian (Indonesia, Malaysia, Amerika Serikat, Tiongkok, India, Brasil, Australia, Jepang, Jerman, Kanada, Meksiko, Korea Selatan, Arab Saudi, Mesir, Nigeria, Afrika Selatan, Argentina).
- **Perang kota:** kota-kota asli di Pulau Jawa, Sumatra, Kalimantan, Sulawesi, Bali & Nusa Tenggara, Maluku & Papua, atau seluruh Indonesia. Wilayah tiap kota adalah daerah terdekat dengan kota itu, dipotong mengikuti garis pantai asli.
- Data peta dari Natural Earth (domain publik). Data kota kampanye dari [GeoNames](https://www.geonames.org/) (CC BY 4.0) lewat paket `all-the-cities`.
- **Pasukan:** jalan kaki kalau satu daratan, naik kapal kalau menyeberang laut, dan naik pesawat kalau jauh.
- **Lawan:** 1–5 AI, dengan tingkat Mudah, Normal, Sulit, atau Brutal. AI tidak bisa membaca gerakanmu: pasukanmu yang baru berangkat baru disadari setelah beberapa jam, dan taksirannya atas kekuatanmu bisa meleset.
- **Waktu dalam hari:** 1 detik = 1 jam, lengkap dengan siang dan malam.
- **Gencatan senjata hari pertama** untuk semua pihak, termasuk AI.
- **AI bermain seperti satu orang:** satu perintah per giliran, dari satu wilayah, dengan pilihan 25/50/75/100% yang sama seperti pemain, tanpa bonus.
- **Alihkan serangan:** kirim lagi dari wilayah yang sama ke sasaran lain, maka tentara yang belum berangkat ikut ke sasaran baru. Pasukan yang sudah berangkat tidak bisa berbalik arah.
- Aplikasi Android dikunci ke posisi tegak (potret).
- **Musik mars perang** yang makin ramai saat perang dimulai (tombol ♪ untuk mematikan).

## Main di browser
Aktifkan **Settings → Pages → Deploy from a branch → `main` / root**, lalu buka
`https://<akun>.github.io/perang-negara/`.

## APK Android
Setiap push ke `main` otomatis membuat APK lewat GitHub Actions.
Unduh `PerangNegara.apk` dari halaman **Releases** (rilis `apk-terbaru`), lalu instal di HP Android. APK baru bisa langsung dipasang di atas versi lama tanpa uninstall.
Kamu perlu mengizinkan "instal dari sumber tidak dikenal".

Untuk build sendiri: buka folder ini di Android Studio, lalu pilih **Build → Build APK(s)**.

## Pembaruan otomatis
Setiap kali dibuka (dan ada internet), aplikasi memeriksa `version.json` di rilis `apk-terbaru`. Kalau ada versi yang lebih baru, aplikasi menawarkan **Perbarui**, mengunduh APK-nya, lalu membuka pemasang Android. Pertama kali, Android akan meminta izin "Instal aplikasi tidak dikenal" untuk Perang Negara.

## Struktur
- `app/src/main/assets/index.html`: seluruh game (HTML + JavaScript).
- `app/src/main/assets/maps.js`: data peta negara.
- `app/src/main/java/.../MainActivity.java`: pembungkus WebView untuk Android.
- `.github/workflows/build-apk.yml`: build APK otomatis.
