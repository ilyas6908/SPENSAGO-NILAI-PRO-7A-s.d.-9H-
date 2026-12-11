# 📊 SPENSAGO NILAI PRO (7A s.d. 9H)
**Aplikasi Pengolah Nilai, ASAS Ganjil, Katrol Rapor & Deskripsi e-Rapor SMP Negeri 1 Gondang**

[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Tablet%20%7C%20PC-0f766e.svg)](#)
[![Offline Ready](https://img.shields.io/badge/Mode-Offline%20PWA%20Ready-115e59.svg)](#)
[![Semester](https://img.shields.io/badge/Tahun%20Ajaran-Ganjil%202026%2F2027-b45309.svg)](#)

**SPENSAGO NILAI PRO** adalah aplikasi web progresif (*Progressive Web App*) mandiri yang dirancang untuk memudahkan guru mata pelajaran di **SMP Negeri 1 Gondang** dalam merekapitulasi nilai formatif, Sumatif Tengah Semester (STS), dan Asesmen Sumatif Akhir Semester (ASAS) Ganjil Tahun Ajaran 2026/2027, lengkap dengan pengolahan katrol rapor dan generator deskripsi e-Rapor otomatis.

---

## ✨ Fitur Utama

* **Cakupan Lengkap 24 Rombel (`7A` s.d. `9H`):** Mendukung penuh pengelolaan nilai untuk Kelas VII, VIII, dan IX, serta dilengkapi tombol **`+ Tambah Kelas`** apabila dibutuhkan rombel tambahan.
* **Sinkronisasi Otomatis ASAS Ganjil:** Pengisian skor ASAS langsung terintegrasi ke perhitungan **Nilai Akhir Murni** (dengan pembobotan adaptif) dan **Nilai Rapor Final**.
* **Katrol Linear Proporsional & Bonus Keaktifan:** Menghitung nilai rapor secara adil sesuai **KKTP (76)** dan target batas atas kelas, termasuk akumulasi poin tambahan untuk pengurus kelas (*Ketua, Wakil, Sekretaris, Bendahara*).
* **Generator Deskripsi e-Rapor Otomatis:** Menyusun kalimat capaian kompetensi Kurikulum Merdeka secara otomatis berdasarkan tingkat penguasaan siswa untuk masing-masing jenjang kelas.
* **Pengaturan Parameter Global:** Ubah nilai KKTP, persentase bobot penilaian, maupun target katrol di satu menu dan seluruh kelas akan langsung menyesuaikan.
* **Input Massal & Ekspor Dokumen:**
  * Mendukung fitur **Tempel Data Siswa** (*copy-paste* langsung dari Microsoft Excel).
  * **Ekspor ke Excel (`.xlsx`)** kapan saja untuk pencadangan data.
  * **Cetak / Simpan PDF (A4/F4)** lengkap dengan kop surat resmi **SMP Negeri 1 Gondang** dan blok tanda tangan pengesahan.
* **100% Offline-Ready:** Menggunakan *Service Worker* dan penyimpanan lokal perangkat sehingga tetap aman digunakan meskipun tanpa koneksi internet.

---

## 📲 Cara Instalasi di Berbagai Perangkat

Aplikasi ini dapat dipasang layaknya aplikasi *native* langsung melalui tautan **GitHub Pages** repositori ini:

### 1. Android (HP & Tablet)
* **Instalasi Langsung (PWA):** Buka tautan aplikasi melalui **Google Chrome**, ketuk ikon **Titik Tiga (`⋮`)** di pojok kanan atas, lalu pilih **Instal Aplikasi** atau **Tambahkan ke Layar Utama**.
* **Kompilasi ke File `.APK`:** Tempelkan URL GitHub Pages repositori ini ke layanan *URL-to-APK* seperti [PWABuilder](https://www.pwabuilder.com/), [Median.co](https://median.co/), atau [WebIntoApp](https://www.webintoapp.com/) untuk mengunduh file installer `.apk`.

### 2. iOS (iPhone & iPad)
* Buka tautan aplikasi menggunakan browser **Safari**, ketuk tombol **Bagikan (`Share ⬆`)**, lalu pilih **Tambahkan ke Layar Utama (`Add to Home Screen`)**.

### 3. PC / Laptop (Windows, macOS, Linux)
* Buka tautan aplikasi di **Google Chrome** atau **Microsoft Edge**, klik ikon **Instal (`⊕`)** di sisi kanan bilah alamat URL agar ikon aplikasi terpasang di *Desktop* dan *Start Menu*.

---

## 🔒 Catatan Privasi & Keamanan Data
* Seluruh perubahan nilai yang Anda input di dalam aplikasi tersimpan secara lokal di browser/perangkat Anda (`LocalStorage`).
* Untuk menjaga kerahasiaan data pribadi siswa (NIS/NISN), disarankan **tidak mengunggah file cadangan `.xlsx`** ke dalam repositori GitHub yang bersifat publik (*Public*).

---

*Dikembangkan untuk mendukung administrasi penilaian di **SMP Negeri 1 Gondang** — Kabupaten Mojokerto.*