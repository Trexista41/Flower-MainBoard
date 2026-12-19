# Changelog — Flower

Seluruh perubahan penting untuk rilis Android (`Flower-Android`) dan Windows Desktop (`FlowerDesktop`) dicatat di sini.

---

## v1.0.2 (2026-12-20)

### Pembaruan Sistem Update & Instalasi
- **Fix Sinkronisasi Versi Aplikasi**: Menyamakan versi internal (`FlowerAppVersion`) dengan versi paket Android & Desktop agar informasi versi di *Pengaturan → Tentang* akurat dan dialog pembaruan tidak muncul berulang setelah update terpasang.
- **Deteksi Update 24/7 + ETag**: Interval cek pembaruan dipersingkat menjadi tiap 60 detik dengan `If-None-Match` ETag (hemat kuota API) tanpa perlu menutup & membuka ulang aplikasi.
- **Notifikasi Latar Belakang (Android)**: Layanan latar belakang kini otomatis menampilkan notifikasi sistem saat versi baru terdeteksi; mengetuk notifikasi langsung membuka aplikasi dan menampilkan jendela pembaruan.
- **Auto-Close Installer Android**: Setelah installer APK terbuka, sesi aplikasi lama ditutup bersih agar pembaruan terpasang tuntas.
- **Built-in Update & Uninstall Helper (Windows Desktop)**: Menutup proses aktif secara otomatis sebelum menjalankan installer/uninstaller dengan elevasi UAC (mencegah file lock / Error 5), serta membuka kembali Flower Desktop secara otomatis setelah update selesai.

---

## v1.0.1 (2026-12-20)

### Fitur Baru
- **Analisis Video & URL YouTube Native**: Dukungan analisis URL YouTube dan file video lokal (`.mp4`, `.mov`, `.webm`, `.mkv`) via Gemini untuk rangkuman, pencarian momen, dan timestamp.
- **Data Real-Time & AI Toleran Typo**: Injeksi otomatis hari, tanggal, waktu lokal, cuaca real-time (`wttr.in`), serta pemahaman konteks yang kebal terhadap typo & singkatan santai di seluruh chat AI.
- **Flower Field**: Penamaan ulang ekosistem lintas perangkat menjadi **Field**.

### Perbaikan
- Memperbaiki *force close* di Android saat mengetuk atau menggeser titik navigator riwayat chat di sisi kanan.
- Memperbaiki error scan gambar (*"Vision model is not configured yet"*) ketika API Key Gemini sudah terdaftar di daftar multi-provider sementara model aktif memakai provider lain.
- Memperkuat gerbang verifikasi login & daftar blokir (`/banned_emails`) dengan dual DNS (DoH + sistem), regex ekstraktor email, dan cek sesi tiap 10 detik.
- Memperbaiki stabilitas live screen mirroring H.264 (frame-aligned Access Unit, antrean FIFO berurutan, dan jalur cepat HMAC frame).
- Pembaruan UI *Suara & Bahasa* menggunakan dropdown kategori & carousel suara beranimasi.

---

## v1.0.0 (2026-12-19)

### Rilis Perdana
- Peluncuran **Flower** lintas platform untuk Android & Windows Desktop.
- **Flower Studio** (`Code`, `Research`, `Breakdown`, `Schedule`, `Tools`) dengan riwayat sesi terisolasi per mode dan installer repositori GitHub.
- **Built-in Tools Suite**: File Manager, Galeri Foto, Studio Preview dokumen, Terminal, dan Browser bawaan.
- **Flower Field**: Sinkronisasi perangkat via Firebase RTDB, AirDrop, Device Chat, dan Live Screen Mirroring.
- **Antarmuka Adaptif**: Liquid Glass, Frosted Glass dengan slider blur, Light/Dark Mode, serta dukungan multi-bahasa.
