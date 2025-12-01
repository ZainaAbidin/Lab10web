# 1. config.php – File Pengatur Koneksi Database
File ini berisi informasi dasar untuk menghubungkan PHP ke MySQL. Isinya hanya host, username, password, dan nama database. Class Database akan membaca file ini secara otomatis, jadi kamu tidak perlu menulis koneksi manual di setiap halaman lain.

# 2. class/Database.php – Class Koneksi & CRUD
File ini dibuat untuk menyederhanakan proses database. Di dalamnya ada fungsi untuk:
1. membuat koneksi
2. menjalankan query
3. mengambil data
4. menyimpan data (insert)
5. mengubah data (update)
6. menghapus data (delete)
Dengan cara ini, semua halaman PHP cukup memanggil:
`$db = new Database();`
dan database langsung siap dipakai.

# 3. class/Form.php – Class Pembuat Form Otomatis
File ini membantu membuat form tanpa harus menulis `<input>` satu-satu.
Di dalamnya kamu menambahkan field melalui kode seperti:
`$form->addField("nama", "Nama");`
dan saat dijalankan, class ini akan otomatis menampilkan form yang lengkap.
Tujuannya adalah belajar OOP: cara membuat class sendiri yang bisa dipakai ulang.

# 4. public/index.php – Halaman Menu Utama
### 1. halaman contoh OOP mobil
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/95d17add-c0ec-46eb-b2b1-5997aa9a26a9" />

### 2. halaman form input mahasiswa
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1a24d60d-9a65-46b7-ac22-668d7f1f13f4" />

# 5. public/mobil.php – Contoh OOP Sederhana
File ini menunjukkan bagaimana objek bekerja dalam PHP.
Kamu membuat class Mobil, lalu membuat dua objek, mengubah warnanya, dan menampilkan hasilnya.
Tujuan file ini adalah latihan dasar OOP: `konstruktor, property, dan method.`

# 6. public/form_input.php – Halaman Form + Proses Simpan
Ini adalah bagian utama project.
Di dalam file ini terjadi beberapa hal penting:
1. Meng-include class Form dan Database.
2. Membuat objek Form lalu menampilkan field NIM, Nama, dan Alamat.
3. Menerima data dari POST jika form disubmit.
4. Mengirim data tersebut ke database menggunakan $db->insert().
5. Mengambil seluruh data mahasiswa lalu menampilkannya dalam tabel.
File ini menggabungkan semua konsep praktikum: OOP, modularisasi, dan database.
