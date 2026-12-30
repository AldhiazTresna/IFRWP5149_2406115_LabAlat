# Use Case Description - Sistem Informasi Akademik (Pertemuan 3)

## 1. SIA-UC01: Ajukan KRS
| Bagian | Isi |
| :--- | :--- |
| ID dan nama | SIA-UC01 — Ajukan KRS |
| Sumber kebutuhan | SIA-R03, SIA-R04, SIA-R05 |
| Tujuan | Menghasilkan pengajuan KRS yang tersimpan dengan status menunggu persetujuan dosen wali |
| Aktor utama | Mahasiswa |
| Aktor pendukung | - |
| Pemicu | Mahasiswa memilih menu pengajuan KRS |
| Prasyarat | Mahasiswa telah terautentikasi; data mata kuliah, prasyarat, dan jadwal tersedia |
| Pascakondisi berhasil | Pengajuan KRS tersimpan dengan status Menunggu persetujuan dosen wali |
| Pascakondisi gagal | Tidak ada pengajuan KRS baru yang berhasil tersimpan |
| Include | SIA-UC02 Validasi KRS |
| Extension point | Bukti pengajuan tersedia (pada langkah 6) |
| Extend | SIA-UC03 Unduh bukti pengajuan KRS jika [mahasiswa memilih mengunduh bukti] |
| Aturan bisnis/asumsi | Validasi gagal menyebabkan pengajuan tidak disimpan; KRS tersimpan belum berarti disetujui; unduh bukti bukan syarat keberhasilan |

### Alur Utama
1. Mahasiswa membuka menu pengajuan KRS; sistem menampilkan daftar mata kuliah dan formulir KRS.
2. Mahasiswa memilih mata kuliah yang akan diambil; sistem menampung pilihan.
3. Mahasiswa mengirim pengajuan KRS; sistem menerima permintaan pengajuan.
4. Sistem menjalankan SIA-UC02 Validasi KRS.
5. Jika validasi berhasil, sistem menyimpan pengajuan KRS dengan status Menunggu persetujuan dosen wali.
6. Sistem menampilkan halaman konfirmasi penyimpanan beserta status pengajuan (extension point: Bukti pengajuan tersedia).
7. Mahasiswa mengakhiri proses pengajuan; sistem menutup halaman pengajuan.

### Alur Alternatif / Pengecualian
- 4a. Validasi gagal: Pada langkah 4, jika ditemukan data tidak lengkap, prasyarat tidak terpenuhi, atau benturan jadwal, sistem menolak penyimpanan, menampilkan pesan alasan kegagalan, dan kembali ke langkah 2. Pengajuan belum berhasil tersimpan.
- 6a. Mahasiswa memilih mengunduh bukti: Pada langkah 6, jika [mahasiswa memilih mengunduh bukti], sistem menjalankan SIA-UC03 Unduh bukti pengajuan KRS, lalu melanjutkan ke langkah 7.

## 2. SIA-UC02: Validasi KRS
| Bagian | Isi |
| :--- | :--- |
| ID dan nama | SIA-UC02 — Validasi KRS |
| Sumber kebutuhan | SIA-R04 |
| Tujuan | Memastikan mata kuliah yang diajukan lengkap, memenuhi prasyarat, dan tidak bentrok jadwal |
| Aktor utama | - |
| Pemicu | Dipanggil secara otomatis pada langkah validasi pengajuan KRS |
| Prasyarat | Daftar mata kuliah yang dipilih mahasiswa telah diterima sistem |
| Pascakondisi berhasil | Hasil validasi berstatus valid dan pengajuan siap disimpan |
| Pascakondisi gagal | Hasil validasi berstatus tidak valid disertai keterangan kesalahan |

### Alur Utama
1. Sistem memeriksa kelengkapan isian pengajuan KRS.
2. Sistem memeriksa pemenuhan prasyarat setiap mata kuliah yang dipilih.
3. Sistem memeriksa apakah terdapat benturan jadwal antar mata kuliah yang dipilih.
4. Jika seluruh pemeriksaan lolos, sistem mengembalikan hasil Valid.

### Alur Alternatif / Pengecualian
- 1a–3a. Pemeriksaan gagal: Jika salah satu atau lebih pemeriksaan tidak lolos (tidak lengkap, prasyarat kurang, atau jadwal bentrok), sistem mencatat jenis kesalahan dan mengembalikan hasil Tidak Valid ke SIA-UC01.

## 3. SIA-UC03: Unduh bukti pengajuan KRS
| Bagian | Isi |
| :--- | :--- |
| ID dan nama | SIA-UC03 — Unduh bukti pengajuan KRS |
| Sumber kebutuhan | SIA-R05 |
| Tujuan | Mengunduh dokumen bukti pengajuan KRS yang telah tersimpan |
| Aktor utama | Mahasiswa |
| Pemicu | Mahasiswa memilih opsi unduh bukti pada halaman konfirmasi |
| Prasyarat | Pengajuan KRS telah berhasil tersimpan |
| Pascakondisi berhasil | File bukti pengajuan KRS berhasil diunduh oleh mahasiswa |
| Pascakondisi gagal | File bukti gagal diunduh, namun pengajuan KRS tetap tersimpan |

### Alur Utama
1. Mahasiswa memilih tombol/opsi unduh bukti pada halaman konfirmasi.
2. Sistem menyiapkan berkas bukti pengajuan KRS beserta status Menunggu persetujuan dosen wali.
3. Sistem mengirimkan berkas ke perangkat mahasiswa untuk diunduh.

## 4. SIA-UC04: Proses keputusan KRS
| Bagian | Isi |
| :--- | :--- |
| ID dan nama | SIA-UC04 — Proses keputusan KRS |
| Sumber kebutuhan | SIA-R06 |
| Tujuan | Menetapkan status persetujuan atau penolakan KRS beserta catatan keputusan |
| Aktor utama | Dosen wali |
| Pemicu | Dosen wali membuka daftar pengajuan KRS yang menunggu persetujuan |
| Prasyarat | Dosen wali telah terautentikasi; terdapat pengajuan KRS berstatus Menunggu persetujuan dosen wali |
| Pascakondisi berhasil | Status KRS berubah menjadi Disetujui atau Ditolak beserta catatan keputusan |
| Pascakondisi gagal | Status KRS tetap Menunggu persetujuan dosen wali |

### Alur Utama
1. Dosen wali memilih salah satu pengajuan KRS mahasiswa.
2. Sistem menampilkan rincian mata kuliah yang diajukan.
3. Dosen wali memilih Setujui dan memasukkan catatan keputusan.
4. Sistem menyimpan perubahan status menjadi Disetujui beserta catatan keputusan.

### Alur Alternatif / Pengecualian
- 3a. Penolakan KRS: Jika dosen wali memilih Tolak dan memasukkan catatan alasan penolakan, sistem menyimpan perubahan status menjadi Ditolak beserta catatan keputusan.

## Uji Konsistensi
| Situasi | Konsistensi Diagram & Deskripsi |
| :--- | :--- |
| a. Validasi berhasil & mahasiswa tidak mengunduh bukti | Konsisten. SIA-UC01 tetap selesai dan tersimpan tanpa memicu SIA-UC03. |
| b. Validasi gagal | Konsisten. SIA-UC02 mengembalikan hasil gagal sehingga alur alternatif 4a berjalan dan pengajuan tidak disimpan. |
| c. Validasi berhasil & mahasiswa memilih mengunduh bukti | Konsisten. SIA-UC01 mencapai extension point langkah 6 dan menjalankan SIA-UC03 sesuai kondisi [mahasiswa memilih mengunduh bukti]. |
