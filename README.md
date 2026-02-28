# MINI PROJECT PEMROGRAMAN APLIKASI BERGERAK 
> Dhita Olivia Ramadhayanti Kusuma

> 2409116040

> Sistem Informasi A'2024

## જ⁀➴ Deskripsi Aplikasi •
Aplikasi Booking Lapangan ini adalah aplikasi sederhana yang digunakan untuk melakukan pemesanan lapangan secara online. Pengguna cukup mengisi data diri dan memilih lapangan serta tanggal yang diinginkan, lalu booking akan tersimpan ke dalam sistem.

## જ⁀➴ Fitur Aplikasi •

### ﹒Tampilan Utama

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/491f7b6e-f326-42b2-b758-b4ebfbaf1f59" />

Ini merupakan Halaman Utama dari Aplikasi Booking Lapangan ketika di running di browser. Dibagaian atas terdapat header sebagai tampilan pembuka. 
Kemudian di bawah header terdapat Daftar Booking yang digunakan untuk menampilkan data pemesanan yang sudah dibuat.
Di pojok kanan bawah terdapat tombol "+" yang berfungsi untuk menambahkan booking baru.

### ﹒Tampilan Tambah Booking

<img width="1309" height="1007" alt="image" src="https://github.com/user-attachments/assets/d9eaf365-4dff-4aa3-a005-1f9c1aee4b7f" />

Gambar ini menampilkan halaman Tambah Booking pada aplikasi Booking Lapangan. Halaman ini berisi form yang digunakan untuk memasukkan data pemesanan baru.

Terdapat beberapa field input, yaitu *Nama Pemesan* untuk mengisi nama lengkap, *Nomor Telepon* untuk mengisi nomor yang bisa dihubungi, *Lapangan* untuk memilih jenis atau nama lapangan yang tersedia, serta *Tanggal Booking* untuk menentukan tanggal pemesanan.
Di bagian bawah terdapat tombol “Tambah Booking” yang berfungsi untuk menyimpan data yang sudah diisi ke dalam sistem.

<img width="1309" height="1007" alt="image" src="https://github.com/user-attachments/assets/9f2ecfb3-4f76-40a8-91bc-2cb75de75239" />

Gambar ini menampilkan halaman utama aplikasi Booking Lapangan setelah data berhasil ditambahkan.
Setiap data menampilkan informasi lengkap seperti nama lapangan, nama pemesan, nomor telepon, dan tanggal booking. Di sisi kanan setiap data terdapat ikon edit untuk mengubah data booking dan ikon hapus untuk menghapus data. Di bagian bawah layar muncul notifikasi “Booking ditambahkan” sebagai tanda bahwa data berhasil disimpan. Tombol + di pojok kanan bawah tetap tersedia untuk menambahkan booking baru.

### ﹒Tampilan Edit Booking

<img width="1309" height="1007" alt="image" src="https://github.com/user-attachments/assets/2e510932-960c-4c4b-94d7-e29504740efa" />

Gambar ini menampilkan halaman Edit Booking pada aplikasi Booking Lapangan. Halaman ini digunakan untuk mengubah data booking yang sudah tersimpan sebelumnya.

Semua data yang sudah ada, seperti nama pemesan, nomor telepon, lapangan yang dipilih, dan tanggal booking, otomatis terisi di dalam form sehingga pengguna hanya perlu mengubah bagian yang diperlukan. Di bagian bawah terdapat tombol “Simpan Perubahan” yang berfungsi untuk menyimpan data yang telah diperbarui ke dalam sistem.

<img width="1309" height="1007" alt="image" src="https://github.com/user-attachments/assets/bfc5b0ed-0c75-40bd-a653-c3a43c7c0601" />

Gambar ini menampilkan halaman utama aplikasi Booking Lapangan setelah data berhasil diperbarui (update). Di bagian bawah layar muncul notifikasi “Booking diupdate” sebagai tanda bahwa proses pengeditan data berhasil dilakukan.

### ﹒Tampilan Hapus Booking

<img width="1309" height="1007" alt="image" src="https://github.com/user-attachments/assets/8d385594-1bd9-4598-9699-c13352e57977" />

Gambar ini menampilkan tampilan konfirmasi hapus booking pada aplikasi Booking Lapangan. Saat pengguna menekan ikon hapus, muncul kotak dialog (popup) di tengah layar untuk memastikan tindakan yang akan dilakukan.

Tersedia dua pilihan tombol, yaitu Batal untuk membatalkan proses penghapusan dan Hapus untuk melanjutkan dan menghapus data booking dari sistem.

<img width="1309" height="1007" alt="image" src="https://github.com/user-attachments/assets/d58bbefe-4e9a-4c6c-9ada-260e0f98237e" />

