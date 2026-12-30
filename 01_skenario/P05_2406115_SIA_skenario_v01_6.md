# Skenario Use Case Pertemuan 5: Sistem Informasi Akademik (SIA) - Layanan Hasil Studi

## Metadata
- Mata Kuliah: Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
- Pertemuan: 5 (Skenario Use Case: Dari Diagram ke Langkah Kegiatan)
- Kasus: Sistem Informasi Akademik (SIA) - Layanan Hasil Studi
- NIM: 2406115
- Versi: v01
- Diagram Acuan: `04_model_analisis/P04/SIA/P04_2406115_SIA_usecase_v01.drawio` (tidak diubah)
- Sumber Kebutuhan: `SIA-R07` s.d. `SIA-R12` (Jobsheet Pertemuan 4)
- Cakupan: 7 tabel skenario (`SIA-UC07` s.d. `SIA-UC13`)

---

## Tabel 1: Skenario Use Case SIA-UC07 Lihat Kalender Akademik

| Field | Isi |
| :--- | :--- |
| **Nama use case** | SIA-UC07 Lihat Kalender Akademik |
| **Aktor** | Civitas Akademika (berlaku untuk Mahasiswa dan Dosen) |
| **Tujuan** | Civitas Akademika dapat melihat agenda resmi akademik institusi pada semester yang dipilih |
| **Deskripsi** | Civitas Akademika membuka menu kalender akademik, memilih semester atau periode, dan melihat agenda resmi institusi seperti awal semester, batas KRS, dan masa ujian |
| **Kegiatan** | **Respon sistem** |
| **Skenario Normal** | |
| 1. Civitas Akademika membuka fungsi Lihat Kalender Akademik | |
| | 2. Sistem menampilkan daftar semester atau periode akademik |
| 3. Civitas Akademika memilih semester yang diinginkan | |
| | 4. Sistem menampilkan kalender akademik berisi tanggal dan kegiatan resmi (awal semester, batas KRS, masa ujian) untuk semester terpilih |
| **Skenario Alternative** | |
| 5. Kalender akademik untuk semester terpilih belum tersedia (cabang dari langkah 4) | |
| | 6. Sistem menampilkan pesan kalender akademik belum tersedia untuk semester tersebut |
| **Skenario Akhir** | Use case selesai jika kalender akademik semester yang dipilih ditampilkan; jika belum tersedia, use case selesai dengan menampilkan pesan tersebut. |

**Keterangan:** Skenario ditulis satu kali atas nama aktor umum `Civitas Akademika` dan berlaku bagi aktor khusus `Mahasiswa` serta `Dosen` sesuai generalization pada diagram Pertemuan 4.

---

## Tabel 2: Skenario Use Case SIA-UC08 Input Nilai Mata Kuliah

| Field | Isi |
| :--- | :--- |
| **Nama use case** | SIA-UC08 Input Nilai Mata Kuliah |
| **Aktor** | Dosen |
| **Tujuan** | Nilai akhir mahasiswa pada mata kuliah yang diampu dosen tercatat di dalam sistem |
| **Deskripsi** | Dosen memilih mata kuliah yang diampunya setelah masa perkuliahan berakhir, memasukkan nilai akhir mahasiswa dalam rentang yang sah, dan menyimpan nilai tersebut. Prasyarat: dosen telah terautentikasi dan merupakan pengampu mata kuliah tersebut |
| **Kegiatan** | **Respon sistem** |
| **Skenario Normal** | |
| 1. Dosen membuka fungsi Input Nilai Mata Kuliah | |
| | 2. Sistem menampilkan daftar mata kuliah yang diampu dosen |
| 3. Dosen memilih mata kuliah yang akan dinilai | |
| | 4. Sistem memeriksa hak akses dosen sebagai pengampu dan menampilkan daftar mahasiswa peserta mata kuliah |
| 5. Dosen mengisi nilai akhir mahasiswa dalam rentang yang sah | |
| | 6. Sistem memvalidasi rentang nilai dan menampilkan ringkasan isian nilai |
| 7. Dosen menyimpan nilai akhir | |
| | 8. Sistem menyimpan nilai dengan status Belum Dipublikasikan dan menampilkan konfirmasi penyimpanan berhasil |
| **Skenario Alternative** | |
| 9. Dosen bukan pengampu mata kuliah yang dipilih (cabang dari langkah 4) | |
| | 10. Sistem menolak akses input nilai dan menampilkan pesan bahwa dosen bukan pengampu mata kuliah tersebut |
| 11. Nilai yang dimasukkan berada di luar rentang yang sah atau belum lengkap (cabang dari langkah 6) | |
| | 12. Sistem menolak penyimpanan dan meminta dosen memperbaiki isian nilai hingga berada dalam rentang yang sah |
| **Skenario Akhir** | Use case selesai jika nilai akhir tersimpan dengan status Belum Dipublikasikan; jika dosen bukan pengampu atau nilai di luar rentang yang sah, tidak ada nilai yang disimpan. |

