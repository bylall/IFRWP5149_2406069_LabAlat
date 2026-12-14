# LAPORAN PRAKTIKUM PERTEMUAN 8

## Class Diagram Desain: Dari Kebutuhan dan Skenario ke Model Desain

## 1. Tujuan

Tujuan dari praktikum ini adalah:

1. Menentukan *class*, atribut, *method*, dan *visibility* dari kebutuhan dan tabel skenario (Pertemuan 3–5) serta *sequence diagram* Pertemuan 7, dengan atribut ditulis *private* (`-`) dan *method* ditulis *public* (`+`).
2. Menentukan relasi *association* dan *composition* beserta multiplisitasnya, dilengkapi alasan tertulis untuk setiap keputusan relasi dan multiplisitas.
3. Membedakan *association*, *aggregation*, dan *composition* menggunakan uji ketergantungan daur hidup, serta menjelaskan alasan tidak adanya contoh *aggregation* pada studi kasus LAB.
4. Menjelaskan alasan tidak adanya *generalization class* pada kasus LAB, serta mengapa *generalization* aktor dan *generalization use case* Pertemuan 4 tidak disalin menjadi *generalization class*.
5. Mengelompokkan *class* ke dalam *package* dan menuliskan satu baris *responsibility* untuk setiap *class*.
6. Merevisi *class diagram* LAB berdasarkan *checklist* evaluasi dan *review*, lalu mencatat perubahan tersebut pada *logbook*.

## 2. Dasar Teori

### 2.1 Class Diagram Desain

*Class diagram* desain merupakan diagram struktur statis dalam UML (OMG UML 2.5.1) yang melengkapi *class* domain dari kebutuhan dan tabel skenario dengan unsur-unsur desain, meliputi *visibility* pada setiap atribut dan *method*, jenis relasi yang lengkap (*association*, *aggregation*, *composition*, *generalization*), multiplisitas pada setiap ujung relasi, *package* sebagai pengelompokan *class*, serta catatan *responsibility* untuk masing-masing *class*.

Berbeda dengan *sequence diagram* yang memodelkan interaksi untuk satu *use case*, *class diagram* desain digambar untuk keseluruhan sistem karena satu *class* digunakan secara bersama-sama oleh banyak *use case*.

### 2.2 Unsur-Unsur Class Diagram Desain

Beberapa unsur notasi utama yang digunakan dalam penyusunan *class diagram* desain adalah:

| Unsur | Fungsi |
| :--- | :--- |
| **Class** | Kotak yang terbagi atas tiga kompartemen: nama *class* di bagian atas, atribut di bagian tengah, dan *method* (operasi) di bagian bawah. |
| **Visibility (`+`, `-`, `#`, `~`)** | Penanda tingkat akses anggota *class*: `+` berarti *public* (dapat diakses dari luar *class*), `-` berarti *private* (hanya diakses di dalam *class*), `#` berarti *protected*, dan `~` berarti *package*. |
| **Notasi Tipe & Enumeration** | Setiap atribut ditulis dengan format `nama: Tipe` dan *method* ditulis `nama(parameter: Tipe): TipeKembali` (menggunakan tipe gaya Java seperti `String`, `int`, `boolean`, `Date`, `void`). Himpunan nilai tetap dimodelkan menggunakan kotak `<<enumeration>>`. |
| **Association** | Garis penghubung antar-*class* yang hidup mandiri; penghapusan satu objek tidak menghilangkan objek lainnya. |
| **Aggregation** | Relasi keseluruhan dan bagian (*whole-part*) yang bersifat longgar (berlian kosong), di mana objek bagian tetap hidup meskipun keseluruhan dihapus. |
| **Composition** | Relasi keseluruhan dan bagian yang bersifat kuat (berlian terisi penuh), di mana objek bagian tidak bermakna dan tidak dapat berdiri sendiri tanpa objek keseluruhannya. |
| **Generalization** | Garis berpanah segitiga kosong yang menunjukkan pewarisan struktur data dan perilaku dari *superclass* ke *subclass*. |
| **Multiplicity** | Angka atau rentang di ujung garis relasi (`1`, `0..1`, `0..*`, `1..*`, `*`) yang menyatakan jumlah instans objek yang terlibat dalam relasi. |
| **Package** | Bingkai folder untuk mengelompokkan *class* yang saling berkaitan dalam satu domain sistem (misalnya `LabAlat` dan `Akademik`). |

### 2.3 Kaidah Penurunan ke Model Desain

Penyusunan *class diagram* desain diturunkan secara sistematis dari dokumen analisis sebelumnya dengan kaidah berikut:

