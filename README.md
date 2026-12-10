# Galeri Mioku

Aplikasi galeri foto dan video untuk Android. Ringan, tanpa iklan, tanpa internet, dan punya fitur wallpaper video.

![Platform](https://img.shields.io/badge/platform-Android-3DDC84)
![Language](https://img.shields.io/badge/language-Java-orange)
![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-1.0.0-informational)

## Ringkasan

Galeri Mioku menampilkan semua foto dan video di perangkat dalam satu tempat. Aplikasi ini dibuat tanpa library pihak ketiga, tidak meminta izin internet, dan tidak mengumpulkan data apa pun.

## Fitur

### Galeri
- Tampilan grid foto dan video, urut dari yang terbaru
- Album: Semua, Foto, dan Video
- Pilih banyak item sekaligus (tekan lama, atau lewat menu)
- Menu samping dengan animasi

### Penampil foto dan video
- Pinch-zoom, geser saat zoom, dan ketuk dua kali untuk zoom
- Geser kiri/kanan untuk pindah item dengan animasi
- Ketuk satu kali untuk menyembunyikan atau menampilkan bar atas

### Pemutar video
- Kontrol buatan sendiri, tanpa kontrol bawaan Android
- Seek akurat: posisi tepat sesuai yang dipilih, bukan keyframe terdekat
- Mode presisi: tarik jari ke atas saat menggeser untuk pencarian lebih halus
- Ketuk dua kali di sisi kiri atau kanan untuk mundur atau maju 10 detik
- Kontrol sembunyi otomatis saat video diputar

### Sampah
- Foto dan video yang dihapus masuk ke Sampah dulu
- Masa simpan bisa dipilih: 7 hari atau 30 hari
- Pulihkan ke galeri, hapus permanen, atau kosongkan sampah
- Item yang masa simpannya habis dihapus otomatis
- Opsi hapus permanen langsung tetap tersedia

### Wallpaper
- Foto: pasang di layar utama, layar kunci, atau keduanya
- Video: dipasang sebagai live wallpaper, diputar berulang tanpa suara, dan berhenti saat layar mati untuk menghemat baterai

### Efek dan animasi
- Efek singkat saat membuka sesuatu: Glitch, Kilat, Gelombang, Pemindai, Piksel, atau Acak
- Efek bisa dimatikan dan dipilih jenisnya lewat menu
- Animasi sentuhan (tombol mengecil saat ditekan) yang bisa dimatikan

## Tangkapan layar

| Galeri | Menu | Pemutar video |
|:---:|:---:|:---:|
| ![Galeri](screenshots/galeri.jpg) | ![Menu](screenshots/menu.jpg) | ![Video](screenshots/video.jpg) |

> Letakkan gambar di folder `screenshots/` dengan nama sesuai tabel di atas.

## Instalasi

1. Buka halaman [Releases](../../releases)
2. Unduh file `GaleriMioku-v1.0.0.apk` dari rilis terbaru
3. Buka file APK di HP, lalu izinkan **Instal dari sumber ini** jika diminta
4. Buka aplikasi dan berikan izin akses foto dan video

**Persyaratan:** Android 8.0 (API 26) atau lebih baru disarankan. Seek video yang akurat membutuhkan Android 8.0 ke atas.

## Izin yang digunakan

| Izin | Kegunaan |
|---|---|
| `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO` | Menampilkan foto dan video (Android 13 ke atas) |
| `READ_EXTERNAL_STORAGE` | Menampilkan foto dan video (Android 12 ke bawah) |
| `WRITE_EXTERNAL_STORAGE` | Menghapus dan memulihkan file (Android 9 ke bawah) |
| `SET_WALLPAPER` | Memasang foto sebagai wallpaper |

Aplikasi ini **tidak** meminta izin internet.

## Privasi

- Semua proses berjalan di perangkat
- Tidak ada pelacakan, analitik, atau iklan
- Item di Sampah disimpan di penyimpanan khusus aplikasi, dan ikut terhapus bila aplikasi di-uninstall

## Membangun dari kode sumber

1. Clone repositori ini
   ```bash
   git clone https://github.com/[USERNAME]/[NAMA_REPO].git
   ```
2. Buka proyek di Android Studio atau Code Assist IDE
3. Pastikan file `mioku.png` ada di `app/src/main/res/drawable/`
4. Jalankan **Build > Build APK**

Proyek ini tidak memakai dependensi eksternal, hanya Android SDK.

## Struktur proyek

```
app/src/main/
├── AndroidManifest.xml
├── java/com/galeri/mioku/
│   ├── MainActivity.java        Galeri, menu samping, pilih item
│   ├── ViewerActivity.java      Penampil foto dan pemutar video
│   ├── TrashActivity.java       Halaman Sampah
│   ├── TrashStore.java          Penyimpanan dan pemulihan Sampah
│   ├── DeleteFlow.java          Dialog hapus (Sampah atau permanen)
│   ├── DeleteHelper.java        Penghapusan lewat sistem Android
│   ├── WallpaperHelper.java     Wallpaper foto dan video
│   ├── VideoWallpaperService.java  Live wallpaper video
│   ├── ZoomImageView.java       Pinch-zoom foto
│   ├── VideoSeekBar.java        Seekbar video buatan sendiri
│   ├── PlayPauseView.java       Tombol putar/jeda
│   ├── IconView.java            Ikon yang digambar langsung
│   ├── GlitchOverlay.java       Efek saat membuka
│   └── Fx.java                  Animasi sentuhan dan pengaturan efek
└── res/
    ├── drawable/mioku.png
    └── xml/video_wallpaper.xml
```

## Keterbatasan yang diketahui

- Live wallpaper di layar kunci bergantung pada kebijakan sistem HP. Beberapa HP (misalnya MIUI) hanya menampilkannya di layar utama.
- Video yang sangat besar akan memakan ruang penyimpanan saat dijadikan wallpaper, karena disalin ke penyimpanan aplikasi.
- Di Android 11 ke atas, menghapus file memunculkan dialog konfirmasi dari sistem.

## Rencana pengembangan

- [ ] Album berdasarkan folder
- [ ] Berbagi foto dan video
- [ ] Informasi detail file
- [ ] Pengaturan masa simpan Sampah per item

## Kontribusi

Saran dan laporan bug dipersilakan lewat tab **Issues**. Untuk perubahan kode:

1. Fork repositori ini
2. Buat branch baru (`git checkout -b fitur-baru`)
3. Commit perubahan (`git commit -m "Tambah fitur baru"`)
4. Push ke branch (`git push origin fitur-baru`)
5. Buka Pull Request

## Lisensi

Dirilis di bawah lisensi MIT. Lihat berkas [LICENSE](LICENSE) untuk detailnya.

## Pembuat

Dibuat oleh [NAMA_KAMU](https://github.com/[USERNAME]).
