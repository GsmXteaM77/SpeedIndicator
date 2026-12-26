# Net Speed Indicator — Edisi Indonesia by GsmXteaM

> Pantau kecepatan internet dan pemakaian data langsung dari status bar,
> sekarang full bahasa Indonesia.

![Android](https://img.shields.io/badge/Android-9.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Lisensi](https://img.shields.io/badge/Lisensi-MIT-yellow?style=flat-square)

Repositori ini adalah modifikasi bahasa Indonesia dari
[SpeedIndicator](https://github.com/Darkstar085/SpeedIndicator) karya
**Darkstar085 (Sipun)**. Seluruh source aplikasi sama persis dengan repo
pembuatnya; yang diubah hanya bahasa tampilan dan menu Tentang, sesuai
catatan di [CHANGELOG.md](CHANGELOG.md).

## Yang beda di edisi ini

- **Bahasa Indonesia full** — 162 string diterjemahkan dan dijadikan bahasa
  bawaan, 85 folder bahasa lain dihapus.
- **Teks hardcoded ikut diterjemahkan** — Hari Ini, 7 Hari, Bulan Ini,
  Seluler, Kemarin, Pemantau Kecepatan, header TANGGAL/SELULER.
- **Tanggal format Indonesia** — pemformat tanggal dipaksa locale `id-ID`,
  nama hari dan bulan tampil Sen–Min dan Jan–Des.
- **Menu Tentang disesuaikan** — Sumber, Kontak, dan Dukungan mengarah ke
  GsmXteaM, Lisensi diganti menu Changelog; deskripsi menu tetap aslinya.
- Terbukti bekerja dengan baik di Samsung Galaxy Tab A9 (SM-X115).

## Fitur aplikasi

- Kecepatan unduh dan unggah real-time di status bar dan notifikasi
- Gelombang kecepatan langsung, kecepatan puncak, dan durasi sesi
- Pemakaian data Wi-Fi dan seluler terpisah
- Pemakaian data per aplikasi dengan pencarian dan pengurutan
- Riwayat pemakaian 7 hari, bulanan, dan 3 bulan
- Tema sistem, terang, gelap, dan Pure Black OLED dengan warna dinamis
- Layanan latar depan yang pulih otomatis dan mulai setelah perangkat menyala
- Pemeriksaan pembaruan dari GitHub Releases

## Tangkapan layar

<p align="center">
  <img width="48%" alt="Dasbor" src=".github/assets/dashboard.png" />
  <img width="48%" alt="Riwayat" src=".github/assets/history.png" />
</p>
<p align="center">
  <img width="48%" alt="Pemakaian Aplikasi" src=".github/assets/app-usage.png" />
  <img width="48%" alt="Pengaturan" src=".github/assets/settings.png" />
</p>

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Bahasa | Kotlin, Java 17 |
| Android | Min API 28, target API 37 |
| UI | Jetpack Compose, Material 3 |
| Penyimpanan | Room, Preferences DataStore |
| Asinkron | Kotlin Coroutines / Flow, WorkManager |
| Injeksi dependensi | Hilt |

Struktur proyek satu modul aplikasi (`:app`) dengan paket `core`, `data`,
`domain`, dan `ui` di `app/src/main/kotlin/com/sipun/netspeedindicator/`.

## Membangun dari source

Butuh Android Studio, JDK 17, dan Android SDK 37.

```bash
git clone https://github.com/GsmXteaM77/SpeedIndicator.git
cd SpeedIndicator
./gradlew assembleDebug
```

APK debug hasil build ada di `app/build/outputs/apk/debug/`.

## Izin yang dipakai

- **Akses Pemakaian** — untuk melacak pemakaian data. Di Android 13+ untuk
  APK sideload, izinkan dulu lewat Pengaturan → Aplikasi → Net Speed
  Indicator → ⋮ → Izinkan setelan terbatas.
- **Optimasi Baterai** — dapat dimatikan agar pemantauan terus berjalan.
- **Pasang Aplikasi Tidak Dikenal** — untuk memasang pembaruan dari aplikasi.

## Kontak

- GitHub: [github.com/GsmXteaM77](https://github.com/GsmXteaM77)
- Telegram: [@crv9x](https://t.me/crv9x)
- WhatsApp: [085926412675](https://wa.me/6285926412675)

Untuk request mod aplikasi Premium, chat WhatsApp di atas.

## Kredit dan lisensi

- Pengembang asli: **Darkstar085 (Sipun)** —
  [github.com/Darkstar085/SpeedIndicator](https://github.com/Darkstar085/SpeedIndicator)
- Terinspirasi dari
  [NetSpeedIndicator](https://github.com/ronyaburaihan/NetSpeedIndicator)
- Mod bahasa Indonesia: **Modder Indonesia GsmXteaM**
- Lisensi: [MIT](LICENSE) — pemberitahuan hak cipta pengembang asli
  dipertahankan sesuai syarat lisensi.

---

**Net Speed Indicator** — kecepatan jaringanmu, sekali lihat langsung tahu.
Dibuat dengan ❤️ by GsmXteaM.