1. **Ketertelusuran Elemen:** Nama *class*, atribut, dan *method* dirujuk langsung dari tabel kandidat *class* dan *sequence diagram* Pertemuan 7 tanpa mengubah nama yang sudah ditetapkan. Dokumen keluaran hasil baca (seperti Bukti Pengajuan, Laporan Peminjaman, dan KHS) tidak dimodelkan sebagai kotak *class*.
2. **Aturan Visibility & Tipe:** Seluruh atribut diberi tanda *private* (`-`) dan seluruh *method* diberi tanda *public* (`+`). Setiap *method* wajib mencantumkan tipe kembali, sedangkan parameter hanya ditulis apabila skenario menyiratkan adanya masukan (contohnya `inputNilai(nilai: int): void`).
3. **Uji Ketergantungan & Larangan Pewarisan Paksa:** Pemilihan antara *association*, *aggregation*, dan *composition* harus didasarkan pada uji daur hidup objek dalam skenario, bukan kebiasaan. Selain itu, *generalization* aktor maupun *generalization use case* pada Pertemuan 4 tidak boleh disalin menjadi *generalization class*.

## 3. Hasil Praktikum

### 3.1 Studi Kasus Laboratorium (Package `LabAlat`)

Pada studi kasus Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus, *class diagram* desain disusun secara bertahap (Tahap 1 hingga Tahap 3) ke dalam *package* `LabAlat`:

#### A. Pemetaan Class, Atribut, Method, dan Enumeration

| Nama Class / Enum | Atribut / Nilai Tetap | Method & Aturan | Tanggung Jawab (Responsibility) |
| :--- | :--- | :--- | :--- |
| **`Peralatan`** | `- ketersediaan: boolean`<br>`- kondisi: KondisiPeralatan`<br>`- keadaan: boolean` | `+ tambah(): void`<br>`+ ubah(): void`<br>`+ hapus(): void`<br>`+ periksaKetersediaan(): boolean`<br>`+ periksaKondisi(): KondisiPeralatan` | Menyimpan data peralatan dan ketersediaannya serta memeriksa ketersediaan dan kondisi. |
| **`Peminjaman`** | `- nomorPengajuan: String`<br>`- status: StatusPeminjaman` | `+ ajukan(): void`<br>`+ prosesKeputusan(): void`<br>*Aturan: pengembalian hanya bila status Dipinjam; berakhir Selesai* | Menyimpan pengajuan peminjaman dan statusnya serta memproses keputusan peminjaman. |
| **`Pengembalian`** | `- tanggalKembali: Date`<br>`- kondisiSaatKembali: KondisiPeralatan` | `+ catatPengembalian(): void` | Mencatat kejadian pengembalian beserta tanggal kembali dan kondisi peralatan. |
| **`<<enumeration>> StatusPeminjaman`** | `Menunggu Keputusan`, `Ditolak`, `Dipinjam`, `Selesai` | — | Mendefinisikan empat nilai status tetap pada proses peminjaman. |
| **`<<enumeration>> KondisiPeralatan`** | `Baik`, `Rusak Ringan`, `Rusak Berat` | — | Mendefinisikan tiga nilai kondisi tetap peralatan laboratorium. |

#### B. Keputusan Relasi dan Multiplisitas (LAB)

| Pasangan Class | Jenis Relasi & Label | Multiplisitas | Alasan Keputusan |
| :--- | :--- | :--- | :--- |
| **`Peminjaman` ke `Peralatan`** | **Association**<br>*(merujuk peralatan yang dipinjam)* | `1` di ujung `Peralatan`<br>`0..*` di ujung `Peminjaman` | Peralatan hidup mandiri dan tetap dikelola tanpa adanya pengajuan peminjaman. Satu pengajuan meminjam tepat satu peralatan, sedangkan satu peralatan dapat dipinjam berkali-kali (`0..*`) sepanjang waktu. |
| **`Peminjaman` ke `Pengembalian`** | **Composition**<br>*(mencatat pengembalian dari)* | `1` di ujung `Peminjaman`<br>`0..1` di ujung `Pengembalian` | Pengembalian tidak bermakna tanpa peminjaman yang dikembalikannya (ketergantungan daur hidup). Satu peminjaman memiliki paling banyak satu kejadian pengembalian (`0..1`) bila berstatus *Dipinjam*. |
| **Aggregation & Generalization** | Tidak digunakan | — | Tidak ada relasi keseluruhan-bagian yang longgar maupun hierarki pewarisan *class* khusus-umum pada domain LAB. |

### 3.2 Tugas Sistem Informasi Akademik (Package `Akademik`)

#### A. Deskripsi Rancangan
*Class diagram* desain SIA diturunkan dari skenario `SIA-UC08` (Input Nilai Mata Kuliah), `SIA-UC09` (Lihat KHS), serta `SIA-UC10` hingga `SIA-UC13` (Kelola Data Mahasiswa). Seluruh elemen ditempatkan dalam *package* `Akademik`, dengan catatan desain bahwa **KHS** tidak digambar sebagai kotak *class* (karena merupakan dokumen keluaran hasil baca) dan **Kalender Akademik** tetap ditandai sebagai keputusan terbuka.

#### B. Pemetaan Class, Relasi, dan Multiplisitas (SIA)

