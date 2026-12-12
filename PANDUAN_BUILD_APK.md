# Panduan Membuat & Mengoperasikan Aplikasi APK Real Count Pilkades Desa Suntalangu

Paket proyek ini telah disesuaikan sepenuhnya dari file `index.html` Anda agar dapat berjalan sebagai **Aplikasi Android (`.apk`) Online Real-Time** dengan dukungan penuh fitur:
- **Sinkronisasi Real-Time Multi-HP (Firebase Firestore)**: Suara yang diinput petugas KPPS di tiap TPS langsung tampil detik itu juga di HP Admin Panitia Desa dan layar monitor publik.
- **3 Hak Akses Terpisah**:
  1. **Admin Panitia Desa** (PIN Default: `123456`)
  2. **Petugas KPPS / TPS** (Terkunci khusus TPS masing-masing — PIN Default: TPS 01 = `1111`, TPS 02 = `2222`, dst.)
  3. **Mode Publik / Layar Monitor** (Tanpa login, tampilan khusus layar lebar/proyektor desa)
- **Integrasi Native Android (`AndroidBridge`)**:
  - **Export Excel (`.csv`)** langsung tersimpan ke folder **Download** HP Android.
  - **Cetak Berita Acara / Save PDF** terhubung langsung ke dialog cetak Android.
  - **Unggah Foto Calon Kades** langsung dari Galeri HP Android.

---

## Langkah 1: Siapkan Database Cloud Gratis (Firebase Firestore)

Agar seluruh HP petugas TPS dan Admin saling terhubung secara online real-time:
1. Buka [Firebase Console](https://console.firebase.google.com/) dan klik **Add project** (misal: `pilkades-suntalangu-2026`).
2. Masuk ke menu **Build > Firestore Database > Create database**, pilih lokasi terdekat (`asia-southeast2` Jakarta), lalu mulai dalam mode produksi atau test.
3. Pada tab **Rules** di Firestore, pasang aturan berikut agar aplikasi dapat membaca & menyimpan data secara real-time:
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /artifacts/{appId}/public/data/pilkades_suntalangu/{document=**} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```
4. Masuk ke menu **Build > Authentication > Get started**, lalu aktifkan **Anonymous** pada tab *Sign-in method*.
5. Masuk ke **Project Settings (ikon roda gigi) > Your apps > Web (`</>`)**, daftarkan aplikasi web, lalu salin objek `firebaseConfig`.

> **Tips Penting Sebelum Build APK:**
> Anda dapat langsung menempelkan `firebaseConfig` tersebut ke dalam file `android-app/app/src/main/assets/www/index.html` pada baris:
> ```javascript
> const PRESET_APK_FIREBASE_CONFIG = {
>   apiKey: "AIzaSy...",
>   authDomain: "...",
>   projectId: "...",
>   storageBucket: "...",
>   messagingSenderId: "...",
>   appId: "..."
> };
> ```
> Jika diisi di sini sebelum membuat APK, maka **setiap HP yang menginstal APK otomatis langsung terhubung ke server Firebase tanpa perlu pengaturan ulang!** (Jika dikosongkan, Admin tetap bisa mengaturnya kapan saja lewat menu **Pengaturan Sistem & PIN > Atur Koneksi Firebase** di dalam aplikasi).

---

## Langkah 2: Cara Menghasilkan File `.apk`

### Opsi A — Otomatis Tanpa Install Android Studio (Via GitHub Actions — 2 Menit)
1. Buat repositori baru di [GitHub](https://github.com) (boleh *Private* atau *Public*).
2. Ekstrak file ZIP ini dan unggah seluruh isinya (termasuk folder `.github` dan `android-app`) ke repositori GitHub tersebut.
3. Buka tab **Actions** di repositori GitHub Anda, pilih workflow **Build Real Count Pilkades APK**, lalu klik **Run workflow**.
4. Tunggu ~2 menit hingga selesai, lalu unduh file **`RealCount-Pilkades-Suntalangu-APK`** di bagian **Artifacts** paling bawah. Ekstrak dan instal `app-debug.apk` di HP Android panitia & petugas TPS.

### Opsi B — Menggunakan Android Studio di Laptop / PC
1. Ekstrak file ZIP ini.
2. Buka **Android Studio**, pilih **Open**, lalu arahkan ke folder `android-app`.
3. Tunggu proses *Gradle Sync* selesai (membutuhkan koneksi internet pertama kali).
4. Klik menu atas **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Setelah muncul notifikasi *Build APK(s) generated successfully*, klik **locate** untuk mengambil file `app-debug.apk`.

### Opsi C — Mode PWA Instan (Tanpa Compile APK)
Folder `web-pwa/` berisi `index.html`, `manifest.json`, dan `sw.js`. Jika diunggah ke hosting gratis seperti **Netlify**, **Vercel**, atau **Firebase Hosting**, petugas cukup membuka link di Google Chrome Android lalu ketuk **Titik Tiga > Tambahkan ke Layar Utama / Instal Aplikasi** — aplikasi akan terpasang dengan ikon penuh di layar HP layaknya APK native.
