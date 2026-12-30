# Kebutuhan Tugas Praktik Pertemuan 4: Sistem Informasi Akademik (Layanan Hasil Studi)

## Metadata
- Mata Kuliah: Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
- Pertemuan: 4 (Use Case Diagram Lanjutan: Generalization dan Collaboration)
- Kasus: Sistem Informasi Akademik (SIA) – Layanan Hasil Studi
- NIM: 2406115
- Versi: v01
- Generalization yang digunakan:
  - Aktor: Mahasiswa dan Dosen -> Civitas Akademika
  - Use Case: Tambah Data Mahasiswa, Ubah Data Mahasiswa, dan Hapus Data Mahasiswa -> Kelola Data Mahasiswa
- Collaboration yang digunakan:
  - SIA-CO01: Input Nilai Mata Kuliah
  - SIA-CO02: Lihat KHS
- Sumber kebutuhan baru: SIA-R07 s.d. SIA-R12

## Skenario
Mahasiswa dan dosen sama-sama merupakan Civitas Akademika yang dapat melihat kalender akademik. Dosen menginput nilai mata kuliah yang diampunya setelah masa perkuliahan berakhir. Mahasiswa melihat Kartu Hasil Studi (KHS) untuk semester yang nilainya sudah dipublikasikan. Admin Akademik mengelola data mahasiswa: menambah data mahasiswa baru, mengubah data mahasiswa, dan menghapus data mahasiswa. Dua use case utama, Input Nilai Mata Kuliah dan Lihat KHS, ditunjukkan realisasinya oleh collaboration yang bersesuaian.

## Daftar Kebutuhan
| ID | Kebutuhan |
| :--- | :--- |
| SIA-R01 s.d. SIA-R06 | Kebutuhan Pertemuan 2 (jadwal kuliah) dan Pertemuan 3 (pengajuan KRS) tetap berlaku dan tidak berubah arti. |
| SIA-R07 | Mahasiswa dan Dosen, sebagai Civitas Akademika, dapat melihat kalender akademik. |
| SIA-R08 | Dosen dapat menginput nilai mata kuliah yang diampunya. |
| SIA-R09 | Mahasiswa dapat melihat KHS untuk semester yang nilainya sudah dipublikasikan. |
| SIA-R10 | Admin Akademik dapat mengelola data mahasiswa. |
| SIA-R11 | Pengelolaan data mahasiswa terdiri dari tiga bentuk khusus: tambah, ubah, dan hapus data mahasiswa. |
| SIA-R12 | Model menunjukkan collaboration yang merealisasikan Input Nilai Mata Kuliah dan Lihat KHS. |

## Batas dan Asumsi
- Kode kebutuhan dimulai dari SIA-R07 agar SIA-R01 s.d. SIA-R02 (Pertemuan 2) serta SIA-R03 s.d. SIA-R06 (Pertemuan 3) tetap mempunyai identitas berbeda.
- Pengguna telah terautentikasi dan memiliki hak akses sesuai peran.
- Kalender akademik adalah agenda resmi institusi (awal semester, batas KRS, masa ujian, dan sejenisnya), berbeda dari jadwal kuliah pada Pertemuan 2.
- Nilai hanya dapat diinput oleh dosen pengampu mata kuliah tersebut. KHS hanya menampilkan nilai yang sudah dipublikasikan.
- Hapus Data Mahasiswa hanya untuk mahasiswa yang tidak memiliki data akademik aktif (ketentuan latihan).
- Pengajuan KRS tetap digambar sebagai bagian diagram kumulatif dari Pertemuan 3. Pembayaran dan perancangan basis data berada di luar tugas ini.

## Hasil Uji Konsistensi
- **Situasi A (Mahasiswa melihat kalender akademik tanpa garis asosiasi langsung dari Mahasiswa):** Tetap benar menurut diagram karena Mahasiswa merupakan aktor khusus dari aktor umum Civitas Akademika, sehingga mewarisi asosiasi Civitas Akademika ke SIA-UC07 (Lihat Kalender Akademik) tanpa perlu garis asosiasi digambar ulang.
- **Situasi B (Dosen yang bukan pengampu mencoba menginput nilai):** Berdasarkan deskripsi SIA-UC08 (Input Nilai Mata Kuliah), prasyarat tidak terpenuhi sehingga sistem menolak akses/penyimpanan nilai dan pascakondisi gagal berlaku (tidak ada nilai yang disimpan).
- **Situasi C (Admin Akademik menghapus data mahasiswa yang masih memiliki data akademik aktif):** Berdasarkan aturan tugas pada SIA-UC13 (Hapus Data Mahasiswa), penghapusan ditolak karena syarat "tidak memiliki data akademik aktif" tidak terpenuhi; data mahasiswa tetap tersimpan.
