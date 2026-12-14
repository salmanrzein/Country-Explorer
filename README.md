# Country Explorer (UAS Pemrograman Mobile)

## Deskripsi Singkat

**Country Explorer** adalah aplikasi mobile berbasis Flutter dan Dart yang dikembangkan sebagai tugas **Ujian Akhir Semester (UAS) Matakuliah Pemrograman Mobile**. Aplikasi ini merupakan pengembangan berkelanjutan dari proyek UTS sebelumnya yang semula berfokus pada eksplorasi daftar negara, pencarian, dan halaman detail negara, lalu diperluas dengan tema visual *Coastal Journey* serta berbagai halaman dan fitur baru yang terintegrasi melalui sistem navigasi *named routes*.

- **Nama Mahasiswa:** Salman Ramadhan Zein
- **NIM:** 240605110226
- **Kelas:** A
- **Dosen Pengampu:** A’la Syauqi, M.Kom.
- **Program Studi:** Teknik Informatika, Fakultas Sains dan Teknologi, UIN Maulana Malik Ibrahim Malang

---

## Fitur Utama Aplikasi

Fitur inti yang dipertahankan dan disempurnakan dari pengembangan UTS:

1. **Eksplorasi Negara (`Home`):** Menampilkan daftar negara dari REST Countries API dalam kartu editorial dengan foto destinasi Unsplash, badge bendera, pencarian negara atau ibu kota, filter kawasan dengan jumlah dinamis, serta pengurutan daftar.
2. **Detail Negara (`Detail`):** Menyajikan informasi lengkap negara (ibu kota, kawasan, populasi, luas wilayah, bahasa, mata uang, zona waktu, dan kode negara), foto destinasi beserta atribusi fotografer Unsplash, tombol favorit, serta akses cepat untuk menambah catatan perjalanan.
3. **Penanganan Kondisi Asinkron (`FutureBuilder`):** Menampilkan indikator *Loading*, tampilan data (*Success*), serta penanganan *Error* lengkap dengan tombol muat ulang dan mekanisme fallback.

---

## Fitur dan Halaman Baru yang Ditambahkan pada UAS

1. **Autentikasi & Profil Pengguna (`/login`, `/register`, `/profile`):**
   - Registrasi akun baru, login dengan verifikasi kata sandi berbasis HMAC-SHA256 + salt acak 16 byte, pemulihan sesi otomatis melalui `_AuthGate`, serta proteksi halaman menggunakan `_ProtectedRoute`.
   - Halaman profil menampilkan informasi akun, ringkasan statistik favorit dan perjalanan, serta tombol logout dengan dialog konfirmasi.
   - Isolasi penuh data **Favorit**, **My Travel List**, dan **notifikasi pengingat** berdasarkan `userId` masing-masing akun.
2. **Favorit (`/favorites`):**
   - Menyimpan dan menghapus negara favorit langsung dari kartu negara maupun halaman detail dengan persistensi lokal per akun (`shared_preferences`) dan tampilan *empty state*.
3. **My Travel List (`/travel`, Form Catatan, Detail Catatan, Album Foto):**
   - Operasi CRUD catatan perjalanan dengan status **Ingin Dikunjungi** dan **Sudah Dikunjungi**, penyimpanan lokal per akun, serta sinkronisasi demo REST API (`JSONPlaceholder`).
   - Form dua tab (*Detail Perjalanan* dan *Album Foto*) yang mendukung pemilihan negara tujuan, metode lokasi GPS maupun manual, hingga 8 foto dari kamera atau galeri (`image_picker`), serta kartu statistik progres perjalanan.
4. **Kalender Multi-Tanggal & Notifikasi Pengingat Android:**
   - Pemilih kalender multi-tanggal (`table_calendar`) dan pemilih waktu pengingat bersama hingga tingkat jam, menit, dan detik (`HH:mm:ss`) dengan validasi otomatis terhadap waktu yang sudah lewat.
   - Penjadwalan notifikasi lokal Android (`flutter_local_notifications` dan `timezone`) dengan mode *exact alarm*, fallback *inexact alarm*, serta dukungan penjadwalan ulang setelah perangkat restart (`BootReceiver`).
5. **World Map (`/map`):**
   - Peta dunia interaktif berbasis `flutter_map` dan OpenStreetMap untuk memvisualisasikan titik destinasi dari catatan perjalanan, dilengkapi filter status dan kartu detail lokasi.
6. **Lokasi Saya (`/location`):**
   - Deteksi koordinat GPS pengguna (`geolocator`), *reverse geocoding* alamat (`geocoding`), peta lokasi terkini, salin alamat, serta penanganan izin dan status layanan GPS.

---

