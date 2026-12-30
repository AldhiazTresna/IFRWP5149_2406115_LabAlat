# Skenario, Aktor, dan Katalog Use Case SIA (Pertemuan 3)

## Daftar Aktor
| Aktor | Tujuan terhadap Sistem |
| :--- | :--- |

## Katalog Use Case
| ID | Nama Use Case | Aktor Terkait | Sumber Kebutuhan | Peran dalam Model |
| :--- | :--- | :--- | :--- | :--- |
| SIA-UC01 | Ajukan KRS | Mahasiswa | SIA-R03 | Fungsi utama mahasiswa |
| SIA-UC02 | Validasi KRS | - | SIA-R04 | Perilaku yang disertakan oleh UC01 (`<<include>>`) |
 |
| SIA-UC04 | Proses keputusan KRS | Dosen wali | SIA-R06 | Fungsi utama dosen wali |

## Keputusan Relasi
1. SIA-UC01 `<<include>>` SIA-UC02
   - Tujuan: Menyertakan pemeriksaan kelengkapan, prasyarat mata kuliah, dan benturan jadwal.
   - Alasan: Validasi KRS selalu dijalankan pada setiap pengajuan KRS sebelum data dapat disimpan.
2. SIA-UC03 `<<extend>>` SIA-UC01
   - Use case dasar: SIA-UC01 (Ajukan KRS)
   - Extension point: Konfirmasi penyimpanan tersedia
.
