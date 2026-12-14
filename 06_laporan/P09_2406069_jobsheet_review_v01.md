# LAPORAN PRAKTIKUM PERTEMUAN 9

## Component Diagram: Dari Class dan Package ke Komponen Perangkat Lunak

## 1. Tujuan

Tujuan dari praktikum ini adalah:

1. Menentukan komponen perangkat lunak studi kasus LAB dari *package* dan *class diagram* Pertemuan 8 serta objek antarmuka *sequence diagram* Pertemuan 7, tanpa mengarang fungsi baru (Indikator 9.1).
2. Menulis setiap komponen dengan *stereotype* `<<component>>`, nama komponen, ikon komponen, dan isi *class* atau sumber dokumennya (Indikator 9.1).
3. Menentukan *provided interface* dan *required interface* setiap komponen, dengan operasi *interface* sama persis dengan nama *method class* Pertemuan 8 (Indikator 9.1).
4. Menghubungkan *required interface* ke *provided interface* dengan *assembly connector* dan menggambar *port* pada batas komponen untuk *interface* yang dilaluinya (Indikator 9.2).
5. Menentukan dependensi antar-komponen dengan arah panah dari komponen pemakai ke komponen penyedia, beserta alasan tertulis untuk setiap dependensi (Indikator 9.2).
6. Menggambar *component diagram* SIA dari *package* `Akademik` dan objek antarmuka `:Sistem Hasil Studi`, dengan pengelompokan komponen dan *interface* beralasan tertulis, lalu merevisi diagram LAB sendiri berdasarkan *checklist* Bagian C.4 dan mencatat perubahan pada *logbook* (Indikator 9.1 dan 9.2).

## 2. Dasar Teori

### 2.1 Component Diagram

*Component diagram* merupakan diagram struktur dalam UML (OMG UML 2.5.1) yang menunjukkan bagian-bagian perangkat lunak sebagai komponen modular, layanan yang disediakan dan dibutuhkan setiap komponen melalui *interface*, serta ketergantungan (*dependency*) antar-komponen. Diagram ini menjawab pertanyaan mengenai bagian perangkat lunak apa saja yang membangun sistem, layanan apa yang disediakan dan dibutuhkan oleh setiap bagian, serta bagian mana yang bergantung pada bagian lainnya.

Berbeda dengan *class diagram* desain Pertemuan 8 yang menampilkan rincian *class*, atribut, *method*, dan relasinya, *component diagram* mengelompokkan *class* yang memiliki satu kesatuan tanggung jawab ke dalam bagian perangkat lunak dan memodelkan antarmuka interaksi antar-bagian tersebut. *Component diagram* digambar untuk keseluruhan sistem, bukan untuk satu *use case*, karena komponen dipakai bersama oleh banyak *use case*.

### 2.2 Unsur-Unsur Component Diagram

Berdasarkan lembar notasi OMG UML 2.5.1, unsur-unsur utama yang digunakan dalam *component diagram* adalah sebagai berikut:

| Unsur | Notasi & Fungsi | Penggunaan pada Diagram |
| :--- | :--- | :--- |
| **Component** | Kotak berisi *stereotype* `<<component>>`, nama komponen, ikon komponen kecil di kanan atas, serta keterangan sumber atau isi *class*. Merepresentasikan bagian perangkat lunak yang modular dan dapat diganti. | Digunakan (3 komponen pada LAB dan 3 komponen pada SIA). |
| **Provided Interface** | Simbol bola (lingkaran kecil) yang disediakan oleh komponen penyedia, disertai nama *interface* dan daftar operasinya yang tertelusur langsung ke *method class* Pertemuan 8. | Digunakan (`Layanan Peminjaman`, `Layanan Peralatan` pada LAB; `Layanan Nilai`, `Layanan Mahasiswa` pada SIA). |
| **Required Interface** | Simbol soket (setengah lingkaran) yang dibutuhkan oleh komponen pemakai. Soket hanya terpenuhi apabila terhubung ke *provided interface* dengan nama yang cocok. | Digunakan pada sisi komponen pemakai layanan. |
| **Port** | Kotak kecil yang menempel pada batas komponen sebagai titik interaksi komponen dengan lingkungannya untuk satu *interface*. | Digunakan pada batas komponen penyedia utama (`Pengelola Peminjaman` pada LAB dan `Pengelola Nilai` pada SIA). |
| **Assembly Connector** | Garis penghubung soket *required interface* ke bola *provided interface* yang menandakan kebutuhan satu komponen dipenuhi oleh penyedia komponen lain. | Digunakan untuk menghubungkan setiap pasangan soket dan bola. |
| **Dependency** | Panah putus-putus berlabel `<<dependency>>` dari komponen pemakai ke komponen penyedia yang menunjukkan arah ketergantungan layanan. | Digunakan dari komponen pemakai menuju komponen penyedia. |
| **Delegation Connector** | Garis dari *port* pada batas komponen ke bagian internal yang menjalankan *interface*. | Diajarkan notasinya, namun **tidak digambar** pada diagram final karena bagian internal tidak digambar terpisah. |
| **Artifact & Manifestation** | Kotak berlipat `<<artifact>>` (berkas implementasi) dan panah putus-putus `<<manifest>>`. | Diajarkan notasinya, namun **tidak digambar** pada Pertemuan 9 karena merupakan materi *deployment diagram*. |

