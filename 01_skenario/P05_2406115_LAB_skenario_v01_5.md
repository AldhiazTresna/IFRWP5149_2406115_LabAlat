# Lembar Telaah Skenario Use Case Pertemuan 5: Studi Kasus LAB

## Metadata
- Mata Kuliah: Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
- Pertemuan: 5 (Skenario Use Case: Dari Diagram ke Langkah Kegiatan)
- Kasus: Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus (LAB)
- NIM: 2406115
- Versi: v01
- Diagram Acuan: `04_model_analisis/P04/LAB/P04_2406115_LAB_usecase_v01.drawio` (tidak diubah)
- Cakupan: Penelaahan 12 tabel skenario studi kasus LAB (Tabel 5.1 dan Tabel 5.3 s.d. Tabel 5.13)

## 1. Tabel Penelusuran 12 Skenario LAB terhadap Diagram Pertemuan 4

| No | ID & Nama Use Case | Tabel Referensi | Aktor pada Tabel vs Diagram | Relasi yang Ditelusur | Hasil Pencocokan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | LAB-UC01 Lihat Ketersediaan Peralatan | Tabel 5.3 | Peminjam (berlaku untuk Mahasiswa dan Dosen) — Sesuai | Asosiasi dari Peminjam; Generalization aktor Mahasiswa & Dosen -> Peminjam | Sesuai. Skenario ditulis satu kali atas nama aktor umum Peminjam. |
| 2 | LAB-UC03 Ajukan Peminjaman | Tabel 5.1 | Peminjam (berlaku untuk Mahasiswa dan Dosen) — Sesuai | Asosiasi Peminjam; `<<include>>` LAB-UC04 (langkah 2); `<<extend>>` LAB-UC05 (langkah 11-12); Realization LAB-CO01 (keterangan) | Sesuai. Include di Skenario Normal, extend di Skenario Alternative lengkap dengan condition & extension point, collaboration tanpa langkah sendiri. |
| 3 | LAB-UC04 Periksa Ketersediaan | Tabel 5.4 | Peminjam (berjalan di dalam LAB-UC03) — Sesuai | Relasi `<<include>>` dari LAB-UC03 | Sesuai. Dipanggil sebagai perilaku wajib dari UC03, tidak berinteraksi langsung dengan aktor. |
| 4 | LAB-UC05 Cetak Bukti Pengajuan | Tabel 5.5 | Mahasiswa (asosiasi khusus) — Sesuai | Asosiasi khusus Mahasiswa; `<<extend>>` ke LAB-UC03 dengan condition `[mahasiswa memilih cetak]` dan extension point `Bukti pengajuan tersedia` | Sesuai. Kondisi & extension point persis dengan diagram P04. |
| 5 | LAB-UC02 Kelola Data Peralatan | Tabel 5.6 | Petugas Laboratorium — Sesuai | Asosiasi Petugas Laboratorium; Use case umum bagi UC08, UC09, UC10 | Sesuai. Memuat perilaku bersama yang dirujuk oleh ketiga use case khusus. |
| 6 | LAB-UC08 Tambah Data Peralatan | Tabel 5.7 | Petugas Laboratorium — Sesuai | Generalization use case -> LAB-UC02 | Sesuai. Hanya memuat perilaku pembeda (data baru tersimpan) dan merujuk ke Tabel 5.6. |
| 7 | LAB-UC09 Ubah Data Peralatan | Tabel 5.8 | Petugas Laboratorium — Sesuai | Generalization use case -> LAB-UC02 | Sesuai. Hanya memuat perilaku pembeda (data peralatan berubah) dan merujuk ke Tabel 5.6. |
| 8 | LAB-UC10 Hapus Data Peralatan | Tabel 5.9 | Petugas Laboratorium — Sesuai | Generalization use case -> LAB-UC02 | Sesuai. Memuat perilaku pembeda (penghapusan bersyarat tidak sedang dipinjam / tidak ada pengajuan aktif). |
| 9 | LAB-UC06 Proses Keputusan Peminjaman | Tabel 5.10 | Petugas Laboratorium — Sesuai | Asosiasi tunggal dari Petugas Laboratorium | Sesuai. Berdiri sendiri tanpa include/extend/generalization/realization. |
| 10 | LAB-UC07 Lihat Laporan Peminjaman | Tabel 5.11 | Kepala Laboratorium — Sesuai | Asosiasi tunggal dari Kepala Laboratorium | Sesuai. Satu-satunya use case Kepala Laboratorium, berdiri sendiri tanpa relasi lain. |
| 11 | LAB-UC11 Catat Pengembalian Peralatan | Tabel 5.12 | Petugas Laboratorium — Sesuai | Asosiasi Petugas Laboratorium; `<<include>>` LAB-UC12 (langkah 6); Realization LAB-CO02 (keterangan) | Sesuai. Include di Skenario Normal, collaboration disebut di keterangan tanpa langkah kegiatan sendiri. |
| 12 | LAB-UC12 Periksa Kondisi Peralatan | Tabel 5.13 | Petugas Laboratorium (berjalan di dalam LAB-UC11) — Sesuai | Relasi `<<include>>` dari LAB-UC11 | Sesuai. Berjalan di dalam UC11 untuk memeriksa dan mencatat kondisi (Baik, Rusak Ringan, Rusak Berat). |

