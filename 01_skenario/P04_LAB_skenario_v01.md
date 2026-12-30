# Skenario, Katalog Use Case, dan Deskripsi Pertemuan 4: LAB

## 1. Aktor Umum dan Aktor Khusus
| Aktor | Kedudukan | Tujuan terhadap Sistem |
| :--- | :--- | :--- |
| Peminjam | Umum (general), baru pada Pertemuan 4 | Peran umum bagi peminjam peralatan. Mewariskan fungsinya kepada Mahasiswa dan Dosen. |
| Mahasiswa | Khusus dari Peminjam, tetap dari Pertemuan 3 | Melihat ketersediaan dan mengajukan peminjaman (diwarisi dari Peminjam), ditambah mencetak bukti pengajuan sebagai asosiasi khususnya sendiri. |
| Dosen | Khusus dari Peminjam, baru pada Pertemuan 4 | Melihat ketersediaan dan mengajukan peminjaman (diwarisi dari Peminjam). |
| Petugas Laboratorium | Tetap dari Pertemuan 3 | Mengelola data peralatan, memproses keputusan peminjaman, dan mencatat pengembalian peralatan. |
| Kepala Laboratorium | Tetap dari Pertemuan 3 | Melihat laporan peminjaman. |

## 2. Katalog Use Case Gabungan
| ID | Nama Use Case | Peran dalam Model | Sumber Kebutuhan |
| :--- | :--- | :--- | :--- |
| LAB-UC01 | Lihat Ketersediaan Peralatan | Tetap dari P03; fungsi aktor umum Peminjam | LAB-R01, LAB-R07 |
| LAB-UC02 | Kelola Data Peralatan | Tetap dari P03; use case UMUM bagi LAB-UC08, LAB-UC09, LAB-UC10 | LAB-R02, LAB-R08 |
| LAB-UC03 | Ajukan Peminjaman | Tetap dari P03; fungsi aktor umum Peminjam; menyertakan LAB-UC04; direalisasikan LAB-CO01 | LAB-R03, LAB-R07 |
| LAB-UC04 | Periksa Ketersediaan | Tetap dari P03; perilaku yang disertakan LAB-UC03 | LAB-R03 |
| LAB-UC05 | Cetak Bukti Pengajuan | Tetap dari P03; tambahan bersyarat pada LAB-UC03 melalui `<<extend>>` | LAB-R04 |
| LAB-UC06 | Proses Keputusan Peminjaman | Tetap dari P03; fungsi utama petugas | LAB-R05 |
| LAB-UC07 | Lihat Laporan Peminjaman | Tetap dari P03; fungsi utama kepala laboratorium | LAB-R06 |
| LAB-UC08 | Tambah Data Peralatan | Baru pada P04; use case KHUSUS dari LAB-UC02 | LAB-R08 |
| LAB-UC09 | Ubah Data Peralatan | Baru pada P04; use case KHUSUS dari LAB-UC02 | LAB-R08 |
| LAB-UC10 | Hapus Data Peralatan | Baru pada P04; use case KHUSUS dari LAB-UC02 | LAB-R08 |
| LAB-UC11 | Catat Pengembalian Peralatan | Baru pada P04; fungsi utama petugas; direalisasikan LAB-CO02 | LAB-R09 |
| LAB-UC12 | Periksa Kondisi Peralatan | Baru pada P04; perilaku yang disertakan LAB-UC11 | LAB-R10 |

## 3. Keputusan Generalization Aktor
- **Mahasiswa** dan **Dosen** adalah bentuk khusus dari **Peminjam**.
- **Alasan:** Keduanya berbagi fungsi yang sama, yaitu melihat ketersediaan peralatan dan mengajukan peminjaman.
- Asosiasi ke `LAB-UC01` dan `LAB-UC03` digambar satu kali dari `Peminjam` (tidak digambar ulang dari Mahasiswa/Dosen).
- Asosiasi `Mahasiswa` ke `LAB-UC05` (`Cetak Bukti Pengajuan`) tetap digambar langsung dari `Mahasiswa` karena merupakan fungsi khusus mahasiswa.