### 2.3 Kaidah Penurunan Komponen dari Dokumen

Penyusunan *component diagram* diturunkan secara sistematis dari artefak Pertemuan 7 dan Pertemuan 8 dengan kaidah berikut:

1. **Pengelompokan Tanggung Jawab:** *Class* dari *package* Pertemuan 8 yang tanggung jawab dan siklus hidupnya merupakan satu kesatuan dikelompokkan ke dalam satu komponen pengelola, sedangkan objek antarmuka pada *sequence diagram* Pertemuan 7 dimodelkan menjadi komponen antarmuka tersendiri.
2. **Ketertelusuran Operasi Interface:** Operasi pada *provided interface* wajib sama persis dengan nama *method class* Pertemuan 8 beserta parameternya. Tidak diperbolehkan mengarang fungsi atau operasi baru.
3. **Konsistensi Pasangan Interface & Arah Dependensi:** *Required interface* (soket) dan *provided interface* (bola) yang berpasangan memakai nama *interface* yang sama persis dan dihubungkan dengan *assembly connector*. Panah `<<dependency>>` digambar terpisah dari komponen pemakai ke komponen penyedia.
4. **Pengecualian Dokumen Keluaran:** Dokumen hasil baca atau hasil cetak (seperti Bukti Pengajuan, Laporan Peminjaman, dan KHS) bukan merupakan bagian perangkat lunak penyedia *interface*, sehingga tidak digambar sebagai komponen.

## 3. Hasil Praktikum

### 3.1 Studi Kasus Laboratorium (Package `LabAlat`)

Pada studi kasus Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus, *component diagram* disusun secara bertahap (Tahap 1 hingga Tahap 3) dari *package* `LabAlat` (Pertemuan 8) dan objek antarmuka `:Sistem Peminjaman` (Pertemuan 7):

#### A. Pemetaan Komponen LAB

| Nama Komponen | Sumber Dokumen | Isi dan Interface | Alasan Keputusan Desain |
| :--- | :--- | :--- | :--- |
| **`Antarmuka Peminjaman`** | Objek antarmuka `:Sistem Peminjaman` (*sequence diagram* Pertemuan 7) | • **Isi:** Tidak memuat *class* domain<br>• **Required:** `Layanan Peminjaman` | Antarmuka merupakan titik masuk pengguna ke dalam sistem pada *sequence diagram*, sehingga dipisahkan sebagai komponen *boundary* yang hanya membutuhkan layanan tanpa menyediakannya. |
| **`Pengelola Peminjaman`** | *Class* `Peminjaman` dan `Pengembalian`, *package* `LabAlat` (Pertemuan 8) | • **Isi Class:** `Peminjaman`, `Pengembalian` (`LabAlat`)<br>• **Provided:** `Layanan Peminjaman`<br>• **Required:** `Layanan Peralatan` | `Pengembalian` adalah kejadian atas satu peminjaman dan terikat relasi *composition* pada `Peminjaman`, sehingga keduanya menjadi satu kesatuan tanggung jawab pengelolaan transaksi peminjaman. |
| **`Pengelola Peralatan`** | *Class* `Peralatan`, *package* `LabAlat` (Pertemuan 8) | • **Isi Class:** `Peralatan` (`LabAlat`)<br>• **Provided:** `Layanan Peralatan` | `Peralatan` eksis secara mandiri di luar transaksi peminjaman dan dikelola tersendiri, sehingga menjadi komponen penyedia independen yang tidak bergantung pada komponen peminjaman. |

#### B. Spesifikasi Interface, Konektor, dan Dependensi (LAB)

