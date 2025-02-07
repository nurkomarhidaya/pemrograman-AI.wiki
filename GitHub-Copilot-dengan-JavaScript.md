Gunakan GitHub Copilot, pemrogram pasangan AI yang menawarkan saran gaya pelengkapan otomatis saat Anda membuat kode, untuk bekerja dengan JavaScript

# Tujuan pembelajaran

Pada akhir modul ini, Anda akan dapat:

* Aktifkan ekstensi GitHub Copilot di Visual Studio Code.
* Buat perintah yang dapat menghasilkan saran berguna dari GitHub Copilot.
* Gunakan GitHub Copilot untuk meningkatkan proyek JavaScript.

# Prasyarat

* Pemahaman dasar tentang JavaScript, seperti variabel dan kondisional
* Kemampuan untuk menggunakan Git dan GitHub untuk kontrol versi
* Layanan GitHub Copilot diaktifkan

# Modul ini adalah bagian dari jalur pembelajaran ini
* [Dasar-dasar GitHub Copilot - Memahami pemrogram pasangan AI](https://learn.microsoft.com/training/paths/copilot/)
* [Pengembangan Web untuk Pemula](https://learn.microsoft.com/training/paths/web-development-101/)

# Penilaian modul
Nilai pemahaman Anda tentang modul ini. Masuk dan jawab semua pertanyaan dengan benar untuk mendapatkan penunjukan lulus di profil Anda.

# Apa itu GitHub Copilot

Saat menulis kode, Anda sering berkonsultasi dengan dokumentasi atau halaman web untuk mengingat sintaks atau memecahkan masalah. Anda mungkin menghabiskan waktu berjam-jam untuk memperbaiki masalah, menulis tes, dan membuat dokumentasi. Tugas-tugas ini memakan waktu. Menggunakan cuplikan kode atau alat IDE dapat membantu, tetapi apakah ada cara yang lebih baik?

# Bagaimana cara kerjanya?

GitHub Copilot adalah asisten AI yang Anda gunakan dari dalam IDE yang mampu menghasilkan kode dan banyak lagi. GitHub Copilot menggunakan prompt, bahasa alami, dan memberikan saran berdasarkan apa yang Anda ketik. Prompt dapat, misalnya, dapat berupa komentar dalam file kode Anda:

```JavaScript
// Create a web API using express and JavaScript with routes for products and customers
```

Copilot kemudian melanjutkan untuk menghasilkan respons yang dapat Anda pilih untuk diterima atau ditolak. Respons terhadap prompt dapat terlihat mirip dengan kode berikut:

```JavaScript
const express = require("express");

app = express();
app.path("/products", () => "products");
app.listen(3000, () => "app runs");
```

# Cara mengenali perintah
Copilot dapat mengenali perintah atau instruksi jika Anda:

* Ketikkan sebagai komentar dalam file kode (misalnya, , )..py.js
* Ketik teks dalam file markdown dan tunggu beberapa detik hingga Copilot merespons.


# Menerima saran
Apa yang Anda dapatkan dari Copilot adalah saran, yang muncul sebagai teks abu-abu jika Anda menggunakan warna hitam sebagai warna teks Anda. Untuk menerima saran, tekan tombol.Tab

Copilot mungkin menyarankan beberapa opsi. Untuk menelusuri saran, gunakan + dan pilih yang paling tepat.CtrlEnter

# Cara menyiapkan GitHub Copilot

Untuk menggunakan GitHub Copilot, Anda harus menyelesaikan langkah-langkah berikut:

1. Akun GitHub:
* Buat akun GitHub. Karena Copilot adalah layanan GitHub, Anda memerlukan akun GitHub untuk menggunakannya.

2. Daftar ke Copilot:
* Daftar ke Copilot melalui [halaman webnya](https://copilot.github.com/).

3. Aktifkan Copilot:
* Di GitHub, buka profil Anda, lalu buka Pengaturan.
* Di bawah Copilot, aktifkan akses atau daftar GitHub Copilot Gratis atau coba uji coba untuk salah satu paket berjenjang.

4. Instal ekstensi:
* Instal ekstensi GitHub Copilot ke IDE Anda.
* Ekstensi tersedia untuk IDE utama seperti Visual Studio dan Visual Studio Code.


# Latihan - Menyiapkan GitHub Copilot untuk bekerja dengan Visual Studio Code
Dalam latihan ini, kami membuat repositori baru menggunakan templat GitHub untuk aplikasi web frontend portofolio pribadi JavaScript.

# Mengakses GitHub Copilot

Untuk menggunakan GitHub Copilot, Anda harus menyelesaikan langkah-langkah berikut:

1. Akun GitHub:
* Jika perlu, buat akun GitHub.
* Copilot adalah layanan GitHub, jadi Anda memerlukan akun GitHub untuk menggunakannya.

2. Periksa Akses Copilot:
* Periksa [paket harga Copilot](https://github.com/features/copilot/plans) untuk situasi Anda.
* Untuk pembelajaran, opsi Copilot Free dengan batas penggunaan sudah cukup. Ini termasuk :
1. Akses ke penyelesaian kode sebaris
1. Pengeditan multi-file
1. Obrolan Copilot
1. Memilih model multitple
1. Dukungan di semua editor dan di github.com

* Pendidik, Pelajar, dan pengelola sumber terbuka terpilih dapat menerima Copilot Pro secara gratis, pelajari caranya di: https://aka.ms/Copilot4Students

3. Verifikasi Akses Copilot Diaktifkan:
* Di GitHub, buka profil Anda, lalu buka Pengaturan.
* Di navigasi kiri, pilih Copilot.
* Pastikan Copilot aktif dan Obrolan Copilot di IDE diaktifkan.

4. Instal ekstensi:
* Ekstensi tersedia untuk IDE utama seperti Visual Studio, Visual Studio Code, JetBrains IDE, VIM, dan XCode.
* Cukup cari di pasar ekstensi IDE Anda dan instal.GitHub Copilot

# Pengaturan lingkungan
Pertama, Anda perlu meluncurkan lingkungan Codespaces, yang telah dikonfigurasi sebelumnya dengan ekstensi GitHub Copilot.

1. Pilih tombol berikut untuk Membuka Codespace dengan lingkungan yang telah dikonfigurasi sebelumnya.
 Open in GitHub Codespaces [mslearn-copilot-codespaces-javascript](https://github.com/codespaces/new/MicrosoftDocs/mslearn-copilot-codespaces-javascript)
2. Pada halaman Buat codespace, tinjau pengaturan konfigurasi codespace, lalu pilih Buat codespace baru
3. Tunggu hingga ruang kode dimulai. Proses startup ini bisa memakan waktu beberapa menit.
4. Latihan yang tersisa dalam proyek ini berlangsung dalam konteks wadah pengembangan ini.


```JavaScript
```

```JavaScript
```

```JavaScript
```