Gambar ini menampilkan halaman utama aplikasi Booking Lapangan setelah salah satu data berhasil dihapus. Di bagian bawah layar muncul notifikasi “Booking dihapus” sebagai tanda bahwa proses penghapusan berhasil dilakukan.

## જ⁀➴ Widget yang Digunakan •

### ﹒MaterialApp

<img width="763" height="378" alt="image" src="https://github.com/user-attachments/assets/e3ca3d1e-2861-432a-a347-4b343b4cff11" />

Kode ini merupakan method `build` pada Flutter yang berfungsi untuk membangun tampilan utama aplikasi. Di dalamnya dibuat `ColorScheme` untuk mengatur warna dasar aplikasi, lalu dibungkus dengan `MaterialApp` sebagai struktur utama. Selain itu, `debugShowCheckedModeBanner: false` digunakan untuk menghilangkan label debug di layar.

### ﹒Scaffold

<img width="764" height="120" alt="image" src="https://github.com/user-attachments/assets/84e7d4e5-234e-4310-be5b-ad30e9361ee5" />

Kode ini merupakan method `build` yang mengembalikan widget `Scaffold` sebagai struktur utama halaman. Pada bagian `appBar`, judul ditampilkan menggunakan `AppBar` dengan teks. Bagian `body` dibungkus dengan `Padding` untuk memberikan jarak agar tampilan lebih rapi dan tidak menempel ke tepi layar.

### ﹒TextFormField

<img width="411" height="123" alt="image" src="https://github.com/user-attachments/assets/7dd388d0-1cdf-40cb-8199-f8a97947b6e1" />

Kode ini menampilkan widget `TextFormField` yang digunakan untuk input teks pada form. Field ini menggunakan `controller: namaC` untuk mengatur dan mengambil nilai input dari pengguna. Properti `textInputAction: TextInputAction.next` digunakan agar saat menekan tombol enter di keyboard, kursor berpindah ke field berikutnya. 

### ﹒showDatePicker

<img width="411" height="73" alt="image" src="https://github.com/user-attachments/assets/0879fac1-3d8c-4ad6-a44c-c7b86d8642a1" />

Kode ini merupakan fungsi `_pickDate()` yang digunakan untuk memilih tanggal booking. Di dalamnya terdapat `DateTime.now()` untuk mengambil tanggal saat ini, lalu `showDatePicker()` dipanggil untuk menampilkan kalender kepada pengguna.

### ﹒ElevatedButton

<img width="621" height="102" alt="image" src="https://github.com/user-attachments/assets/40829b6b-9440-47c5-ac9a-905676b6caf8" />

Kode ini menampilkan widget `ElevatedButton.icon` yang digunakan sebagai tombol untuk menyimpan data. Properti `onPressed: _submit` berfungsi untuk menjalankan fungsi `_submit` saat tombol ditekan. Tombol ini juga memiliki ikon simpan `(Icons.save)`.

### ﹒Card

<img width="440" height="73" alt="image" src="https://github.com/user-attachments/assets/5137972e-03bc-4f9f-b739-5659d808203b" />

Kode ini menampilkan widget `Card` yang digunakan untuk membungkus dan menampilkan data booking agar terlihat lebih rapi. Properti `shape: RoundedRectangleBorder` dengan `borderRadius: BorderRadius.circular(14)` digunakan untuk membuat sudut kartu menjadi membulat, sehingga tampilan terlihat lebih modern dan tidak kaku.

### ﹒IconButton

<img width="344" height="177" alt="image" src="https://github.com/user-attachments/assets/32b1fe23-0a79-44f7-bc82-4c66d859e841" />

Kode ini menampilkan widget `IconButton` dengan ikon hapus (`Icons.delete`) berwarna merah. Tombol ini digunakan untuk menghapus data booking. Saat ditekan, fungsi `_hapus(index)` akan dijalankan untuk menghapus data sesuai dengan posisi (index) yang dipilih pada daftar booking.

### ﹒SnackBar

<img width="769" height="56" alt="image" src="https://github.com/user-attachments/assets/c866e1dc-f0f1-4308-ad9d-c3ff56a023a4" />

Kode ini merupakan fungsi `_snack(String msg)` yang digunakan untuk menampilkan notifikasi singkat di bagian bawah layar. Fungsi ini memanggil `ScaffoldMessenger.of(context).showSnackBar()` untuk menampilkan `SnackBar` dengan isi pesan (`msg`) yang dikirim sebagai parameter. Biasanya digunakan untuk menampilkan informasi seperti “Booking ditambahkan”, “Booking dihapus”, atau “Booking diupdate”.
