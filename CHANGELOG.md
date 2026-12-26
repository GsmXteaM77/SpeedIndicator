# Changelog

Semua perubahan penting proyek ini dicatat di sini. Riwayat v1.0–v5.1 adalah
rilis pengembang asli [Darkstar085](https://github.com/Darkstar085/SpeedIndicator/releases),
entri mod GsmXteaM ditandai khusus.

## Mod GsmXteaM — 2026-12-27

Edisi bahasa Indonesia dari SpeedIndicator v5.1 (aplikasi versi 7.9).

- Bahasa Indonesia full: 162 string diterjemahkan dan dijadikan bahasa
  bawaan (`values`), 85 folder bahasa lain dihapus, placeholder terverifikasi
  utuh.
- Sisa teks Inggris hardcoded di kode diterjemahkan: Today → Hari Ini,
  7 Days → 7 Hari, This Month → Bulan Ini, Mobile → Seluler,
  Yesterday → Kemarin, Speed Monitor → Pemantau Kecepatan.
- Header kolom riwayat: DATE → TANGGAL, MOBILE → SELULER.
- Pemformat tanggal yang memakai `Locale.US` dipaksa locale Indonesia
  (`id-ID`), nama hari dan bulan tampil Sen–Min dan Jan–Des.
- Menu Tentang disesuaikan:
  - Sumber membuka [github.com/GsmXteaM77](https://github.com/GsmXteaM77)
  - Kontak membuka Telegram [@crv9x](https://t.me/crv9x)
  - Dukungan langsung membuka WhatsApp
    [085926412675](https://wa.me/6285926412675) tanpa dialog donasi
  - Lisensi diganti menu Changelog yang membuka
    [GitHub Releases pengembang asli](https://github.com/Darkstar085/SpeedIndicator/releases)
  - Deskripsi keterangan tiap menu dipertahankan seperti aslinya,
    kecuali Changelog.
- README ditulis ulang gaya berbeda bahasa Indonesia, branding GsmXteaM,
  kredit pengembang asli Darkstar085 (Sipun) dan lisensi MIT dipertahankan.
- Terbukti bekerja dengan baik di Samsung Galaxy Tab A9 (SM-X115).

## v5.1 — rilis asli Darkstar085

- Naikkan versi aplikasi ke 5.1
- Perbarui toolchain Android dan Gradle
- Tambahkan permukaan kaca (glass) dan haluskan transisi layar
- Bersihkan pengaturan dan utilitas platform
- Tata ulang pengaturan dan tambahkan tautan dukungan
- Pandu pengguna melewati setelan terbatas
- Desain ulang dialog pembaruan

## v5.0 — rilis asli Darkstar085

- Naikkan versi aplikasi ke 5.0
- Otentikasi jumlah unduhan rilis dan pilih catatan rilis stabil
- Terbitkan versi Kotlin dan haluskan notifikasi kecepatan
- Perbaiki crash layar pemakaian dasbor
- Jaga pemantauan tidak tertimpa perubahan
- Hentikan indikator status saat tidak ada jaringan
- Haluskan tata letak responsif dan navigasi kaca
- Selaraskan bilah status dasbor dengan tema
- Tangani siklus hidup installer dan WorkManager
- Tunda permintaan izin sampai pengguna mulai
- Nonaktifkan cadangan data aplikasi
- Tambahkan gradien aksen yang dapat diatur
- Tambahkan pilihan warna aksen khusus
- Desain ulang dialog dan alur pembaruan dalam aplikasi
- Tambahkan Dependabot untuk Gradle dan GitHub Actions
- Sederhanakan build debug dan rilis
- Tampilkan pratinjau warna aksen sistem
- Sederhanakan nama dan pengaturan warna aksen
- Pandu pengguna melewati peluncuran pertama
- Sembunyikan navigasi bawah saat menggulir
- Tambahkan palet aksen
- Sederhanakan entri pengaturan dan kata-kata layar kunci
- Tambahkan cakupan smoke AppCard untuk build minified
- Kecualikan data pemakaian dan APK pembaruan dari cadangan
- Berhenti menanyakan pemakaian sesudah hari ini
- Jadikan pengujian riwayat dan izin deterministik
- Baca status pemantauan sebelum pemeriksaan cold-start
- Mulai layanan latar depan sebelum memeriksa status pemantauan
- Format ulang source dan pengujian aplikasi
- Tambahkan pemuatan skeleton ke layar pemakaian
- Haluskan kartu pemakaian dan bilah kemajuan
- Poles tata letak dasbor dan kartu riwayat
- Stabilkan pengaturan waktu latar belakang dan preferensi
- Sesuaikan dasbor dan riwayat ke ukuran layar

## v4.0 — rilis asli Darkstar085

- Naikkan versi aplikasi ke 4.0
- Perluas tech stack dan struktur proyek
- Perbesar badge dan hitung unduhan APK
- Sembunyikan notifikasi saat internet tidak tersedia
- Pakai ulang helper izin bersama
- Hapus jalur kode pemantauan dan pemakaian yang tidak terpakai
- Aktifkan warna dinamis di mode hitam murni
- Utamakan indikator kecepatan status yang tinggi
- Utamakan indikator kecepatan langsung
- Pulihkan pelacakan kecepatan latar belakang
- Jaga popup selaras dengan tema aplikasi
- Tambahkan pilihan tema aplikasi yang dipoles
- Tambahkan animasi kredit hati Lottie
- Haluskan blur kaca dan gaya permukaan
- Haluskan latar bilah navigasi bawah
- Tangani inset bilah navigasi tiga tombol
- Dukung properti penandatanganan rilis lokal
- Kirim notifikasi pembaruan latar belakang
- Bersihkan pembaruan aplikasi tertunda yang basi
- Haluskan notifikasi pembaruan
- Pulihkan umpan balik bilah navigasi bawah

## v3.0 — rilis asli Darkstar085

- Naikkan aplikasi ke versi 3.0
- Perbaiki pengiriman pembaruan aplikasi
- Sederhanakan pengiriman APK Telegram
- Haluskan tata letak layar pengaturan
- Tambahkan sumber GitHub ke pengaturan Tentang
- Haluskan dialog Tentang
- Samakan permukaan navigasi bawah dengan latar aplikasi
- Perbesar ikon kecepatan bilah status
- Pisahkan alur kerja rilis debug dan rilis
- Jaga tata letak baris riwayat konsisten antar rentang
- Selaraskan isi kartu pemakaian dengan statistik langsung
- Tambahkan hitung mundur reset pemakaian
- Tambahkan dasbor gelombang kecepatan reaktif dan isian pemakaian
- Desain ulang navigasi bawah sebagai pil mengambang
- Haluskan riwayat pemakaian dan tata letak pemakaian aplikasi
- Tambahkan bagian pemakaian data aplikasi
- Pisahkan tanggung jawab layanan pemantauan
- Perkuat penanganan jaringan dan pembaruan
- Bersihkan pengujian rute dan notifikasi
- Pisahkan rute navigasi utama dan root
- Selesaikan ekstraksi pemantau jaringan
- Pulihkan impor preferensi non-blocking
- Isolasi logika pemasangan APK
- Isolasi pemantauan jaringan
- Tutupi nilai kecepatan tinggi notifikasi
- Hapus parameter sinyal notifikasi yang tidak terpakai
- Pindahkan status trafik runtime keluar dari lapisan data
- Hapus API snapshot kecepatan yang tidak terpakai
- Pertahankan data pemakaian antar perubahan skema
- Pakai jam monoton untuk pengambilan sampel kecepatan
- Jadikan preferensi non-blocking
- Cegah pemotongan ikon kecepatan bilah status

## v2.0 — rilis asli Darkstar085

- Hapus peringatan API Android yang usang
- Perkuat pemantauan, riwayat, dan penanganan pembaruan
- Tambahkan pengaturan aplikasi tidak dikenal
- Simpan pembaruan terunduh di aplikasi
- Haluskan tata letak dialog pembaruan
- Perbaiki umpan balik tidak ada pembaruan
- Tambahkan pemeriksaan pembaruan manual
- Tambahkan pembaruan rilis GitHub
- Sederhanakan catatan rilis yang dihasilkan
- Haluskan dasbor sesi langsung
- Haluskan hierarki warna pengaturan
- Pakai ikon akses pemakaian yang berbeda
- Tambahkan dialog Tentang
- Jelaskan pengaturan kecepatan unggah
- Satukan warna dasbor dan pengaturan
- Mulai ulang pemantauan sesudah pemulihan jaringan
- Tambahkan tema hitam murni
- Perbaiki notifikasi pemantauan
- Tambahkan status izin pemakaian
- Haluskan proporsi ikon peluncur
- Tangani izin notifikasi sebelum pemantauan
- Atur ulang status sesi pemantauan
- Pertahankan status pemantauan aktif
- Pisahkan atribusi pemakaian jaringan historis
- Cegah penghitungan ganda pemakaian harian

## v1.0 — rilis asli Darkstar085

Rilis awal SpeedIndicator oleh Darkstar085 (Sipun).