## 4. Keputusan Generalization Use Case
- `LAB-UC08`, `LAB-UC09`, dan `LAB-UC10` adalah bentuk khusus dari `LAB-UC02` (`Kelola Data Peralatan`).
- Perilaku pembeda:
  - **Tambah Data Peralatan (`LAB-UC08`):** Menghasilkan data peralatan baru.
  - **Ubah Data Peralatan (`LAB-UC09`):** Menghasilkan data peralatan yang berubah.
  - **Hapus Data Peralatan (`LAB-UC10`):** Menghasilkan data peralatan yang terhapus dengan syarat tidak sedang dipinjam dan tidak memiliki pengajuan aktif.

## 5. Keputusan Collaboration dan Realization
| ID | Nama Collaboration | Use Case yang Direalisasikan |
| :--- | :--- | :--- |
| LAB-CO01 | Ajukan Peminjaman | LAB-UC03: Ajukan Peminjaman |
| LAB-CO02 | Catat Pengembalian Peralatan | LAB-UC11: Catat Pengembalian Peralatan |

Alasan: Kedua use case tersebut adalah use case utama pada potongan model ini, sehingga realisasinya ditunjukkan secara eksplisit.

## 6. Use Case Description: LAB-UC11 Catat Pengembalian Peralatan
| Elemen | Keterangan |
| :--- | :--- |
| ID dan nama | LAB-UC11: Catat Pengembalian Peralatan |
| Sumber kebutuhan | LAB-R09 dan LAB-R10 |
| Tujuan | Pengembalian tercatat dan status peminjaman serta kondisi peralatan terbarui |
| Aktor utama | Petugas Laboratorium |
| Pemicu | Petugas memilih fungsi pencatatan pengembalian dan menentukan peminjaman yang akan dikembalikan |
| Prasyarat | Petugas telah terautentikasi; peminjaman terpilih berstatus Dipinjam |
| Pascakondisi berhasil | Pengembalian tercatat dengan tanggal kembali dan kondisi peralatan; status peminjaman menjadi Selesai |
| Pascakondisi gagal | Tidak ada pengembalian baru yang tercatat; status peminjaman tidak berubah |
| Include | LAB-UC12: Periksa Kondisi Peralatan |
| Collaboration | LAB-CO02: Catat Pengembalian Peralatan |

**Alur Utama:**
1. Petugas memilih peminjaman yang akan dikembalikan; sistem menampilkan data peminjaman terpilih dan statusnya.
2. Petugas mengonfirmasi alat yang kembali dan jumlahnya; sistem menampung konfirmasi petugas.
3. Sistem memeriksa status peminjaman harus Dipinjam.
4. Sistem menjalankan `LAB-UC12`: memeriksa dan mencatat kondisi peralatan.
5. Petugas menyimpan pencatatan pengembalian; sistem menyimpan tanggal kembali dan kondisi, serta mengubah status peminjaman menjadi Selesai.
6. Petugas melihat konfirmasi; sistem menampilkan ringkasan pengembalian.

**Alur Alternatif / Pengecualian:**
- **A1: Status bukan Dipinjam (langkah 3):** Sistem menolak pencatatan dan menampilkan status peminjaman saat ini. Pascakondisi gagal berlaku; tidak ada data yang disimpan.
- **A2: Kondisi Rusak Ringan atau Rusak Berat (langkah 4):** Sistem tetap menyimpan pencatatan, menandai kondisi tersebut pada data peralatan, dan pengembalian tetap tercatat. Kerusakan tidak otomatis menimbulkan denda pada model ini.
- **A3: Jumlah alat yang kembali tidak sesuai (langkah 2):** Sistem meminta petugas memeriksa kembali isian sebelum penyimpanan; pencatatan tidak disimpan sampai jumlah sesuai atau dikoreksi.