| Unsur Interaksi | Rincian & Operasi | Keterangan / Alasan |
| :--- | :--- | :--- |
| **`Layanan Peminjaman`** | **Operasi:** `ajukan()`, `prosesKeputusan()`, `catatPengembalian()`<br>**Penyedia (Bola):** `Pengelola Peminjaman` (melalui *port* pada batas kiri)<br>**Pemakai (Soket):** `Antarmuka Peminjaman` | Membungkus seluruh operasi transaksi peminjaman dan pengembalian yang dipanggil oleh antarmuka sistem sesuai *method* pada Pertemuan 8. |
| **`Layanan Peralatan`** | **Operasi:** `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()`<br>**Penyedia (Bola):** `Pengelola Peralatan`<br>**Pemakai (Soket):** `Pengelola Peminjaman` | Menyediakan operasi pengelolaan dan pengecekan status inventaris peralatan yang dibutuhkan saat memproses peminjaman maupun pengembalian. |
| **Dependency (`<<dependency>>`)** | 1. `Antarmuka Peminjaman` $\dashrightarrow$ `Pengelola Peminjaman`<br>2. `Pengelola Peminjaman` $\dashrightarrow$ `Pengelola Peralatan` | Arah panah menunjukkan ketergantungan pemakai terhadap penyedia layanan (`Antarmuka` bergantung pada `Pengelola Peminjaman`, dan `Pengelola Peminjaman` bergantung pada `Pengelola Peralatan`). |

### 3.2 Tugas Sistem Informasi Akademik (Package `Akademik`)

#### A. Deskripsi Rancangan
*Component diagram* Sistem Informasi Akademik (SIA) diturunkan dari *package* `Akademik` beserta *class* `Mahasiswa` dan `Nilai Mata Kuliah` (Pertemuan 8) serta objek antarmuka `:Sistem Hasil Studi` (*sequence diagram* Pertemuan 7). Sesuai kaidah pemodelan, **KHS** tidak digambar sebagai komponen karena merupakan dokumen keluaran hasil baca, dan **Kalender Akademik** tetap dipertahankan sebagai keputusan terbuka.

#### B. Pemetaan Komponen SIA

| Nama Komponen | Sumber Dokumen | Isi dan Interface | Alasan Keputusan Desain |
| :--- | :--- | :--- | :--- |
| **`Antarmuka Hasil Studi`** | Objek antarmuka `:Sistem Hasil Studi` (*sequence diagram* Pertemuan 7) | • **Isi:** Tidak memuat *class* domain<br>• **Required:** `Layanan Nilai`, `Layanan Mahasiswa` | Objek antarmuka merupakan lapisan interaksi awal pengguna (Dosen/Admin/Mahasiswa) dengan sistem pada *sequence diagram*, sehingga dipisahkan sebagai komponen antarmuka yang hanya mengonsumsi layanan. |
| **`Pengelola Nilai`** | *Class* `Nilai Mata Kuliah`, *package* `Akademik` (Pertemuan 8) | • **Isi Class:** `Nilai Mata Kuliah` (`Akademik`)<br>• **Provided:** `Layanan Nilai`<br>• **Required:** `Layanan Mahasiswa` | Bertanggung jawab khusus atas siklus pengelolaan dan publikasi nilai mata kuliah. Komponen ini menjadi penyedia utama layanan hasil studi sekaligus membutuhkan layanan data mahasiswa untuk memvalidasi kepemilikan nilai. |
| **`Pengelola Mahasiswa`** | *Class* `Mahasiswa`, *package* `Akademik` (Pertemuan 8) | • **Isi Class:** `Mahasiswa` (`Akademik`)<br>• **Provided:** `Layanan Mahasiswa` | Data entitas `Mahasiswa` merupakan data master yang bersifat independen dan dapat dikelola sebelum transaksi nilai terjadi, sehingga dipisahkan menjadi komponen penyedia mandiri. |

#### C. Spesifikasi Interface, Konektor, dan Dependensi (SIA)

| Unsur Interaksi | Rincian & Operasi | Keterangan / Alasan |
| :--- | :--- | :--- |
| **`Layanan Nilai`** | **Operasi:** `inputNilai(nilai: int)`, `publikasikan()`<br>**Penyedia (Bola):** `Pengelola Nilai` (melalui *port* pada batas kiri)<br>**Pemakai (Soket):** `Antarmuka Hasil Studi` | Menyediakan kontrak layanan penginputan dan publikasi nilai mata kuliah yang tertelusur sama persis ke *method* *class* `Nilai Mata Kuliah` Pertemuan 8, termasuk parameternya. |
| **`Layanan Mahasiswa`** | **Operasi:** `tambah()`, `ubah()`, `hapus()`<br>**Penyedia (Bola):** `Pengelola Mahasiswa`<br>**Pemakai (Soket):** `Pengelola Nilai` dan `Antarmuka Hasil Studi` | Menyediakan kontrak layanan pengelolaan data master mahasiswa yang tertelusur sama persis ke *method* *class* `Mahasiswa` Pertemuan 8. |
| **Dependency (`<<dependency>>`)** | 1. `Antarmuka Hasil Studi` $\dashrightarrow$ `Pengelola Nilai`<br>2. `Pengelola Nilai` $\dashrightarrow$ `Pengelola Mahasiswa`<br>3. `Antarmuka Hasil Studi` $\dashrightarrow$ `Pengelola Mahasiswa` | Menunjukkan ketergantungan komponen antarmuka terhadap layanan nilai dan mahasiswa, serta ketergantungan pengelolaan nilai terhadap validitas data mahasiswa. |

