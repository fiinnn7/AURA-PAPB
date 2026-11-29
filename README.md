# AURA - Automated Updates & Retail Analytics

AURA adalah aplikasi inventori dan analitik retail berbasis Android. Aplikasi Android dibangun dengan Kotlin dan Jetpack Compose, sedangkan layanan backend menggunakan Kotlin, Ktor, dan PostgreSQL.

## Arsitektur dan teknologi

| Bagian | Teknologi | Peran |
|---|---|---|
| Android | Kotlin 2.2.10, Jetpack Compose, Material 3 | Antarmuka aplikasi Owner dan Kasir |
| Navigasi dan state | Navigation Compose, ViewModel, Kotlin Coroutines/Flow | Navigasi, pengelolaan state, dan proses asinkron |
| Cache lokal | Room / SQLite | Menyimpan salinan data agar dapat diamati UI secara reaktif |
| Sesi | DataStore Preferences | Menyimpan token dan informasi sesi perangkat |
| Komunikasi API | Retrofit + Gson | Mengirim request REST ke backend |
| Backend | Kotlin, Ktor | Autentikasi dan layanan katalog, stok, penjualan, keuangan, dan analisis |
| Database server | PostgreSQL, Exposed, HikariCP, Flyway | Penyimpanan utama dan migrasi skema database |

**Alur data:** Android mengirim request melalui Retrofit ke REST API Ktor. Backend memvalidasi dan memproses data pada PostgreSQL. Respons API kemudian dipetakan dan disimpan ke cache Room untuk diamati oleh UI melalui Flow. Room adalah cache lokal; operasi tulis utama tetap memerlukan koneksi ke server.

## Fitur aplikasi

### Owner
- Registrasi toko dan login.
- Dashboard ringkasan toko dan kondisi stok.
- Manajemen barang, kategori, dan supplier.
- Pencatatan restock dan penyesuaian stok.
- Riwayat pergerakan stok.
- Notifikasi stok menipis dan stok habis di dalam aplikasi.
- Analisis penjualan, stok, dan keuangan.
- Pencatatan pemasukan dan pengeluaran.
- Pengelolaan akun Kasir, profil, dan pengaturan toko.

### Kasir
- Login menggunakan akun Kasir yang dibuat oleh Owner.
- Melihat katalog barang dan ketersediaan stok.
- Menambahkan barang ke keranjang dan melakukan checkout.
- Memilih metode pembayaran yang tersedia.
- Melihat hasil dan riwayat transaksi.
- Mengajukan pembatalan transaksi kepada Owner jika fitur tersebut tersedia pada alur akun.

## Struktur direktori

```text
AURA-PAPB-master/
├── app/                         # Aplikasi Android
│   └── src/main/java/com/aura/app/
│       ├── core/                # Model, enum, formatter, dan logika domain
│       ├── data/
│       │   ├── local/           # Room database, DAO, dan entity
│       │   ├── preferences/     # Penyimpanan sesi DataStore
│       │   ├── remote/          # Retrofit, API service, DTO, dan datasource
│       │   └── repository/      # Repository aplikasi
│       ├── navigation/          # Rute dan navigasi Compose
│       └── ui/                  # ViewModel, komponen, dan screen Compose
├── server/                      # Backend Ktor dan PostgreSQL
│   └── src/main/
│       ├── kotlin/com/aura/server/
│       │   ├── auth/            # Autentikasi dan JWT
│       │   ├── catalog/         # Barang, kategori, supplier, file
│       │   ├── stock/           # Restock, penyesuaian, notifikasi stok
│       │   ├── sales/           # Transaksi penjualan
│       │   ├── finance/         # Pemasukan dan pengeluaran
│       │   ├── analysis/        # Perhitungan analitik
│       │   ├── db/              # Koneksi dan tabel database
│       │   └── routes/          # Endpoint REST API
│       └── resources/db/migration/ # Migrasi Flyway
└── README.md
```

## Persyaratan

- Android Studio versi yang mendukung Android Gradle Plugin 9.3.3.
- JDK 17 atau versi yang diwajibkan oleh Android Studio/AGP yang digunakan.
- Android SDK Platform 37.
- Gradle Wrapper yang disertakan pada project.
- PostgreSQL untuk menjalankan backend.
- JDK 21 untuk menjalankan backend (target JVM server adalah Java 21).

## Menjalankan backend

1. Pasang PostgreSQL dan jalankan servicenya.
2. Buat database, misalnya `aura_dev`.
3. Buka terminal pada folder `server`.
4. Atur environment variable untuk sesi terminal. Contoh PowerShell:

