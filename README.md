# SPENSAGO NILAI PRO — SMP Negeri 1 Gondang (Kelas VII-A s.d. IX-H)

Aplikasi web progresif (PWA) untuk pengolahan nilai formatif, sumatif (STS & ASAS), katrol nilai rapor otomatis, serta pembuatan deskripsi capaian kompetensi siap salin ke **e-Rapor** untuk seluruh **753 siswa (24 rombel: VII-A s.d. IX-H)** di **SMP Negeri 1 Gondang**.

## Fitur Utama
- **Database Lengkap 753 Siswa (24 Kelas):** Seluruh rombel kelas VII-A s.d. IX-H sudah terisi lengkap (Nomor Urut, NIS, NISN 10 digit, Nama Lengkap, dan L/P), serta mempertahankan nilai yang sudah terisi pada kelas VII-A s.d. VII-D dan IX-G s.d. IX-H.
- **Perhitungan Otomatis & Real-time:** Menghitung rata-rata formatif, nilai akhir murni berbobot, status ketuntasan KKTP, katrol linear, bonus pengurus kelas, hingga deskripsi capaian kompetensi sesuai jenjang.
- **100% Offline-First (PWA):** Didukung `manifest.json` dan `sw.js` sehingga dapat diinstal langsung ke layar utama Android, iOS, Tablet, maupun PC/Laptop dan berjalan tanpa kuota internet.
- **Ekspor & Cetak Resmi:** Mendukung ekspor multi-sheet ke Microsoft Excel (`.xlsx`) serta cetak daftar nilai lengkap dengan kop surat resmi SMP Negeri 1 Gondang.

## Cara Deploy ke GitHub Pages
1. Buat repositori baru di GitHub (misalnya: `nilai-spensago`).
2. Ekstrak seluruh isi file ZIP ini dan unggah (`Upload files`) ke cabang `main` repositori Anda (pastikan `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, dan `README.md` berada di root repositori).
3. Buka menu **Settings → Pages** pada repositori GitHub Anda.
4. Pada bagian **Build and deployment → Source**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu sekitar 1–2 menit hingga tautan GitHub Pages aktif dan siap diakses dari seluruh perangkat.

---
*Powered by Ilyas Auliya Alqarany Spensago*
