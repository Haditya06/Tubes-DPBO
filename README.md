# Insertion Sort – Urutkan Antrean Tiket

## 1. Judul

**Analisis Kompleksitas Algoritma Insertion Sort Iteratif dan Rekursif pada Pengurutan Antrean Tiket**

Tugas Besar Analisis Kompleksitas Algoritma  
Telkom University

## 2. Anggota Kelompok

| No. | NIM | Nama | Kontribusi |
|---|---|---|---|
| 1 | [NIM] | [Nama Anggota 1] | [Kontribusi] |
| 2 | [NIM] | [Nama Anggota 2] | [Kontribusi] |
| 3 | [NIM] | [Nama Anggota 3] | [Kontribusi] |
| 4 | [NIM] | [Nama Anggota 4] | [Kontribusi] |

## 3. Deskripsi Studi Kasus

Proyek ini menggunakan studi kasus pengurutan antrean tiket dengan menerapkan algoritma Insertion Sort. Program dibuat untuk mengurutkan data tiket berdasarkan nomor antrean dari nilai terkecil hingga terbesar agar data tiket dapat ditampilkan secara terurut.

Pada proyek ini, algoritma Insertion Sort diimplementasikan dalam dua versi, yaitu iteratif dan rekursif. Kedua versi akan dibandingkan berdasarkan kompleksitas waktu secara teoritis serta running time melalui pengujian dengan berbagai ukuran input.

Contoh data tiket sebelum diurutkan:

```text
[5, 2, 8, 1, 4]
```

Hasil pengurutan:

```text
[1, 2, 4, 5, 8]
```

## 4. Deskripsi Dua Algoritma

### A. Insertion Sort Iteratif

Insertion Sort iteratif merupakan algoritma pengurutan yang menggunakan perulangan untuk memproses elemen satu per satu. Setiap elemen dibandingkan dengan elemen sebelumnya, kemudian digeser hingga elemen tersebut berada pada posisi yang tepat.

Langkah-langkah algoritma:

1. Mulai dari elemen kedua dalam array.
2. Simpan elemen yang sedang diproses sebagai key.
3. Bandingkan key dengan elemen-elemen sebelumnya.
4. Geser elemen yang lebih besar ke kanan.
5. Masukkan key pada posisi yang tepat.
6. Ulangi proses hingga seluruh elemen terurut.

### B. Insertion Sort Rekursif

Insertion Sort rekursif merupakan implementasi Insertion Sort yang menggunakan pemanggilan fungsi secara berulang untuk mengurutkan bagian array.

Langkah-langkah algoritma:

1. Tentukan kondisi dasar ketika jumlah elemen kurang dari atau sama dengan satu.
2. Panggil fungsi rekursif untuk mengurutkan n-1 elemen pertama.
3. Ambil elemen terakhir yang belum disisipkan.
4. Sisipkan elemen tersebut ke posisi yang tepat pada bagian array yang sudah terurut.
5. Ulangi hingga seluruh elemen terurut.

Kedua algoritma harus menghasilkan urutan data yang sama, tetapi memiliki perbedaan dalam mekanisme pemrosesan dan penggunaan memori.

## 5. Cara Menjalankan Program

Program ini direncanakan menggunakan bahasa pemrograman Python.

### Persyaratan

- Python 3
- Text editor atau IDE, seperti Visual Studio Code

### Langkah Menjalankan

1. Clone repository:

```bash
git clone [LINK_REPOSITORY]
```

2. Masuk ke direktori proyek:

```bash
cd [NAMA_FOLDER]
```

3. Jalankan program:

```bash
python main.py
```

Program akan menampilkan data antrean tiket sebelum dan sesudah diurutkan menggunakan Insertion Sort iteratif dan rekursif.

## 6. Screenshot Program

Screenshot program akan ditambahkan setelah implementasi algoritma selesai.

### Screenshot Tampilan Program

![Screenshot Program](docs/screenshot-program.png)

### Screenshot Hasil Pengurutan

![Screenshot Hasil Pengurutan](docs/screenshot-hasil.png)