## 2. Catatan Pemeriksaan Khusus: Kepala Laboratorium
Aktor **Kepala Laboratorium** hanya mempunyai satu use case, yaitu **LAB-UC07 Lihat Laporan Peminjaman**. Pada diagram kumulatif Pertemuan 4, `LAB-UC07` tidak mempunyai relasi `<<include>>`, `<<extend>>`, generalization, maupun realization. Oleh karena itu, Tabel 5.11 (`LAB-UC07`) berdiri sendiri dan tidak memuat langkah rujukan ke use case atau collaboration lain.

## 3. Checklist Penilaian (Bagian C.4)
| No | Butir Checklist | Status | Keterangan Penelusuran |
| :--- | :--- | :--- | :--- |
| 1 | Seluruh field tabel terisi: Nama use case, Aktor, Tujuan, Deskripsi, kolom Kegiatan & Respon sistem, Skenario Normal, Skenario Alternative, dan Skenario Akhir. | [x] Sesuai | Ke-12 tabel LAB (Tabel 5.1 & 5.3-5.13) tidak memiliki field kosong. |
| 2 | Langkah berurutan, satu aksi per langkah, dan penomoran berlanjut dari Skenario Normal ke Skenario Alternative tanpa pengulangan. | [x] Sesuai | Seluruh tabel melanjutkan penomoran di Skenario Alternative (contoh: UC03 dari 6 ke 7, UC11 dari 10 ke 11). |
| 3 | Kolom Kegiatan hanya berisi aksi aktor dan kolom Respon sistem hanya berisi tanggapan sistem. | [x] Sesuai | Pemisahan aktor dan sistem konsisten di seluruh tabel. |
| 4 | Data yang dimasukkan dan ditampilkan disebut eksplisit (nama field, nilai, status). | [x] Sesuai | Contoh: status `Menunggu Keputusan`, `Dipinjam`, `Disetujui`, `Ditolak`, `Selesai`, serta kondisi `Baik`, `Rusak Ringan`, `Rusak Berat`. |
| 5 | Relasi include ditulis sebagai langkah rujukan di Skenario Normal tanpa menyalin langkahnya. | [x] Sesuai | UC03 merujuk UC04 pada langkah 2; UC11 merujuk UC12 pada langkah 6. |
| 6 | Relasi extend ditulis sebagai cabang bersyarat di Skenario Alternative lengkap dengan condition & extension point. | [x] Sesuai | UC03 langkah 11-12 merujuk UC05 dengan condition `[mahasiswa memilih cetak]` dan extension point `Bukti pengajuan tersedia`. |
| 7 | Generalization aktor diterapkan (ditulis satu kali atas nama aktor umum + catatan aktor khusus). | [x] Sesuai | UC01 dan UC03 ditulis atas nama `Peminjam (berlaku untuk Mahasiswa dan Dosen)`. |
| 8 | Generalization use case diterapkan (umum = bersama, khusus = pembeda + rujukan). | [x] Sesuai | UC02 menjadi acuan bersama bagi UC08, UC09, dan UC10. |
| 9 | Collaboration disebut pada keterangan tabel use case tanpa langkah kegiatan sendiri. | [x] Sesuai | `LAB-CO01` disebut pada UC03, `LAB-CO02` disebut pada UC11. |
| 10 | Setiap tabel mempunyai Skenario Alternative dan Skenario Akhir. | [x] Sesuai | Seluruh 12 tabel LAB memuat kedua bagian tersebut. |
| 11 | Nama, ID, aktor, condition, dan extension point sama persis dengan diagram P04. | [x] Sesuai | Konsisten dengan `P04_2406115_LAB_usecase_v01.drawio`. |
| 12 | Catatan pemeriksaan Kepala Laboratorium (`LAB-UC07` berdiri sendiri). | [x] Sesuai | Dicantumkan pada bagian 2 di atas. |
| 13 | Berkas diagram P04 tidak diubah; dokumen disimpan di `01_skenario` dengan nama & versi benar. | [x] Sesuai | Diagram P04 tetap utuh; disimpan sebagai `P05_2406115_LAB_skenario_v01.md`. |

## 4. Logbook Singkat Pertemuan 5
- **LAB (Studi Kasus):** Seluruh 12 tabel skenario (`LAB-UC01` s.d. `LAB-UC12`) telah ditelaah terhadap diagram kumulatif Pertemuan 4 (`P04_2406115_LAB_usecase_v01.drawio`), checklist C.4 terverifikasi, dan kolom penelusuran terisi lengkap.
- **SIA (Tugas):** 7 tabel skenario tugas (`SIA-UC07` s.d. `SIA-UC13`) telah disusun lengkap pada berkas `01_skenario/P05_2406115_SIA_skenario_v01.md` mengikuti struktur Tabel 5.1.