**Keterangan:** Use case ini direalisasikan oleh collaboration `SIA-CO01 Input Nilai Mata Kuliah`. Collaboration tersebut tidak mempunyai langkah kegiatan sendiri pada tabel ini.

---

## Tabel 3: Skenario Use Case SIA-UC09 Lihat KHS

| Field | Isi |
| :--- | :--- |
| **Nama use case** | SIA-UC09 Lihat KHS |
| **Aktor** | Mahasiswa |
| **Tujuan** | Mahasiswa dapat melihat Kartu Hasil Studi (KHS) untuk semester yang nilainya sudah dipublikasikan |
| **Deskripsi** | Mahasiswa membuka fungsi KHS, memilih semester, dan sistem menampilkan daftar nilai mata kuliah yang sudah berstatus Dipublikasikan |
| **Kegiatan** | **Respon sistem** |
| **Skenario Normal** | |
| 1. Mahasiswa membuka fungsi Lihat KHS | |
| | 2. Sistem menampilkan daftar semester akademik yang pernah diikuti mahasiswa |
| 3. Mahasiswa memilih semester yang akan dilihat | |
| | 4. Sistem memeriksa status publikasi nilai untuk semester terpilih |
| | 5. Sistem menampilkan KHS yang berisi daftar mata kuliah dan nilai yang berstatus Dipublikasikan |
| **Skenario Alternative** | |
| 6. Nilai pada semester terpilih belum dipublikasikan (cabang dari langkah 4) | |
| | 7. Sistem tidak menampilkan nilai dan memberikan pesan bahwa nilai semester tersebut belum dipublikasikan |
| **Skenario Akhir** | Use case selesai jika KHS dengan nilai berstatus Dipublikasikan ditampilkan; jika nilai belum dipublikasikan, KHS tidak ditampilkan dan mahasiswa menerima pesan pemberitahuan. |

**Keterangan:** Use case ini direalisasikan oleh collaboration `SIA-CO02 Lihat KHS`. Collaboration tersebut tidak mempunyai langkah kegiatan sendiri pada tabel ini.

---

## Tabel 4: Skenario Use Case SIA-UC10 Kelola Data Mahasiswa

| Field | Isi |
| :--- | :--- |
| **Nama use case** | SIA-UC10 Kelola Data Mahasiswa |
| **Aktor** | Admin Akademik |
| **Tujuan** | Data mahasiswa terkelola melalui satu fungsi pengelolaan bersama |
| **Deskripsi** | Admin Akademik membuka fungsi pengelolaan data mahasiswa, memilih bentuk pengelolaan (tambah, ubah, atau hapus), dan menyimpan perubahan. Bentuk khusus tambah, ubah, dan hapus dijabarkan pada tabel `SIA-UC11`, `SIA-UC12`, dan `SIA-UC13` |
| **Kegiatan** | **Respon sistem** |
| **Skenario Normal** | |
| 1. Admin Akademik membuka fungsi Kelola Data Mahasiswa | |
| | 2. Sistem menampilkan daftar data mahasiswa |
| 3. Admin Akademik memilih bentuk pengelolaan, yaitu tambah, ubah, atau hapus | |
| | 4. Sistem menampilkan formulir sesuai bentuk pengelolaan yang dipilih |
| 5. Admin Akademik mengisi atau mengonfirmasi data mahasiswa | |
| | 6. Sistem memeriksa kelengkapan dan keabsahan data mahasiswa |
| 7. Admin Akademik menyimpan perubahan | |
| | 8. Sistem menyimpan perubahan data mahasiswa dan menampilkan konfirmasi |
| **Skenario Alternative** | |
| 9. Data mahasiswa tidak lengkap atau tidak sah (cabang dari langkah 6) | |
| | 10. Sistem menolak penyimpanan dan menampilkan pesan kesalahan data |
| **Skenario Akhir** | Use case selesai jika perubahan data mahasiswa tersimpan; jika data tidak lengkap atau tidak sah, perubahan tidak tersimpan. |

**Keterangan:** Use case umum bagi `SIA-UC11 Tambah Data Mahasiswa`, `SIA-UC12 Ubah Data Mahasiswa`, dan `SIA-UC13 Hapus Data Mahasiswa`.

---

## Tabel 5: Skenario Use Case SIA-UC11 Tambah Data Mahasiswa

