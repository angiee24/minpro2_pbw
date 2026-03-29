# Angela Caroline Budiman (2409116008) Sistem Informasi A'2024

# Portfolio Website 

Proyek ini merupakan pengembangan dari website portofolio statis menjadi website dinamis dengan memanfaatkan **PHP** dan **MySQL**. Seluruh data yang ditampilkan pada website, seperti profil, keterampilan, dan sertifikat, diambil secara langsung dari database sehingga lebih fleksibel dan mudah untuk diperbarui.

## 📁 Struktur Folder

<img width="217" height="341" alt="image" src="https://github.com/user-attachments/assets/b3ec5fce-97c1-49e6-a033-d0e58f673671" />

| Nama File/Folder  | Deskripsi                                                                                                                            |
| :---------------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| **`assets/`**     | Menyimpan berbagai aset seperti gambar profil dan file sertifikat.                                                                   |
| **`index.php`**   | Halaman utama yang berisi logika PHP untuk mengambil data dari database serta tampilan antarmuka menggunakan Bootstrap 5 dan Vue.js. |
| **`koneksi.php`** | File konfigurasi untuk menghubungkan aplikasi PHP dengan database MySQL.                                                             |
| **`style.css`**   | Mengatur tampilan visual website, termasuk layout dan desain agar lebih menarik dan responsif.                                       |
| **`README.md`**   | Dokumentasi proyek ini.                                                                                                              |

## 🛠️ Teknologi yang Digunakan

* **Front-end**: HTML5, CSS3, Bootstrap 5, Vue.js (v3)
* **Back-end**: PHP (Native)
* **Database**: MySQL
* **Local Server**: Laragon / XAMPP

## Struktur Database

Database pada proyek ini terdiri dari **4 tabel utama** dengan total **15 baris data** yang saling terintegrasi untuk mendukung tampilan website portofolio dinamis.

### Penjelasan Tabel

#### 1. **Tabel `profile`** (1 Baris Data)

Tabel ini berfungsi sebagai pusat informasi identitas pengguna pada website.

* **Isi Data**: Nama lengkap, peran (sebagai mahasiswa Sistem Informasi), serta deskripsi singkat dan panjang (biografi).
* **Fungsi**: Data ditampilkan pada bagian **Hero Section** (salam pembuka) dan **About Me**.

#### 2. **Tabel `tags`** (5 Baris Data)

Tabel ini menyimpan daftar teknologi atau keahlian spesifik yang dikuasai.

* **Isi Data**: HTML5, CSS3, Bootstrap 5, Vue.js, dan JavaScript.
* **Fungsi**: Ditampilkan dalam bentuk **badge/label** pada bagian profil untuk menunjukkan fokus keahlian teknis.

#### 3. **Tabel `skills`** (3 Baris Data)

Tabel ini digunakan untuk menampilkan tingkat kemampuan dalam bentuk visual.

* **Isi Data**: Nama skill (Python, R, SQL), tingkat kemahiran (dalam persentase), serta kode warna (color).
* **Fungsi**: Mengatur tampilan **progress bar** secara dinamis tanpa perlu mengubah kode CSS secara manual.

#### 4. **Tabel `certificates`** (6 Baris Data)

Tabel ini menyimpan data sertifikat sebagai bukti pencapaian.

* **Isi Data**: Judul sertifikat, instansi penerbit (misalnya Dicoding atau INFORSA UNMUL), serta nama file gambar.
* **Fungsi**: Digunakan oleh Vue.js untuk melakukan **rendering dinamis (looping)** dalam menampilkan kartu sertifikat pada website.

## Cara Kerja Website

Website ini mengambil data dari database lalu menampilkannya secara otomatis ke halaman.

* File `koneksi.php` digunakan untuk menghubungkan website dengan database.
* File `index.php` mengambil data seperti profil, skill, dan sertifikat dari database.
* Data tersebut kemudian langsung ditampilkan ke halaman website.