```powershell
$env:PORT = "8080"
$env:DATABASE_URL = "jdbc:postgresql://localhost:5432/aura_dev?user=postgres&password=GANTI_PASSWORD&sslmode=disable"
$env:JWT_SECRET = "ganti-dengan-secret-acak-minimal-32-karakter"
$env:UPLOAD_DIR = ".\var\uploads"
```

5. Jalankan test dan server:

```powershell
.\gradlew.bat test
.\gradlew.bat run
```

6. Periksa endpoint kesehatan server melalui `http://localhost:8080/health`. Respons yang diharapkan adalah HTTP 200 dengan status `ok`.

Backend menjalankan migrasi Flyway saat startup. Server akan gagal memulai jika koneksi PostgreSQL atau migrasi gagal. Detail konfigurasi deployment juga tersedia di [`server/README.md`](server/README.md).

## Menjalankan aplikasi Android

1. Pastikan backend dan PostgreSQL sudah berjalan.
2. Buka Android Studio.
3. Pilih **Open**, lalu pilih folder project `AURA-PAPB-master` (folder yang berisi `settings.gradle.kts`).
4. Tunggu Gradle Sync selesai.
5. Pastikan alamat API sesuai dengan perangkat yang digunakan.
6. Jalankan konfigurasi aplikasi `app` pada emulator atau perangkat Android.

### Konfigurasi alamat API

Alamat API dibaca dari `BuildConfig.BASE_URL` dan dapat diubah melalui `local.properties` pada root project Android:

```properties
aura.baseUrl.debug=http://10.0.2.2:8080/api/v1/
aura.baseUrl.release=https://sweet-solace-production-3107d49d.up.railway.app/api/v1/
```

- `10.0.2.2` digunakan oleh Android Emulator untuk mengakses `localhost` komputer host.
- Jika menggunakan perangkat fisik, ganti alamat debug dengan alamat IP komputer pada jaringan lokal, misalnya `http://192.168.x.x:8080/api/v1/`.
- Pastikan perangkat dan komputer dapat saling terhubung serta firewall mengizinkan koneksi ke port backend.
- Jangan menaruh kredensial database atau `JWT_SECRET` di `local.properties` Android atau file yang di-commit.

### Akun pengguna

Tidak ada kredensial demo tetap yang dijamin oleh source project ini. Buat akun Owner melalui alur registrasi pada aplikasi. Setelah berhasil masuk, Owner dapat membuat akun Kasir melalui menu manajemen akun Kasir.

## Penyimpanan dan perilaku koneksi

- PostgreSQL pada backend merupakan penyimpanan utama data aplikasi.
- Room menyimpan cache lokal untuk data yang ditampilkan pada antarmuka.
- DataStore Preferences menyimpan token dan metadata sesi pada perangkat.
- Request API menggunakan Retrofit. Endpoint yang memerlukan autentikasi mengirim token melalui mekanisme interceptor.
- Operasi yang mengubah data memerlukan koneksi internet dan server yang dapat dijangkau. Cache Room bukan antrean sinkronisasi offline.
- Notifikasi stok ditampilkan melalui fitur notifikasi di dalam aplikasi; jangan menganggapnya sebagai push notification sistem operasi kecuali layanan push terpisah telah ditambahkan.

## Pengujian yang disarankan

1. Jalankan backend dan pastikan `/health` merespons HTTP 200.
2. Registrasikan Owner dan lakukan login.
3. Tambahkan barang, kategori, dan supplier.
4. Lakukan restock dan periksa stok serta riwayat pergerakan.
5. Lakukan penyesuaian stok dan periksa hasil validasinya.
6. Login sebagai Kasir, buat transaksi, lalu periksa invoice, stok, dan riwayat.
7. Periksa notifikasi saat stok mencapai batas minimum atau habis.
8. Periksa analisis penjualan, stok, dan keuangan.
9. Uji pengelolaan akun Kasir dan sesi login.
10. Putuskan koneksi internet untuk memastikan aplikasi menampilkan penanganan kegagalan koneksi sesuai implementasi.

Jalankan test backend dari folder `server` menggunakan `.\gradlew.bat test`. Pengujian manual pada emulator/perangkat tetap diperlukan untuk memeriksa integrasi aplikasi Android dengan backend.

## Catatan konfigurasi dan keamanan

- Isi `DATABASE_URL`, `JWT_SECRET`, dan `UPLOAD_DIR` melalui environment variable pada lingkungan backend.
- `JWT_SECRET` wajib memiliki minimal 32 karakter.
- Jangan commit password database, secret JWT, token, atau file konfigurasi rahasia.
- URL release bawaan merupakan konfigurasi pada project saat ini. Pastikan endpoint tersebut masih aktif dan sesuai lingkungan deployment sebelum distribusi.
- Perubahan skema PostgreSQL harus dibuat sebagai migrasi Flyway baru.
