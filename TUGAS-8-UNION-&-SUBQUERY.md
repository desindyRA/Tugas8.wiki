# Create Database

# Syntax Membuat Database
**Penambahan Data Ke Tabel Mahasiswa**
> dalam perintah ini berfungsi untuk menambahkan dua baris ke dalam tabel Mahasisawa. dalam data tersebut mencakup `NIM` `ID_SELEKSI_MASUK` `ID_PROGRAM_STUDI` `NAMA` `ANGKATAN` `TGL_LAHIR` `KOTA_LAHIR` `JENIS_KELAMIN`.

![Screenshot (143)](https://github.com/desindyRA/Tugas8/assets/133197588/7746469e-0a85-42ea-a395-f5fd4df769ad)

**Pembuatan Table MAHASISWA_PINDAH**
> Dalam tabel ini berfungsi untuk membuat tabel baru bernama MAHASISWA_PINDAHAN dengan sebuah kolom-kolom yang sesuai dan mengatur beberapa batasan, yang termasuk kunci berupa FOREIGN KEY nya dan dalam FOREIGN KEY ini merujuk kepada table SELEKSI_MASUK dan PROGRAM_STUDI.

![Screenshot (144)](https://github.com/desindyRA/Tugas8/assets/133197588/b831115b-a4c5-4c14-99e2-54f5de601aaf)

**Penambahan Data ke Tabel MAHASISWA_PINDAHAN**
> Dalam hal ini perintah yang dilakukan berfungsi untuk menambhakan sebuah empat baris data ke dalam tabel MAHASISWA_PINDAHAN hal ini hampir sama dengan tabel MAHASISWA akan tetapi memiliki beberapa kolom tambahan 

![Screenshot (146)](https://github.com/desindyRA/Tugas8/assets/133197588/48ef8f8f-3768-489c-ba7e-c6729b9006ad)

![Screenshot (147)](https://github.com/desindyRA/Tugas8/assets/133197588/1272a6c9-66b1-45ba-929d-4b10b3efd719)


**Pemilihan Data dari MAHASISWA_PINDAHAN**
> Dalam hal ini perintah yang digunakan berfungsi untuk menampilkan semya data yang berada pada tabel MAHASISWA_pPINDAHAN 

![Screenshot (148)](https://github.com/desindyRA/Tugas8/assets/133197588/81c47c9b-13c5-4785-8678-3c167aaf1be7)

![Screenshot (149)](https://github.com/desindyRA/Tugas8/assets/133197588/05d043d7-a03e-4b96-9ff2-506894a57294)


**Penggabungan Data dari MAHASISWA dan MAHASISWA_PINDAHAN dengan Kriterian LIKE dan UNION**
> Dalam perintah ini berfungsi untuk menggabungkan hasil dari pencarian dari tabel MAHASISWA dan MAHASISWA_PINDAHAN menggunakan kondisi `LIKE` dan `UNION`, langkah yang dilakukan adalah pertama, mecari data dari `MAHASISWA` dengan syarat `KOTA_LAHIR` dimulai dengan `B%`. kedua, mencari data dari `MAHASISWA_PNDAHAN` dengan syarat `NAMA` dimulai dengan `D%`. kemudian hasilnya akan diurutkan berdasarkan NIM

![Screenshot (151)](https://github.com/desindyRA/Tugas8/assets/133197588/491f0bd4-a0f1-4735-920d-e6d786ef0e14)


**Penggabungan Data dari MAHASISWA dan MAHASISWA_PINDAHAN dengan Kriteria LIKE dan UNION**
> Dalam perintah ini berfungsi utuk menggabungkan hasil dari pencarian dari tabel `MAHASISWA` dan `MAHASISWA_PNDAHAN` menggunakan kondisi LIKE` dan `UNION` langkah yang dilakukan adalah pertama, mencari data dari `MAHASISWA` dengan syarat `ANGKATAN`adalah 2015.  kedua, mencari data dari `MAHASISWA_PINDAHAN` dengan syarat `KOTA_LAHIR` dimulai dengan `M%`. kemudian hasilnya akan diurutkan berdasarkan NIM

![Screenshot (152)](https://github.com/desindyRA/Tugas8/assets/133197588/da0b9263-4d27-4e90-a924-88e269574d4d)

**Penggabungan Data dari MAHASISWA dan MAHASISWA_PINDAHAN dengan JOIN dan Kondisi WHERE**
> Dalam table ini menggunakan perintah `JOIN` yang digunakan untuk menggabungkan data tabel `MAHASISWA` dan `MAHASISWA_PINDAHAN`  yang berdasarkan kondisi dimana kota lahirnya adalah sama, kemudian menggunakan kondisi `WHERE`yang dimana digunakan untuk memilih data dengan nama `BUDI`. Hasilnya adalag `NIM` `NAMA` `ANGKATAN` dari kedua table tersebut

![Screenshot (153)](https://github.com/desindyRA/Tugas8/assets/133197588/899c13ea-35f0-4956-a036-0503112b387b)

**Penggabungan Data dari MAHASISWA dan MAHASISWA_PINDAHAN dengan JOIN**
> Dalam table ini juga menggunakan `JOIN` yang digunakan untuk menggabungkan data tabel `MAHASISWA` dan `MAHASISWA_PINDAHAN`  yang berdasarkan kondisi dimana kota lahirnya adalah sama. Hasil yabg dihasilkan adalah `NIM` `NAMA` `ANGKATAN` dari kedua table tersebut.

![Screenshot (154)](https://github.com/desindyRA/Tugas8/assets/133197588/5ea304df-ee69-4e27-bdd8-d6d9b3ae7a62)
