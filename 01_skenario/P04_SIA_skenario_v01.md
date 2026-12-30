# Skenario, Katalog Use Case, dan Deskripsi Pertemuan 4: SIA (Layanan Hasil Studi)

## 1. Aktor Umum dan Aktor Khusus
| Aktor | Kedudukan | Tujuan terhadap Sistem |
| :--- | :--- | :--- |
| Civitas Akademika | Umum (general), baru pada P04 | Peran umum bagi pengguna akademik yang mewariskan fungsi melihat kalender akademik kepada Mahasiswa dan Dosen. |
| Mahasiswa | Khusus dari Civitas Akademika, tetap | Melihat kalender akademik (diwarisi), melihat jadwal kuliah, mengajukan KRS, mengunduh bukti pengajuan KRS, dan melihat KHS. |
| Dosen | Khusus dari Civitas Akademika, baru pada P04 | Melihat kalender akademik (diwarisi) dan menginput nilai mata kuliah yang diampunya. |
| Admin Akademik | Tetap | Mengelola jadwal kuliah dan mengelola data mahasiswa (tambah, ubah, hapus). |
| Dosen Wali | Tetap dari P03 | Memproses keputusan KRS mahasiswa. |

## 2. Katalog Use Case Gabungan
| ID | Nama Use Case | Aktor Terkait | Sumber Kebutuhan | Status |
| :--- | :--- | :--- | :--- | :--- |
| SIA-UC01 | Lihat Jadwal Kuliah | Mahasiswa | SIA-R01 | Tetap (P02) |
| SIA-UC02 | Kelola Jadwal Kuliah | Admin Akademik | SIA-R02 | Tetap (P02) |
| SIA-UC03 | Ajukan KRS | Mahasiswa | SIA-R03 | Tetap (P03) |
| SIA-UC04 | Validasi KRS | - (`<<include>>` dari SIA-UC03) | SIA-R04 | Tetap (P03) |
| SIA-UC05 | Unduh Bukti Pengajuan KRS | Mahasiswa (`<<extend>>` ke SIA-UC03) | SIA-R05 | Tetap (P03) |
| SIA-UC06 | Proses Keputusan KRS | Dosen Wali | SIA-R06 | Tetap (P03) |
| SIA-UC07 | Lihat Kalender Akademik | Civitas Akademika | SIA-R07 | Baru (P04) |
| SIA-UC08 | Input Nilai Mata Kuliah | Dosen | SIA-R08 | Baru (P04) |
| SIA-UC09 | Lihat KHS | Mahasiswa | SIA-R09 | Baru (P04) |
| SIA-UC10 | Kelola Data Mahasiswa | Admin Akademik | SIA-R10 | Baru (P04) |
| SIA-UC11 | Tambah Data Mahasiswa | - (khusus dari SIA-UC10) | SIA-R11 | Baru (P04) |
| SIA-UC12 | Ubah Data Mahasiswa | - (khusus dari SIA-UC10) | SIA-R11 | Baru (P04) |
| SIA-UC13 | Hapus Data Mahasiswa | - (khusus dari SIA-UC10) | SIA-R11 | Baru (P04) |

## 3. Keputusan Generalization Aktor
- **Mahasiswa** dan **Dosen** adalah bentuk khusus dari **Civitas Akademika**.
- **Fungsi yang diwarisi:** Melihat kalender akademik (`SIA-UC07`).
- **Alasan:** Keduanya berbagi fungsi yang sama terhadap kalender akademik resmi institusi, sehingga asosiasi ke `SIA-UC07` cukup digambar satu kali dari aktor umum `Civitas Akademika` dengan panah generalization (segitiga kosong) mengarah dari `Mahasiswa` dan `Dosen` menuju `Civitas Akademika`.

## 4. Keputusan Generalization Use Case
- Use case umum: **SIA-UC10 Kelola Data Mahasiswa**.
- Use case khusus dan perilaku pembeda:
  - **SIA-UC11 Tambah Data Mahasiswa:** Menghasilkan data mahasiswa baru yang tersimpan di sistem.
  - **SIA-UC12 Ubah Data Mahasiswa:** Menghasilkan data mahasiswa yang sudah ada menjadi terbarui.
  - **SIA-UC13 Hapus Data Mahasiswa:** Menghasilkan data mahasiswa yang terhapus dengan syarat tidak memiliki data akademik aktif.

## 5. Keputusan Collaboration dan Realization
| ID | Nama Collaboration | Use Case yang Direalisasikan |
| :--- | :--- | :--- |
| SIA-CO01 | Input Nilai Mata Kuliah | SIA-UC08: Input Nilai Mata Kuliah |
| SIA-CO02 | Lihat KHS | SIA-UC09: Lihat KHS |

## 6. Use Case Description: SIA-UC08 Input Nilai Mata Kuliah
| Elemen | Keterangan |
| :--- | :--- |
| ID dan nama | SIA-UC08: Input Nilai Mata Kuliah |
| Sumber kebutuhan | SIA-R08 dan SIA-R12 |
| Tujuan | Nilai mahasiswa pada mata kuliah yang diampu dosen tercatat di sistem |
| Aktor utama | Dosen |
| Pemicu | Dosen memilih menu input nilai setelah masa perkuliahan berakhir |
| Prasyarat | Dosen telah terautentikasi dan merupakan pengampu mata kuliah tersebut |
| Pascakondisi berhasil | Nilai tersimpan untuk mata kuliah terkait dengan status belum terpublikasi |
| Pascakondisi gagal | Tidak ada nilai baru yang tersimpan atau data nilai tidak berubah |
| Collaboration | SIA-CO01: Input Nilai Mata Kuliah |

**Alur Utama:**
1. Dosen memilih mata kuliah yang diampu.
2. Sistem menampilkan daftar mahasiswa peserta mata kuliah.
3. Dosen memasukkan nilai akhir mahasiswa dalam rentang yang sah.
4. Dosen menyimpan nilai.
5. Sistem memvalidasi rentang nilai dan menyimpan nilai tersebut.
6. Sistem menampilkan konfirmasi penyimpanan berhasil.

**Alur Alternatif / Pengecualian:**
- **A1: Dosen bukan pengampu mata kuliah (langkah 1):** Sistem menolak akses dan menampilkan pesan kesalahan. Pascakondisi gagal berlaku.
- **A2: Nilai di luar rentang yang sah (langkah 5):** Sistem menolak penyimpanan dan meminta dosen memperbaiki isian nilai hingga berada dalam rentang yang sah.

## 7. Use Case Description Ringkas: SIA-UC09 Lihat KHS
| Elemen | Keterangan |
| :--- | :--- |
| ID dan nama | SIA-UC09: Lihat KHS |
| Sumber kebutuhan | SIA-R09 dan SIA-R12 |
| Tujuan | Mahasiswa dapat melihat Kartu Hasil Studi (KHS) untuk semester tertentu |
| Aktor utama | Mahasiswa |
| Prasyarat | Mahasiswa telah terautentikasi |
| Pascakondisi berhasil | Sistem menampilkan KHS yang hanya memuat nilai yang sudah dipublikasikan |
| Pascakondisi gagal | Sistem menampilkan pemberitahuan bahwa nilai belum dipublikasikan |
| Collaboration | SIA-CO02: Lihat KHS |
