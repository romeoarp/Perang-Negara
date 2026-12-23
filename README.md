# Perang Negara

Game strategi perang real-time di peta dunia asli. Pilih negaramu, kirim seluruh pasukan ke negara lain, dan kalahkan negara-negara AI yang cerdas.

- **Peta kawasan:** Asia Tenggara & Pasifik, Eropa, atau Dunia.
- **Perang dalam satu negara:** 17 negara dipecah per provinsi atau negara bagian (Indonesia, Malaysia, Amerika Serikat, Tiongkok, India, Brasil, Australia, Jepang, Jerman, Kanada, Meksiko, Korea Selatan, Arab Saudi, Mesir, Nigeria, Afrika Selatan, Argentina).
- Data peta dari Natural Earth (domain publik).
- **Pasukan:** jalan kaki kalau satu daratan, naik kapal kalau menyeberang laut, dan naik pesawat kalau jauh.
- **Lawan:** 1–5 negara AI, dengan tingkat Normal, Sulit, atau Brutal.
- **Gencatan senjata:** 20 detik pertama hanya boleh merebut negara netral.
- **Musik mars perang** yang makin ramai saat perang dimulai (tombol ♪ untuk mematikan).

## Main di browser
Aktifkan **Settings → Pages → Deploy from a branch → `main` / root**, lalu buka
`https://<akun>.github.io/perang-negara/`.

## APK Android
Setiap push ke `main` otomatis membuat APK lewat GitHub Actions.
Unduh `PerangNegara.apk` dari halaman **Releases** (rilis `apk-terbaru`), lalu instal di HP Android. APK baru bisa langsung dipasang di atas versi lama tanpa uninstall.
Kamu perlu mengizinkan "instal dari sumber tidak dikenal".

Untuk build sendiri: buka folder ini di Android Studio, lalu pilih **Build → Build APK(s)**.

## Struktur
- `app/src/main/assets/index.html`: seluruh game (HTML + JavaScript).
- `app/src/main/assets/maps.js`: data peta negara.
- `app/src/main/java/.../MainActivity.java`: pembungkus WebView untuk Android.
- `.github/workflows/build-apk.yml`: build APK otomatis.
