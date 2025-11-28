# Aplikasi Coach Futsal

Aplikasi mobile untuk membantu pelatih futsal dalam mengelola tim, jadwal pertandingan, penilaian pemain, dan analisis statistik permainan.

## 📱 Fitur Utama

- **Dashboard** - Ringkasan informasi tim dan pertandingan
- **Manajemen Pemain** - Data profil dan statistik pemain
- **Penjadwalan** - Kelola jadwal latihan dan pertandingan
- **Penilaian Pemain** - Sistem penilaian performa pemain
- **Formasi Tim** - Atur lineup dan formasi permainan
- **Aspek Penilaian** - Kelola kriteria evaluasi pemain
- **Statistik** - Analisis data performa dengan visualisasi chart
- **Autentikasi** - Login dan registrasi dengan Firebase

## 🛠️ Teknologi yang Digunakan

### Framework & Platform
- **Flutter** - Framework cross-platform untuk iOS, Android, Web, Windows, macOS, dan Linux
- **Dart** - Bahasa pemrograman

### Backend & Database
- **Firebase** - Autentikasi, Firestore Database, dan Cloud Functions
- **Firebase Authentication** - Manajemen user dan autentikasi
- **Cloud Firestore** - Database real-time NoSQL

### Libraries Utama
- `fl_chart` (^1.0.0) - Visualisasi grafik dan chart
- `google_maps_flutter` (^2.12.2) - Integrasi Google Maps
- `mapbox_maps_flutter` (^2.8.0) - Integrasi Mapbox
- `firebase_core` (^3.13.1) - Firebase Core
- `cloud_firestore` (^5.6.8) - Firestore Database
- `firebase_auth` (^5.5.4) - Firebase Authentication
- `geolocator` (^14.0.0) - Lokasi geografis
- `geocoding` (^3.0.0) - Geocoding & Reverse Geocoding
- `google_place` (^0.4.7) - Google Places API
- `flutter_typeahead` (^5.2.0) - Autocomplete Search
- `permission_handler` (^12.0.0+1) - Manajemen permission
- `intl` (^0.20.2) - Internationalization
- `lucide_icons` (0.257.0) - Icon library

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (3.7.0 atau lebih tinggi)
- Dart SDK
- Android Studio / Xcode (untuk emulator)
- Firebase Project dengan konfigurasi

### Instalasi

1. **Clone Repository**
   ```bash
   git clone https://github.com/yourusername/Aplikasi-Coach-Futsal.git
   cd Aplikasi-Coach-Futsal/appcoachfutsal
   ```

2. **Install Dependencies**
   ```bash
   flutter pub get
   ```

3. **Setup Firebase**
   - Buat project di [Firebase Console](https://console.firebase.google.com/)
   - Download `google-services.json` untuk Android
   - Download `GoogleService-Info.plist` untuk iOS
   - Tempatkan file-file tersebut di folder yang sesuai

4. **Run Development Build**
   ```bash
   # Untuk Android
   flutter run

   # Untuk iOS
   flutter run -d ios

   # Untuk Web
   flutter run -d chrome

   # Untuk Windows
   flutter run -d windows

   # Untuk macOS
   flutter run -d macos

   # Untuk Linux
   flutter run -d linux
   ```

## 📁 Struktur Proyek

```
appcoachfutsal/
├── lib/
│   ├── main.dart                 # Entry point aplikasi
│   ├── firebase_options.dart     # Konfigurasi Firebase
│   ├── dashboard/
│   │   └── dashboard.dart        # Halaman dashboard
│   ├── fitur/
│   │   ├── aspek/               # Manajemen aspek penilaian
│   │   ├── jadwal/              # Penjadwalan
│   │   ├── kriteria/            # Kriteria penilaian
│   │   ├── lineup/              # Formasi tim
│   │   ├── penilaian/           # Sistem penilaian
│   │   ├── player/              # Manajemen pemain
│   │   ├── profile/             # Profil pengguna
│   │   └── statistik/           # Analisis statistik
│   ├── loginNregister/
│   │   ├── login.dart           # Halaman login
│   │   └── register.dart        # Halaman registrasi
│   └── SplashScreen/
│       ├── splash1.dart         # Splash screen 1
│       └── splash2.dart         # Splash screen 2
├── android/                      # Konfigurasi Android
├── ios/                          # Konfigurasi iOS
├── web/                          # Konfigurasi Web
├── windows/                      # Konfigurasi Windows
├── macos/                        # Konfigurasi macOS
├── linux/                        # Konfigurasi Linux
├── test/                         # Unit & Widget Tests
├── assets/
│   ├── fonts/                   # Font custom
│   └── images/                  # Gambar & aset visual
└── pubspec.yaml                 # Dependency management
```

## 🧪 Testing

Jalankan unit dan widget tests:
```bash
flutter test
```

## 🏗️ Build

### Build APK (Android)
```bash
flutter build apk --release
```

### Build iOS App
```bash
flutter build ios --release
```

### Build Web
```bash
flutter build web --release
```

### Build Windows
```bash
flutter build windows --release
```

### Build macOS
```bash
flutter build macos --release
```

### Build Linux
```bash
flutter build linux --release
```

## 📝 Konfigurasi Lint & Analysis

Project ini menggunakan `analysis_options.yaml` untuk konfigurasi static analysis. Jalankan:
```bash
flutter analyze
```

## 🔧 Troubleshooting

### Masalah Firebase
- Pastikan `google-services.json` dan `GoogleService-Info.plist` sudah dikonfigurasi dengan benar
- Periksa konfigurasi Firebase di `firebase_options.dart`

### Masalah Dependencies
```bash
flutter pub get
flutter pub upgrade
flutter clean
flutter pub get
```

### Masalah Build
```bash
flutter clean
flutter pub get
flutter run
```

## 📱 Platform Support
- ✅ Android (API 21+)
- ✅ iOS (12.0+)
- ✅ Web
- ✅ Windows
- ✅ macOS
- ✅ Linux

## 👤 Author

Daniel Pratama

## 📄 Lisensi

Project ini dilisensikan di bawah MIT License - lihat file [LICENSE](LICENSE) untuk detail lebih lanjut.

## 🤝 Kontribusi

Kontribusi sangat diterima! Silakan buat issue atau submit pull request untuk improvements. Lihat [CONTRIBUTING.md](CONTRIBUTING.md) untuk detail lebih lanjut.

## 📞 Kontak & Dukungan

Untuk pertanyaan atau feedback, silakan buat issue di repository ini.

---

**Happy Coaching! ⚽**