| Field | Isi |
| :--- | :--- |
| **Nama use case** | SIA-UC11 Tambah Data Mahasiswa |
| **Aktor** | Admin Akademik |
| **Tujuan** | Data mahasiswa baru tersimpan sebagai bentuk khusus dari pengelolaan data mahasiswa |
| **Deskripsi** | Admin Akademik mengisi data mahasiswa baru dan menyimpannya ke dalam sistem; langkah bersama mengikuti Tabel skenario `SIA-UC10` |
| **Kegiatan** | **Respon sistem** |
| **Skenario Normal** | |
| 1. Admin Akademik membuka fungsi Tambah Data Mahasiswa | |
| | 2. Sistem menampilkan formulir data mahasiswa baru (NIM, nama, program studi, angkatan) |
| 3. Admin Akademik mengisi data mahasiswa baru | |
| | 4. Sistem memeriksa kelengkapan data mahasiswa baru |
| 5. Admin Akademik menyimpan data mahasiswa baru | |
| | 6. Sistem menyimpan data mahasiswa baru dan menampilkan konfirmasi berhasil |
| **Skenario Alternative** | |
| 7. Data tidak lengkap atau NIM sudah terdaftar (cabang dari langkah 4) | |
| | 8. Sistem menolak penyimpanan dan meminta Admin Akademik melengkapi atau memperbaiki data |
| **Skenario Akhir** | Use case selesai jika data mahasiswa baru tersimpan; jika data tidak lengkap atau NIM sudah terdaftar, data tidak tersimpan. |

**Keterangan:** Use case khusus dari `SIA-UC10 Kelola Data Mahasiswa`. Perilaku pembeda: data mahasiswa baru tersimpan. Langkah bersama mengikuti Tabel skenario `SIA-UC10`.

---

## Tabel 6: Skenario Use Case SIA-UC12 Ubah Data Mahasiswa

| Field | Isi |
| :--- | :--- |
| **Nama use case** | SIA-UC12 Ubah Data Mahasiswa |
| **Aktor** | Admin Akademik |
| **Tujuan** | Data mahasiswa berubah sebagai bentuk khusus dari pengelolaan data mahasiswa |
| **Deskripsi** | Admin Akademik memilih data mahasiswa yang ada, mengubah datanya, dan menyimpan perubahan; langkah bersama mengikuti Tabel skenario `SIA-UC10` |
| **Kegiatan** | **Respon sistem** |
| **Skenario Normal** | |
| 1. Admin Akademik memilih data mahasiswa yang akan diubah | |
| | 2. Sistem menampilkan data mahasiswa saat ini |
| 3. Admin Akademik mengubah data mahasiswa | |
| | 4. Sistem memeriksa kelengkapan perubahan data |
| 5. Admin Akademik menyimpan perubahan | |
| | 6. Sistem menyimpan data mahasiswa yang telah diubah dan menampilkan konfirmasi berhasil |
| **Skenario Alternative** | |
| 7. Data mahasiswa tidak ditemukan (cabang dari langkah 2) | |
| | 8. Sistem menampilkan pesan data mahasiswa tidak ditemukan |
| **Skenario Akhir** | Use case selesai jika perubahan data mahasiswa tersimpan; jika data tidak ditemukan, perubahan tidak tersimpan. |

**Keterangan:** Use case khusus dari `SIA-UC10 Kelola Data Mahasiswa`. Perilaku pembeda: data mahasiswa berubah. Langkah bersama mengikuti Tabel skenario `SIA-UC10`.

---

## Tabel 7: Skenario Use Case SIA-UC13 Hapus Data Mahasiswa

| Field | Isi |
| :--- | :--- |
| **Nama use case** | SIA-UC13 Hapus Data Mahasiswa |
| **Aktor** | Admin Akademik |
| **Tujuan** | Data mahasiswa terhapus sebagai bentuk khusus dari pengelolaan data mahasiswa |
| **Deskripsi** | Admin Akademik memilih data mahasiswa, mengonfirmasi penghapusan, dan sistem menghapus data jika memenuhi syarat tidak memiliki data akademik aktif; langkah bersama mengikuti Tabel skenario `SIA-UC10` |
| **Kegiatan** | **Respon sistem** |
| **Skenario Normal** | |
| 1. Admin Akademik memilih data mahasiswa yang akan dihapus | |
| | 2. Sistem memeriksa bahwa mahasiswa tidak memiliki data akademik aktif |
| 3. Admin Akademik mengonfirmasi penghapusan | |
| | 4. Sistem menghapus data mahasiswa dan menampilkan konfirmasi penghapusan berhasil |
| **Skenario Alternative** | |
| 5. Mahasiswa masih memiliki data akademik aktif (cabang dari langkah 2) | |
| | 6. Sistem menolak penghapusan dan menampilkan pesan bahwa mahasiswa masih memiliki data akademik aktif |
| **Skenario Akhir** | Use case selesai jika data mahasiswa terhapus; jika mahasiswa masih memiliki data akademik aktif, data tidak terhapus. |

**Keterangan:** Use case khusus dari `SIA-UC10 Kelola Data Mahasiswa`. Perilaku pembeda: data mahasiswa terhapus dengan syarat tidak ada data akademik aktif. Langkah bersama mengikuti Tabel skenario `SIA-UC10`.
