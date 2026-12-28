# Portal RT 001 – Responsive WebView

Project Android baru untuk membuka website resmi RT 001:
https://rt01karangjaya.wordpress.com/

## Build APK melalui GitHub Actions
1. Buat repository GitHub baru, misalnya `PortalRT001-Responsive-WebView`.
2. Upload seluruh isi folder project ini ke root repository (bukan folder induknya).
3. Buka tab **Actions** dan jalankan workflow **Build Portal RT 001**.
4. Setelah berhasil, unduh artifact `Portal-RT001-Responsive-APK`.

## Catatan
- Package: `id.rt001.portal`
- Min Android: 6.0 (API 23)
- Java 17, Gradle 8.9, Android Gradle Plugin 8.7.3.
- APK belum ditandatangani untuk distribusi Play Store; artifact debug cocok untuk uji coba.
- WebView mengaktifkan viewport responsif, text zoom 100%, dan menonaktifkan zoom paksa.