### 3.3 Ringkasan Checklist Evaluasi dan Logbook Perbaikan

Berdasarkan pemeriksaan mandiri terhadap diagram LAB dan SIA menggunakan 11 butir *checklist* Bagian C.4:

- **Ketertelusuran Sumber & Notasi:** Seluruh komponen tertelusur langsung ke dokumen Pertemuan 7 dan 8 tanpa penambahan fungsi baru, serta telah dilengkapi *stereotype* `<<component>>`, nama komponen, ikon komponen kanan atas, dan keterangan isi/sumber.
- **Kesesuaian Interface & Operasi:** *Provided interface* (bola) dan *required interface* (soket) menggunakan nama yang sama persis dan dihubungkan dengan *assembly connector*. Seluruh operasi ditulis sama persis dengan *method* Pertemuan 8, termasuk parameter `inputNilai(nilai: int)` pada tugas SIA.
- **Port & Arah Dependensi:** *Port* ditempatkan pada batas kiri komponen penyedia utama (`Pengelola Peminjaman` pada LAB dan `Pengelola Nilai` pada SIA). Seluruh panah putus-putus `<<dependency>>` mengarah dari komponen pemakai ke komponen penyedia.
- **Kepatuhan Larangan & Penyimpanan Berkas:** Dokumen keluaran (Bukti Pengajuan, Laporan Peminjaman, KHS), Kalender Akademik, *artifact*, *manifestation*, dan *delegation connector* tidak digambar pada diagram final. Berkas diagram telah disimpan pada folder `04_model_analisis/P09/LAB/` dan `04_model_analisis/P09/SIA/` dalam format `.drawio` beserta ekspor `.png` menggunakan NIM pribadi, serta catatan revisi telah dicatat pada *logbook*.

## 4. Analisis

Transformasi dari *class diagram* desain (Pertemuan 8) menjadi *component diagram* (Pertemuan 9) memperlihatkan pergeseran fokus pemodelan dari struktur objek internal menuju arsitektur perangkat lunak yang modular. Pemisahan komponen antarmuka (`Antarmuka Peminjaman` dan `Antarmuka Hasil Studi`) dari komponen pengelola logika bisnis menerapkan prinsip pemisahan tanggung jawab (*separation of concerns*). Dengan arsitektur ini, perubahan pada tampilan antarmuka pengguna tidak akan mengganggu struktur internal pengelolaan data pada komponen pengelola.

Pengelompokan *class* `Peminjaman` dan `Pengembalian` ke dalam satu komponen `Pengelola Peminjaman` pada studi kasus LAB didasarkan pada keterikatan daur hidup (*composition*) yang kuat di antara keduanya. Sebaliknya, pemisahan `Pengelola Peralatan` pada LAB serta pemisahan `Pengelola Mahasiswa` dari `Pengelola Nilai` pada SIA menjaga tingkat kohesi yang tinggi (*high cohesion*) dan ketergantungan yang rendah (*low coupling*), karena entitas master seperti `Peralatan` dan `Mahasiswa` dapat berdiri dan dikelola secara independen tanpa bergantung pada transaksi peminjaman maupun penilaian.

Penggunaan pasangan *provided interface* (bola) dan *required interface* (soket) dengan nama operasi yang dikunci sama persis seperti *method class* Pertemuan 8 menjamin konsistensi kontrak antar-modul selama tahap implementasi. Komponen pemakai cukup mengetahui daftar operasi yang tersedia pada *interface* tanpa perlu mengetahui detail atribut *private* (`-`) di dalam komponen penyedia, sehingga prinsip enkapsulasi tetap terjaga pada level arsitektur sistem.

## 5. Kesimpulan

Berdasarkan praktikum yang telah dilaksanakan, dapat disimpulkan bahwa *component diagram* memetakan struktur statis *class* dan *package* beserta objek antarmuka menjadi bagian-bagian perangkat lunak modular yang saling berinteraksi melalui kontrak *interface*. Penentuan batas komponen berdasarkan kohesi tanggung jawab, konsistensi penamaan operasi *provided* dan *required interface* yang tertelusur ke *method class* Pertemuan 8, pemasangan *port* dan *assembly connector* yang tepat, serta penetapan arah *dependency* dari pemakai ke penyedia menghasilkan arsitektur sistem (`LabAlat` dan `Akademik`) yang terstruktur, konsisten, dan siap dilanjutkan ke tahap *deployment diagram*.
