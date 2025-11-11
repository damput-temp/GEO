# Praktikum Geolocator - Aplikasi Pelacakan Lokasi Real-Time

Aplikasi Flutter untuk **praktikum geolokasi** yang menampilkan koordinat GPS, alamat (reverse geocoding), dan jarak real-time ke titik tetap (PNB) dengan menggunakan paket `geolocator` dan `geocoding`.

## 📋 Deskripsi Project

Aplikasi ini merupakan implementasi **Tugas 1 & Tugas 2** dengan fitur-fitur berikut:

### **Tugas 1: Geocoding (Alamat dari Koordinat)**
- Menampilkan **latitude dan longitude** lokasi pengguna
- Melakukan **reverse geocoding** untuk mengubah koordinat menjadi alamat lengkap (nama jalan, kota, provinsi, dll)
- Menggunakan paket `geocoding` untuk konversi koordinat ke alamat

### **Tugas 2: Jarak Real-time ke Titik Tetap (PNB)**
- Menghitung **jarak real-time** dari lokasi pengguna ke titik tetap (PNB)
- Jarak otomatis konversi ke format yang mudah dibaca (meter atau kilometer)
- Update jarak secara otomatis saat pengguna bergerak (streaming GPS)

## Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| **Dapatkan Lokasi Sekarang** | Mengambil lokasi GPS saat ini dan menampilkan Lat/Lng + Alamat |
| **Mulai Lacak** | Memulai pelacakan real-time dengan update jarak ke PNB setiap pergerakan ≥10 meter |
| **Henti Lacak** | Menghentikan pelacakan dan menghapus tampilan jarak |
| **Reverse Geocoding** | Konversi koordinat GPS menjadi alamat lengkap (jalan, kota, provinsi, negara) |
| **Kalkulasi Jarak** | Menggunakan `Geolocator.distanceBetween()` untuk menghitung jarak geodetik |

## Hasil Project

![Hasil Project](assets/screenshots/HASIL.jpg)

*Tangkapan layar menunjukkan:*
- *Tampilan Lat/Lng dari lokasi pengguna*
- *Alamat lengkap hasil reverse geocoding*
- *Jarak real-time ke titik tetap (PNB) dalam format km/meter*
- *Tombol kontrol untuk mulai/henti pelacakan*

## Teknologi & Dependencies

### Framework & Language
- **Flutter** (Dart)
- **Cupertino Icons** untuk UI icons

### Packages Utama
```yaml
dependencies:
  geolocator: ^9.0.2        # GPS dan location services
  geocoding: ^2.0.5         # Reverse geocoding (koordinat → alamat)
```

### Platform Support
- **Android** (API 21+)
- **iOS** (iOS 11+)
- **Windows**, **Linux**, **macOS** (dengan dukungan limited)
- **Web** (dengan dukungan limited)

## Persyaratan Sistem

- Flutter SDK: `^3.9.0`
- Dart SDK: `^3.9.0`
- Android: API 21 (Android 5.0) atau lebih tinggi
- iOS: iOS 11.0 atau lebih tinggi

## Setup & Instalasi

### 1. Clone Repository
```bash
git clone <your-repository-url>
cd geolocator
```

### 2. Instal Dependencies
```bash
flutter pub get
```

### 3. Konfigurasi Android (AndroidManifest.xml)
Pastikan permission lokasi sudah ditambahkan di `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

### 4. Konfigurasi iOS (Info.plist)
Tambahkan di `ios/Runner/Info.plist`:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Aplikasi membutuhkan akses lokasi untuk menampilkan alamat dan jarak ke titik tetap.</string>
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>Aplikasi membutuhkan akses lokasi untuk pelacakan real-time.</string>
```

### 5. Jalankan Aplikasi
```bash
flutter run
```

## Cara Menggunakan

1. **Buka aplikasi** di perangkat atau emulator Android/iOS
2. **Klik "Dapatkan Lokasi Sekarang"**
   - Aplikasi akan meminta izin akses lokasi (jika belum diberikan)
   - Tampilan akan menunjukkan: Lat/Lng + Alamat lengkap
3. **Klik "Mulai Lacak"**
   - Pelacakan GPS dimulai
   - Jarak ke titik tetap (PNB) akan ditampilkan dan terupdate real-time
4. **Klik "Henti Lacak"**
   - Pelacakan berhenti
   - Jarak akan hilang dari tampilan

## Struktur Kode

```
lib/
└── main.dart
    ├── MyApp (StatelessWidget)
    ├── MyHomePage (StatefulWidget)
    └── _MyHomePageState
        ├── _currentPosition        # Posisi GPS saat ini
        ├── currentAddress          # Alamat hasil reverse geocoding
        ├── distanceToPNB           # Jarak ke titik tetap (PNB)
        ├── _getPermissionAndLocation()  # Minta izin & ambil lokasi
        ├── _handleGetLocation()    # Handler untuk "Dapatkan Lokasi"
        ├── _handleStartTracking()  # Handler untuk "Mulai Lacak"
        ├── _handleStopTracking()   # Handler untuk "Henti Lacak"
        ├── getAddressFromLatLng()  # Reverse geocoding (TUGAS 1)
        └── build()                 # UI Layout
```

## Konfigurasi PNB (Titik Tetap)

Koordinat titik tetap (PNB) dapat diubah di `lib/main.dart`:

```dart
final double _pnbLat = 1.1500;    // Latitude (contoh: Kalimantan Utara)
final double _pnbLng = 104.0000;  // Longitude
```

Ganti nilai ini dengan koordinat PNB yang sesuai untuk studi Anda.

## Troubleshooting

### Lokasi tidak terdeteksi
- Pastikan GPS/Location Services aktif di perangkat
- Izin lokasi sudah diberikan ke aplikasi
- Untuk emulator Android: Buka Maps dan set lokasi manual terlebih dahulu

### Alamat tidak muncul
- Pastikan internet connection aktif (dibutuhkan untuk reverse geocoding)
- Beberapa lokasi remote mungkin tidak memiliki data alamat
- Coba ulang dengan menjalankan "Dapatkan Lokasi Sekarang" lagi

### Jarak tidak terupdate
- Pastikan tombol "Mulai Lacak" sudah diklik
- Pastikan GPS masih aktif dan tidak ada timeout
- Gerakkan perangkat setidaknya 10 meter untuk trigger update

