Tugas: Sistem Informasi Akademik, Class Diagram SIA
a. Tujuan dan cakupan
Tugas ini melanjutkan kasus SIA yang sama sejak Pertemuan 4, tetapi
produknya berbeda dari tugas Pertemuan 5 yang menulis skenario, tugas
Pertemuan 6 yang menggambar activity, tugas Pertemuan 7 yang menggambar
sequence, dan tugas Pertemuan 10 yang menggambar state machine: pada
pertemuan ini mahasiswa menggambar class diagram desain dari tabel skenario
SIA miliknya sendiri. Tujuan tugas adalah menyusun satu class diagram desain
Sistem Informasi Akademik dengan package Akademik, dari tabel skenario SIA
Pertemuan 5.


# Tabel 9.5 Cakupan Tugas SIA Pertemuan 9

| Unsur Wajib | Ketentuan |
|---|---|
| **Skenario dan class sumber** | Mahasiswa dan Nilai Mata Kuliah, dari skenario SIA-UC08 Input Nilai Mata Kuliah, SIA-UC09 Lihat KHS, dan SIA-UC10 sampai SIA-UC13 Kelola Data Mahasiswa yang ditulis mahasiswa sendiri pada Tugas Pertemuan 5. |
| **Class wajib** | Mahasiswa dan Nilai Mata Kuliah, masing-masing satu kotak class, ditambah package Akademik. |
| **Atribut dan method wajib** | Mahasiswa: atribut data mahasiswa (rincian tidak disebut dokumen Pertemuan 4) dan method tambah(), ubah(), hapus(). Nilai Mata Kuliah: atribut nilai dan statusPublikasi (Belum Terpublikasi, Terpublikasi, dari state machine Pertemuan 10) dan method inputNilai() dan publikasikan(). |
| **Relasi wajib** | Association Nilai Mata Kuliah ke Mahasiswa dengan label nilai milik mahasiswa dan multipisitas 1 di ujung Mahasiswa dan 0..* di ujung Nilai Mata Kuliah, beserta arah navigasi. |
| **Responsibility wajib** | Satu baris responsibility tertulis untuk Mahasiswa dan satu baris untuk Nilai Mata Kuliah. |
| **Larangan** | KHS tidak digambar sebagai kotak class, karena KHS adalah dokumen keluaran hasil baca atas data Mahasiswa dan Nilai Mata Kuliah. Kalender Akademik tetap ditandai sebagai keputusan terbuka seperti pada Pertemuan 7. |
