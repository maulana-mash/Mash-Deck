<p align="center">
  <a href="https://github.com/maulana-mash/Mash-Deck">
    <img src="assets/logo.png" alt="Logo Mash Deck" width="140" />
  </a>
</p>

<h1 align="center">Mash Deck</h1>

<p align="center">
  <strong>Klien Pengendali Makro Virtual Android Berbasis Protokol VSD2 Terenkripsi</strong><br />
  Alternatif open-source gratis tanpa langganan untuk Elgato Stream Deck Mobile di Android yang berkomunikasi langsung melalui Wi-Fi lokal menggunakan WebSocket terenkripsi (ECDH P-256 &amp; AES-256-GCM), sinkronisasi dua arah, dan slot profil multi-perangkat.
</p>

<p align="center">
  <a href="https://github.com/maulana-mash/Mash-Deck/releases/latest/download/MashDeck.apk">
    <img src="https://img.shields.io/badge/UNDUH%20APK-RILIS%20TERBARU-111111?style=for-the-badge&logo=android&logoColor=white&labelColor=333333" alt="Unduh APK" />
  </a>
  <img src="https://img.shields.io/badge/PLATFORM-ANDROID%20API%2024%2B-111111?style=for-the-badge&labelColor=333333" alt="Android API 24+" />
  <img src="https://img.shields.io/badge/PROTOKOL-VSD2%20NATIVE-111111?style=for-the-badge&labelColor=333333" alt="Protokol VSD2" />
  <img src="https://img.shields.io/badge/KEAMANAN-AES--256--GCM-111111?style=for-the-badge&labelColor=333333" alt="AES-256-GCM" />
  <img src="https://img.shields.io/badge/LISENSI-MIT-111111?style=for-the-badge&labelColor=333333" alt="Lisensi MIT" />
</p>

<p align="center">
  <a href="#fitur-utama">Fitur Utama</a> &bull;
  <a href="#unduh--pemasangan-apk">Unduh APK</a> &bull;
  <a href="#arsitektur--tech-stack">Arsitektur</a> &bull;
  <a href="#kompilasi-dari-kode-sumber">Kompilasi</a> &bull;
  <a href="#otomatisasi-cicd-github-actions">CI/CD</a> &bull;
  <a href="#lisensi">Lisensi</a>
</p>

---

## Fitur Utama

1. **Jaringan Lokal Terenkripsi Penuh:**
   - Komunikasi WebSocket native menggunakan pertukaran kunci *end-to-end* **ECDH P-256** dan enkripsi simetris **AES-256-GCM** langsung di jaringan Wi-Fi lokal.
2. **Sinkronisasi Halaman Dua Arah (*Bi-Directional Sync*):**
   - Perubahan tata letak, ikon tombol, dan status aktif antara keypad Android dan aplikasi host di PC tersinkronisasi secara waktu nyata.
3. **Slot Perangkat Virtual Multi-Profil:**
   - Kelola beberapa tata letak independen secara dinamis untuk beragam skenario kerja seperti Produktivitas, *Streaming*, maupun *Gaming*.
4. **Penemuan Otomatis Tanpa Konfigurasi (*Zero-Config Discovery*):**
   - Deteksi host instan di jaringan lokal via **mDNS**, dilengkapi cadangan input alamat IP manual serta pemasangan cepat lewat pemindaian kode QR.
5. **Antarmuka Jetpack Compose Modern:**
   - Tampilan gelap monokrom yang tajam untuk layar OLED dilengkapi umpan balik getar taktil (*haptic feedback*).
6. **100% Lokal & Bebas Langganan:**
   - Berjalan sepenuhnya di dalam Wi-Fi lokal tanpa server cloud pihak ketiga maupun biaya langganan berulang.

---

## Unduh & Pemasangan APK

Berkas APK siap pasang tersedia pada halaman [Releases](https://github.com/maulana-mash/Mash-Deck/releases):

1. Unduh **[MashDeck.apk](https://github.com/maulana-mash/Mash-Deck/releases/latest/download/MashDeck.apk)** dari rilis terbaru.
2. Pasang pada perangkat Android Anda (aktifkan *Install unknown apps* bila diminta).
3. Hubungkan perangkat Android ke jaringan Wi-Fi yang sama dengan komputer host.
4. Buka aplikasi untuk menemukan dan menyandingkan perangkat host secara otomatis.

Atau pasang langsung melalui ADB dari komputer:
```powershell
adb install -r MashDeck.apk
```

---

## Arsitektur & Tech Stack

```mermaid
flowchart LR
    A["Mash Deck (Android)<br/>Kotlin + Jetpack Compose"] <-->|WebSocket VSD2<br/>ECDH P-256 + AES-256-GCM| H["Stream Deck PC Host<br/>Wi-Fi Lokal"]
    A -.->|Discovery| M["JmDNS / QR / IP Manual"]
```

| Lapisan | Teknologi |
|---|---|
| **Platform Target** | Android (`minSdk 24` / Nougat hingga `targetSdk 35`) |
| **Bahasa & UI** | Kotlin, Jetpack Compose, Material Design 3 |
| **Mesin Jaringan** | OkHttp 4 (WebSocket), JmDNS (*mDNS Service Discovery*) |
| **Serialisasi Data** | Protocol Buffers (Google Protobuf) |
| **Kriptografi** | SpongyCastle / BouncyCastle (`ECDH P-256`, `AES-256-GCM`) |
| **Dekompresi Gambar** | Native LibLZF decompressor & Android Bitmap rendering |

---

## Kompilasi dari Kode Sumber

### Prasyarat
- JDK 17 atau lebih baru
- Android SDK (API 34/35)

### Langkah Build
```powershell
git clone https://github.com/maulana-mash/Mash-Deck.git
cd Mash-Deck
.\gradlew.bat assembleRelease
```
Berkas APK hasil kompilasi tersedia di `app/build/outputs/apk/release/app-release.apk`.

---

## Otomatisasi CI/CD (GitHub Actions)

Alur rilis otomatis telah dikonfigurasi di `.github/workflows/release.yml`. Setiap kali tag versi baru di-push (misalnya `v1.0.7`), GitHub Actions otomatis:
1. Menyiapkan lingkungan build Android di cloud runner.
2. Mengompilasi berkas rilis APK (`MashDeck.apk`).
3. Menerbitkan halaman GitHub Release baru beserta artefak APK terlampir.

---

## Lisensi

Proyek ini dilisensikan di bawah **MIT License**.
