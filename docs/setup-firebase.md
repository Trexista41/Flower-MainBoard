# Panduan Setup Firebase Realtime Database (Flower Field)

Agar perangkat Android dan Windows Desktop kamu bisa saling terhubung lewat internet (di luar jaringan Wi-Fi/USB lokal), Flower menggunakan **Firebase Realtime Database** milikmu sendiri sehingga data tetap privat dan kuota sepenuhnya milikmu.

---

## Langkah 1 — Buat Proyek Firebase Gratis
1. Buka [Firebase Console](https://console.firebase.google.com/) dan login dengan akun Google kamu.
2. Klik **Add project** → beri nama (mis. `Flower-Field`) → lanjutkan hingga selesai.
3. Di menu kiri, pilih **Build → Realtime Database** → klik **Create Database**.
4. Pilih lokasi server terdekat (mis. **Singapore / asia-southeast1**) → pilih **Start in locked mode** lalu klik **Enable**.
5. Salin **Database URL** di bagian atas tab **Data** (contoh: `https://flower-field-default-rtdb.asia-southeast1.firebasedatabase.app`).

---

## Langkah 2 — Atur Rules Realtime Database
1. Masih di menu **Realtime Database**, buka tab **Rules**.
2. Ganti isi rules dengan konfigurasi berikut, lalu klik **Publish**:

```json
{
  "rules": {
    "homes": {
      "$homeId": {
        ".read": true,
        ".write": true
      }
    },
    "invites": {
      "$code": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

> **Catatan:** Aturan di atas jauh lebih aman karena membatasi akses hanya per `$homeId` dan per `$code` undangan (daftar seluruh Field/kode tidak bisa diintip secara massal). Node `homes` dipakai untuk sinkronisasi perangkat & sinyal koneksi, sedangkan `invites` dipakai untuk fitur kode undangan perangkat baru.

---

## Langkah 3 — Pasang di Aplikasi Flower
1. Buka **Pengaturan → Profil & Field** di HP atau PC.
2. Tempel URL Firebase RTDB kamu pada kolom **URL Field**, lalu klik **Simpan & Hubungkan**.
3. Perangkat pertama yang masuk otomatis menjadi **Owner**.

---

## Langkah 4 — Atur Kata Sandi Owner (Sangat Disarankan)
1. Di bagian **Perangkat & Owner**, masukkan minimal 4 karakter pada kolom **Kata Sandi Owner** lalu tekan **Simpan Sandi**.
2. Kata sandi disimpan dalam bentuk hash **SHA-256 + salt** (tidak pernah disimpan sebagai teks polos).
3. Kegunaan Kata Sandi Owner:
   - Memindahkan status Owner ke perangkat lain secara aman.
   - **Klaim ulang posisi Owner** apabila kamu suatu saat meng-uninstall atau mengganti perangkat baru.
4. Perangkat yang offline/terputus > 3 menit akan dibersihkan otomatis agar database tetap hemat kuota, dan bila Owner terputus maka kepemilikan otomatis turun ke anggota aktif tertua (*generational handover*).