| Elemen Desain | Rincian Komponen & Notasi | Keterangan / Alasan |
| :--- | :--- | :--- |
| **Class `Mahasiswa`** | **Atribut:** `-` atribut data mahasiswa (sesuai dokumen skenario)<br>**Method:** `+ tambah(): void`, `+ ubah(): void`, `+ hapus(): void` | Bertanggung jawab mengelola data identitas dan riwayat akademik mahasiswa. |
| **Class `Nilai Mata Kuliah`** | **Atribut:** `- nilai: int`, `- statusPublikasi: StatusPublikasi`<br>**Method:** `+ inputNilai(nilai: int): void`, `+ publikasikan(): void` | Bertanggung jawab menyimpan nilai mata kuliah mahasiswa dan mengatur status publikasinya. |
| **`<<enumeration>> StatusPublikasi`** | Nilai tetap: `Belum Terpublikasi`, `Terpublikasi` | Diambil dari *state machine* Pertemuan 10 untuk membatasi nilai status publikasi. |
| **Relasi `Nilai Mata Kuliah` ke `Mahasiswa`** | **Association** *(nilai milik mahasiswa)*<br>**Multiplisitas:** `1` di ujung `Mahasiswa`, `0..*` di ujung `Nilai Mata Kuliah` | Satu data nilai dimiliki oleh tepat satu mahasiswa (`1`), sedangkan satu mahasiswa dapat memiliki banyak nilai dari berbagai mata kuliah yang diambilnya (`0..*`). |

### 3.3 Ringkasan Checklist Evaluasi dan Logbook Perbaikan

Berdasarkan pemeriksaan mandiri menggunakan *checklist* penilaian Pertemuan 8:
* Seluruh nama *class*, atribut, dan *method* telah selaras dengan tabel kandidat *class* dan label pesan pada *sequence diagram* Pertemuan 7.
* Seluruh atribut telah menggunakan *visibility* *private* (`-`) dan seluruh *method* menggunakan *visibility* *public* (`+`) lengkap dengan tipe data.
* Penambahan atribut `- nomorPengajuan: String` pada *class* `Peminjaman` telah diverifikasi jejak dokumennya dari Tabel 5.1 langkah 6.
* Dokumen keluaran seperti Bukti Pengajuan, Laporan Peminjaman, dan KHS tidak dimodelkan sebagai kotak *class*.
* Berkas diagram telah disimpan sesuai struktur folder `04_model_analisis/P08/` dalam format `.drawio` beserta hasil ekspor `.png`, serta catatan revisi telah didokumentasikan pada *logbook*.

## 4. Analisis

Penerapan *visibility* (`-` untuk atribut dan `+` untuk *method*) pada tahap *class diagram* desain menegakkan prinsip enkapsulasi dalam pemrograman berorientasi objek. Data internal objek seperti `status` pada `Peminjaman` atau `statusPublikasi` pada `Nilai Mata Kuliah` tidak dapat diubah secara sembarangan dari luar, melainkan hanya melalui *method* publik yang sah seperti `prosesKeputusan()` dan `publikasikan()`. Selain itu, penggunaan `<<enumeration>>` mencegah terjadinya kesalahan input nilai status atau kondisi karena pilihannya sudah dikunci pada nilai tetap sesuai dokumen spesifikasi.

Pemilihan jenis relasi pada studi kasus LAB menunjukkan pentingnya uji ketergantungan daur hidup (*lifecycle dependency*). Relasi antara `Peminjaman` dan `Peralatan` dimodelkan sebagai *association* biasa karena objek `Peralatan` tetap eksis dan memiliki fungsi pengelolaan inventaris meskipun seluruh data peminjaman dihapus. Sebaliknya, relasi `Peminjaman` ke `Pengembalian` dimodelkan sebagai *composition* karena catatan pengembalian tidak memiliki arti bisnis apabila transaksi peminjaman induknya tidak ada.

Pada kasus SIA, keputusan untuk tidak memodelkan KHS sebagai *class* menjaga model desain tetap bersih dari redundansi data. KHS hanyalah tampilan laporan gabungan dari atribut `Mahasiswa` dan `Nilai Mata Kuliah` yang berstatus `Terpublikasi`, sehingga cukup ditangani sebagai keluaran proses baca tanpa memerlukan entitas penyimpanan tersendiri.

## 5. Kesimpulan

Berdasarkan praktikum yang telah dilaksanakan, dapat disimpulkan bahwa *class diagram* desain menjembatani dokumen spesifikasi kebutuhan, tabel skenario, dan *sequence diagram* ke dalam struktur statis sistem yang siap diimplementasikan. Ketepatan dalam menentukan *visibility*, tipe data dan *enumeration*, jenis relasi berdasarkan uji daur hidup (*association* dan *composition*), multiplisitas beralasan, serta pengelompokan *package* (`LabAlat` dan `Akademik`) menjamin konsistensi dan ketertelusuran model desain terhadap seluruh artefak analisis sebelumnya