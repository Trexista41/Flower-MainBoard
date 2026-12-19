# Flower — Autonomous Cross-Device AI Workspace (Android & Windows Desktop)

**Flower** adalah asisten AI dan ruang kerja agen mandiri lintas perangkat (**Android** & **Windows Desktop**) yang menggabungkan percakapan kontekstual real-time, ruang kerja **Flower Studio**, rangkaian **Built-in Tools**, dan konektivitas **Flower Field** (HP ↔ PC).

> **Distribusi:** Rilis biner resmi (*closed-source*). Repositori ini menyediakan dokumentasi setup, catatan perubahan (*changelog*), dan paket installer resmi untuk Android serta Windows Desktop.

---

## Unduh Rilis Terbaru

Unduh installer terbaru langsung dari halaman **[GitHub Releases](https://github.com/Trexista41/Flower-MainBoard/releases/latest)**:

| Platform | File Installer | Syarat Sistem |
| :--- | :--- | :--- |
| **Android** | `Flower-Android-x.y.z.apk` | Android 8.0+ (API 26+) |
| **Windows Desktop** | `FlowerDesktop-x.y.z.exe` | Windows 10/11 64-bit *(sudah termasuk Java 21 Runtime)* |

Aplikasi dilengkapi **Auto-Updater 24/7** bawaan: notifikasi pembaruan otomatis muncul saat versi baru tersedia baik ketika aplikasi terbuka maupun berjalan di latar belakang.

---

## Fitur Utama

### 1. Chat AI Kontekstual & Multimodal
- **Multi-Provider & Model Picker**: Mendukung Gemini, Groq, OpenRouter, Ollama lokal, dan provider kompatibel OpenAI lainnya dengan pencarian & filter provider.
- **Vision & Video Analysis**: Baca gambar, dokumen teks, file video lokal (`.mp4`, `.mov`, `.webm`, `.mkv`), hingga analisis langsung URL YouTube (rangkuman, cuplikan momen, dan timestamp).
- **Real-Time Awareness**: Otomatis memahami hari, tanggal, jam lokal, cuaca real-time, riset web berbasis sumber terverifikasi, serta toleran terhadap typo & bahasa santai.
- **Navigasi Chat Presisi**: Navigator titik riwayat prompt di sisi kanan (*tap* & *vertical scrub*) serta bar klarifikasi yang menempel rapi di atas kolom ketik.

### 2. Flower Studio
Ruang kerja khusus dengan 5 mode terisolasi dan riwayat sesi terpisah per mode:
- **Code**: Pengembangan, debugging, dan arsitektur lintas bahasa.
- **Research**: Riset mendalam dengan visualisasi sumber & mind map proses.
- **Breakdown**: Analisis masalah terstruktur & problem solving.
- **Schedule**: Perencanaan jadwal dan alur tugas.
- **Tools**: Integrasi tool eksternal & installer repositori GitHub dengan pemeriksaan kompatibilitas OS otomatis.

### 3. Built-in Tools Suite
- **File Manager & Galeri**: Explorer lokal modern dengan breadcrumbs, sort, filter album, toggle *hidden files*, dan Studio Preview internal.
- **Terminal & Browser Bawaan**: Eksekusi perintah dengan konfirmasi izin serta penjelajahan web terintegrasi.

### 4. Flower Field (Konektivitas Lintas Perangkat HP ↔ PC)
- **Multi-Transport**: Dukungan jalur **USB**, **LAN (Wi-Fi)**, dan **Internet** dengan pemilihan otomatis maupun manual ketat.
- **Live Screen Mirroring H.264**: Streaming layar antar perangkat dengan kontrol sentuh/gamepad netral + pengaturan opasitas tombol.
- **AirDrop & Device Chat**: Kirim berkas langsung dan ruang chat khusus antar perangkat yang terhubung dalam satu Field.

### 5. Suara, Bahasa & Personalisasi
- **Suara TTS & Sinkronisasi Bahasa**: Kategori suara via dropdown, carousel pemilihan suara beranimasi, serta sinkronisasi bahasa antarmuka & balasan AI (`Indonesia`, `English`, `日本語`, `한국어`, `中文`, `Español`).
- **Tema Adaptif**: Dark Mode, Light Mode, Liquid Glass, Frosted Glass (dengan slider intensitas blur), dan Solid.

---

## Panduan Setup & Perubahan

- **[Changelog Lengkap](CHANGELOG.md)** — Daftar perubahan rinci di setiap versi rilis.
- **[Panduan Setup API Keys & Model AI](docs/setup-api-keys.md)** — Cara memasang API key dan memilih model utama maupun Studio.
- **[Panduan Setup Firebase Flower Field](docs/setup-firebase.md)** — Cara menghubungkan HP ↔ PC melalui Firebase Realtime Database.
- **[Panduan Flower Studio & Tools](docs/panduan-studio-tools.md)** — Panduan lengkap penggunaan Studio, File Manager, Galeri, Terminal, dan Browser.
