# Review dan Perbaikan Notasi UML - Pertemuan 2
Nama: Aldhiaz Tresna Lugina A
NIM : 2406115

## Tabel Temuan dan Perbaikan (Kasus SIA)
| No. | Temuan | Perbaikan yang Diperlukan | Alasan |
| :---: | :--- | :--- | :--- |
| 1 | Aktor Mahasiswa diletakkan di dalam batas sistem | Pindahkan aktor Mahasiswa ke luar batas sistem (sisi kiri) | Aktor adalah pengguna eksternal, bukan bagian dalam sistem |
| 2 | Fungsi Lihat jadwal kuliah digambar sebagai kotak biasa | Ubah simbol menjadi elips dengan garis solid | Notasi standar use case pada UML adalah elips |
| 3 | Aktor Mahasiswa dihubungkan dengan Kelola jadwal kuliah | Hubungkan Mahasiswa ke Lihat jadwal kuliah, dan Admin akademik ke Kelola jadwal kuliah | Sesuai skenario SIA-R01 dan SIA-R02, mahasiswa tidak berwenang mengelola jadwal |
| 4 | Judul diagram menggunakan judul sistem laboratorium | Ganti judul menjadi Sistem Informasi Akademik | Menjaga konsistensi identitas artefak agar tidak tertukar |

## Jawaban Pertanyaan Review
1. **Mengapa garis asosiasi bukan alur proses?**
   Garis asosiasi tanpa anak panah pada Use Case Diagram hanya menunjukkan partisipasi atau hubungan interaksi antara aktor dan fungsi yang dapat diakses, bukan urutan langkah waktu atau alur kerja.

2. **Hasil uji buka ulang berkas sumber:**
   Semua berkas `.drawio` (LAB dan SIA) telah disimpan, ditutup, dan dibuka kembali di draw.io tanpa kerusakan elemen maupun tata letak, lalu diekspor ke `.png` dengan nama dan versi yang sama (`v01`).
