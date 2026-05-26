# Tugas Mengubah Ikon Aplikasi Android (Codelab)

Repositori ini dibuat untuk memenuhi Tugas Praktikum Pemrograman Perangkat Bergerak mengenai materi **Mengubah Ikon Aplikasi** menggunakan Jetpack Compose dan Kotlin berdasarkan panduan resmi Google Developer Codelab.

## 👤 Data Mahasiswa
- **Nama Lengkap:** Abdullah Tsaqif Cakrawibowo
- **NIM:** 452024611036
- **Kelas:** TIA1
- **Instansi:** Universitas Darussalam Gontor

## 🎯 Target Pembelajaran & Implementasi
Proyek ini mendemonstrasikan pemahaman mengenai manajemen aset visual pada sistem operasi Android, yang meliputi:
1. **Penggunaan Image Asset Studio:** Memanfaatkan fitur bawaan Android Studio untuk mengonversi gambar mentah menjadi ikon aplikasi yang siap pakai.
2. **Adaptive Icons:** Mengimplementasikan pemisahan ikon menjadi dua lapisan, yaitu *Foreground Layer* (gambar/logo utama) dan *Background Layer* (warna latar belakang) untuk mendukung efek visual peluncur Android modern.
3. **Legacy Icons & Round Icons:** Menyediakan alternatif ikon peluncur berbentuk kotak dan lingkaran agar aplikasi tetap terlihat konsisten pada perangkat Android versi lama.
4. **Safe Zone Alignment:** Mengatur skala gambar (*resize*) secara presisi agar logo utama tetap berada di dalam batas aman lingkaran peluncur sehingga tidak terpotong di perangkat mana pun.

## 🛠️ Spesifikasi Teknologi
- **Bahasa Pemrograman:** Kotlin
- **UI Toolkit:** Jetpack Compose
- **Development Tool:** Android Studio

## 📁 Berkas Utama yang Diperbarui
Seluruh perubahan aset ikon dikelola secara otomatis dan terstruktur di dalam folder berikut:
- `app/src/main/res/drawable/`: Menyimpan file konfigurasi lapisan visual ikon (`ic_launcher_background.xml` dan `ic_launcher_foreground.xml`).
- `app/src/main/res/mipmap/`: Menyimpan aset gambar ikon dalam berbagai resolusi layar perangkat (hdpi, mdpi, xhdpi, xxhdpi, xxxhdpi).

## 📝 Catatan Tambahan untuk Penilaian Dosen
- **Repositori Bersih:** Berkas `.gitignore` bawaan Android Studio dipastikan aktif dengan benar, sehingga folder sampah hasil kompilasi (seperti folder `.gradle/` atau `build/`) tidak ikut terunggah ke GitHub.
- **Kepatuhan Desain:** Penyelarasan skala gambar ikon telah disesuaikan agar mengikuti standar panduan *Google Material Design*.