## Struktur Direktori Utama

```text
Country-Explorer/
├── android/                  # Konfigurasi platform Android (manifest, izin, notifikasi)
├── assets/
│   └── images/               # Aset ilustrasi aplikasi
├── lib/
│   ├── main.dart             # Entry point utama yang langsung menjalankan aplikasi UAS
│   └── UAS/
│       ├── main.dart         # Inisialisasi sesi, tema Coastal Journey, dan named routes
│       ├── model/            # Model data (Country, AppUser, TravelNote, UnsplashPhoto, dll.)
│       ├── view/             # Halaman UI (Login, Register, Home, Detail, Favorites, Travel, Map, Location, Profile)
│       ├── viewmodel/        # Layanan autentikasi, API, penyimpanan lokal, GPS, dan notifikasi
│       └── widgets/          # Komponen UI reusable (kartu negara, kalender, album foto, statistik)
├── test/                     # 17 berkas pengujian otomatis (173 unit & widget test)
├── env.example.json          # Contoh konfigurasi Unsplash Access Key
├── pubspec.yaml              # Daftar dependensi dan konfigurasi Flutter
└── README.md                 # Dokumentasi proyek
```

---

## Teknologi dan Package yang Digunakan

- **Framework & Bahasa:** Flutter (SDK 3.47.2) dan Dart (SDK 3.13.2)
- **REST API & Layanan Eksternal:**
  - [REST Countries API](https://restcountries.com/) — data negara dan bendera
  - [Unsplash API](https://unsplash.com/developers) — foto destinasi editorial (opsional dengan Access Key)
  - [JSONPlaceholder API](https://jsonplaceholder.typicode.com/) — simulasi endpoint REST CRUD catatan perjalanan
  - [OpenStreetMap](https://www.openstreetmap.org/) — sumber tile peta interaktif
- **Package Utama (`pubspec.yaml`):**
  - `http` — komunikasi permintaan HTTP ke REST API
  - `shared_preferences` — penyimpanan lokal akun, sesi, favorit, dan catatan perjalanan per pengguna
  - `crypto` — hashing kata sandi menggunakan HMAC-SHA256
  - `geolocator` & `geocoding` — pengambilan koordinat GPS dan konversi alamat (*reverse geocoding*)
  - `flutter_map` & `latlong2` — peta interaktif OpenStreetMap dan pengelolaan koordinat marker
  - `image_picker` — pengambilan foto perjalanan dari kamera atau galeri perangkat
  - `table_calendar` & `intl` — kalender multi-tanggal dan pemformatan tanggal/angka
  - `flutter_local_notifications` & `timezone` — penjadwalan notifikasi pengingat lokal Android
  - `cached_network_image` — caching gambar jaringan dan bendera negara
  - `url_launcher` — membuka tautan atribusi fotografer Unsplash
  - `google_fonts`, `readmore`, `simple_circular_progress_bar` — tipografi, ringkasan teks, dan komponen visual statistik

---

## Langkah Menjalankan Aplikasi

### 1. Prasyarat
- Flutter SDK terinstal dan siap digunakan (`flutter doctor`).
- Git terinstal.
- Perangkat Android fisik, emulator Android, atau target desktop/web sesuai kebutuhan.

### 2. Clone Repositori dan Pasang Dependensi

```bash
git clone https://github.com/salmanrzein/Country-Explorer.git
cd Country-Explorer
flutter pub get
```

### 3. Konfigurasi Foto Unsplash (Opsional)

Access Key Unsplash tidak disimpan di dalam source code demi keamanan. Tanpa file `env.json`, aplikasi tetap berjalan normal dengan fallback visual.

Jika ingin menampilkan foto destinasi dari Unsplash:
1. Salin `env.example.json` menjadi `env.json` (file ini diabaikan oleh `.gitignore`).
2. Isi Access Key Unsplash Anda di dalam `env.json`:
   ```json
   {
     "UNSPLASH_ACCESS_KEY": "ISI_UNSPLASH_ACCESS_KEY_ANDA"
   }
   ```

### 4. Jalankan Aplikasi

```bash
# Menjalankan aplikasi dengan foto Unsplash (jika env.json telah disiapkan)
flutter run --dart-define-from-file=env.json

# Atau menjalankan aplikasi langsung tanpa env.json
flutter run
```

### 5. Build APK Release Android (Opsional)

```bash
flutter build apk --release --dart-define-from-file=env.json
```

### 6. Menjalankan Analisis Kode dan Pengujian Otomatis

```bash
flutter analyze
flutter test
```

Status terverifikasi: `flutter analyze` bersih tanpa error/warning dan seluruh **173/173** unit & widget test lulus.
