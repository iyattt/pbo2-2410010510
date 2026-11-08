
# Praktikum P07 - Tabel dan Menu

## Identitas
Nama:RIYADH RACHMATULLAH
NPM:2410010510
Mata Kuliah: Pemrograman Berbasis Objek 2

## Deskripsi
Aplikasi Daftar Kontak dibuat menggunakan Java Swing
dan NetBeans GUI Builder.

## Fitur
1. Menampilkan data kontak menggunakan JTable.
2. Menambah kontak.
3. Mengubah kontak.
4. Menghapus kontak.
5. Mencari kontak.
6. Menggunakan Menu Bar.
7. Menggunakan JDialog Form.
8. Mengurutkan dan menyaring data.

## Struktur Class
- Kategori.java
- Kontak.java
- KontakTableModel.java
- DialogKontak.java
- AplikasiKontak.java

## Hasil Pengujian
Kesimpulan Pengujian:

Berdasarkan pengujian yang dilakukan, fitur aplikasi Daftar Kontak dapat
berjalan sesuai fungsinya. Fitur tambah, edit, hapus, pencarian, validasi,
dan tombol pintasan dapat digunakan dengan baik.

## Eksperimen Praktikum 5
1. Eksperimen 1 – Menghapus fireTableRowsInserted()
Hasil: Data mungkin sudah masuk ke penyimpanan model, tetapi tabel tidak
langsung memperbarui tampilannya.
2. Eksperimen 2 – Menghapus convertRowIndexToModel()
Hasil: Data yang dipilih bisa tidak sesuai dengan data yang sebenarnya ingin
diedit atau dihapus.
3. Eksperimen 3 – Mengubah Modal Dialog dari true menjadi false
Hasil: Jendela utama masih bisa digunakan meskipun dialog sedang terbuka.
4. Eksperimen 4 – Menggunakan Shortcut Tanpa Memilih Data
Hasil: Sistem seharusnya menampilkan peringatan bahwa data harus dipilih
terlebih dahulu.
5. Eksperimen 5 – Menambahkan Accelerator pada Menu Delete
Hasil: Proses penghapusan dapat dijalankan melalui keyboard tanpa harus
mengeklik menu.
6. Eksperimen 6 – Memindahkan Pengaturan Model Setelah initComponents()
Hasil: Model tabel dapat dipasang setelah komponen GUI selesai dibuat.
Pengaturan model yang dipasang sebelum komponen dibuat berisiko tertimpa oleh
pengaturan dari GUI Builder.


## Screenshot
-(screenshot-pbo07-tabel-dan-menu/01-tampilan-awal-aplikasi.png)
-(screenshot-pbo07-tabel-dan-menu/02-dialog-tambah-kontak.png)
-(screenshot-pbo07-tabel-dan-menu/05-hasil-tambah-kontak.png)
-(screenshot-pbo07-tabel-dan-menu/06-dialog-ubah-kontak.png)
-(screenshot-pbo07-tabel-dan-menu/07-konfirmasi-hapus.png)
-(screenshot-pbo07-tabel-dan-menu/08-hasil-pencarian.png)