## 7. Tabel dan Grafik Running Time

Pengukuran running time dilakukan untuk mengetahui waktu eksekusi algoritma Insertion Sort iteratif dan rekursif pada berbagai ukuran input.

Pengujian direncanakan menggunakan beberapa ukuran input, yaitu:

| No. | Ukuran Input (n) |
|---|---:|
| 1 | 100 |
| 2 | 500 |
| 3 | 1.000 |
| 4 | 5.000 |
| 5 | 10.000 |

Setiap ukuran input akan diuji beberapa kali. Hasil pengukuran kemudian dihitung rata-ratanya untuk mendapatkan perbandingan running time yang lebih representatif.

### Tabel Running Time

| Ukuran Input (n) | Iteratif (ms) | Rekursif (ms) |
|---|---:|---:|
| 100 | - | - |
| 500 | - | - |
| 1.000 | - | - |
| 5.000 | - | - |
| 10.000 | - | - |

Keterangan: Data running time akan diisi setelah proses pengujian dilakukan.

### Grafik Running Time

Grafik perbandingan running time akan dibuat berdasarkan hasil pengujian kedua algoritma.

Sumbu X menunjukkan ukuran input (n), sedangkan sumbu Y menunjukkan running time dalam milidetik.

![Grafik Running Time](docs/grafik-running-time.png)

## 8. Tabel Kelas Kompleksitas

Analisis kompleksitas dilakukan untuk mengetahui pertumbuhan jumlah operasi algoritma berdasarkan ukuran input.

### Insertion Sort Iteratif

| Kondisi | T(n) | Big-O |
|---|---|---|
| Best Case | T(n) = cn | O(n) |
| Average Case | T(n) = cn² | O(n²) |
| Worst Case | T(n) = cn² | O(n²) |

### Insertion Sort Rekursif

| Kondisi | T(n) | Big-O |
|---|---|---|
| Best Case | T(n) = T(n-1) + c | O(n) |
| Average Case | T(n) = cn² | O(n²) |
| Worst Case | T(n) = T(n-1) + cn | O(n²) |

### Kompleksitas Ruang

| Algoritma | Kompleksitas Ruang |
|---|---|
| Iteratif | O(1) |
| Rekursif | O(n) |

Versi iteratif menggunakan memori tambahan yang konstan, sedangkan versi rekursif membutuhkan memori tambahan untuk menyimpan pemanggilan fungsi pada call stack.

## 9. Analisis Perbandingan Teori dan Hasil Percobaan

Secara teoritis, Insertion Sort iteratif dan rekursif memiliki kompleksitas waktu yang sama. Pada kondisi best case, kedua algoritma memiliki kompleksitas O(n), sedangkan pada kondisi average case dan worst case memiliki kompleksitas O(n²).

Perbedaan utama kedua algoritma terletak pada mekanisme implementasinya. Versi iteratif menggunakan perulangan, sedangkan versi rekursif menggunakan pemanggilan fungsi secara berulang.

Berdasarkan teori, versi iteratif diperkirakan memiliki running time yang lebih rendah dibandingkan versi rekursif karena tidak memiliki overhead pemanggilan fungsi rekursif. Selain itu, versi iteratif menggunakan memori tambahan O(1), sedangkan versi rekursif menggunakan memori tambahan O(n).

Analisis akhir akan dilakukan setelah pengujian running time selesai. Hasil eksperimen akan dibandingkan dengan kompleksitas teoritis untuk mengetahui apakah pertumbuhan running time sesuai dengan analisis Big-O.

## 10. Referensi

1. Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
2. Sedgewick, R., & Wayne, K. (2011). *Algorithms* (4th ed.). Addison-Wesley.
3. Materi perkuliahan Analisis Kompleksitas Algoritma, Telkom University.

---

**Catatan:** Repository ini dibuat untuk memenuhi tugas besar mata kuliah Analisis Kompleksitas Algoritma dengan membandingkan implementasi Insertion Sort iteratif dan rekursif pada studi kasus pengurutan antrean tiket.
