
# P07 Mini Proyek - Katalog Buku Perpustakaan

## Identitas
Nama:RIYADH RACHMATULLAH
NPM:2410010510
Mata Kuliah: Pemrograman Berbasis Objek 2

## Deskripsi
Aplikasi Katalog Buku Perpustakaan dibuat menggunakan
Java Swing, NetBeans GUI Builder, dan FlatLaf.

Aplikasi ini digunakan untuk mengelola data buku
perpustakaan.

## Fitur Aplikasi
1. Menampilkan data buku menggunakan JTable.
2. Menambahkan buku.
3. Mengubah buku.
4. Menghapus buku dengan konfirmasi.
5. Mencari buku berdasarkan kode, judul, dan penulis.
6. Mengatur status buku Tersedia atau Dipinjam.
7. Memvalidasi kode, judul, dan tahun terbit.
8. Mengurutkan dan menyaring tabel.
9. Menggunakan Menu Bar dan pintasan keyboard.

## Struktur Class
- StatusBuku.java
- Buku.java
- BukuTableModel.java
- DialogBuku.java
- KatalogBuku.java

## Peta Event

| Komponen | Method |
|---|---|
| tambahButton | tambah() |
| ubahButton | ubah() |
| hapusButton | hapus() |
| tambahItem | tambah() |
| ubahItem | ubah() |
| hapusItem | hapus() |
| cariField | saring() |
| bukuTable | ubah() |
| keluarItem | dispose() |

## Screenshot
-(screenshot-pbo07-mini-proyek/01-tampilan-awal-katalog-buku.png)
-(screenshot-pbo07-mini-proyek/02-dialog-tambah-buku.png)
-(screenshot-pbo07-mini-proyek/03-validasi-kode-kosong.png)
-(screenshot-pbo07-mini-proyek/04-validasi-judul-kosong.png)
-(screenshot-pbo07-mini-proyek/05-validasi-tahun-terbit.png)
-(screenshot-pbo07-mini-proyek/06-hasil-tambah-buku.png)
-(screenshot-pbo07-mini-proyek/07-dialog-ubah-buku.png)
-(screenshot-pbo07-mini-proyek/08-konfirmasi-hapus-buku.png)
-(screenshot-pbo07-mini-proyek/09-hasil-pencarian-buku.png)
-(screenshot-pbo07-mini-proyek/11-tab-design-katalog-buku.png)
-(screenshot-pbo07-mini-proyek/12-tab-design-dialog-buku.png)

## Video Demo
https://drive.google.com/file/d/1qTb0aBVI-O7V9eCslTUQO_c3FFvjhDzF/view?usp=sharing

## Deklarasi Penggunaan AI
Alat yang digunakan: ChatGPT.

Penggunaan AI: Membantu memahami materi,
menyusun kode program, dan memahami langkah
pembuatan aplikasi.

## Kesimpulan
Aplikasi Katalog Buku Perpustakaan berhasil dibuat
dengan fitur tambah, ubah, hapus, pencarian,
validasi, dan pengelolaan status buku.
